cmake_minimum_required(VERSION 3.16)
project(QK4 VERSION 1.0.8 LANGUAGES CXX)
include(CTest)

# Optional override paths for Opus when cross-compiling (primarily Android)
set(QK4_OPUS_INCLUDE_DIR "" CACHE PATH "Directory containing opus/opus.h for the target platform")
set(QK4_OPUS_LIBRARY "" CACHE FILEPATH "Path to libopus library for the target platform")

# Full version string can include prerelease info (e.g., "0.1.0-alpha.123")
# CI sets this via -DQK4_VERSION_FULL="x.y.z-prerelease"
# If not set, defaults to PROJECT_VERSION
if(NOT DEFINED QK4_VERSION_FULL)
    set(QK4_VERSION_FULL "${PROJECT_VERSION}")
endif()
message(STATUS "QK4 version: ${QK4_VERSION_FULL}")

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

if(ANDROID)
    # Packaging mode can differ from CMAKE_BUILD_TYPE:
    # - DEBUG: debug-signed APK for direct adb install/testing.
    # - RELEASE: requires explicit keystore signing for production distribution.
    set(QK4_ANDROID_DEPLOYMENT_TYPE "DEBUG" CACHE STRING
        "Android packaging mode: DEBUG (local testing) or RELEASE (production signed)")
    set_property(CACHE QK4_ANDROID_DEPLOYMENT_TYPE PROPERTY STRINGS DEBUG RELEASE)
    string(TOUPPER "${QK4_ANDROID_DEPLOYMENT_TYPE}" _qk4_android_deployment_type)
    if(NOT _qk4_android_deployment_type STREQUAL "DEBUG"
       AND NOT _qk4_android_deployment_type STREQUAL "RELEASE")
        message(FATAL_ERROR
            "QK4_ANDROID_DEPLOYMENT_TYPE must be DEBUG or RELEASE. "
            "Got '${QK4_ANDROID_DEPLOYMENT_TYPE}'.")
    endif()
    set(QT_ANDROID_DEPLOYMENT_TYPE "${_qk4_android_deployment_type}" CACHE STRING
        "Qt Android deployment type" FORCE)

    if(_qk4_android_deployment_type STREQUAL "RELEASE")
        # Qt's Android CMake integration passes only --sign; signing details are read from env vars.
        # Enforce required env vars at configure time so packaging never produces an unsigned release APK.
        set(QT_ANDROID_SIGN_APK ON CACHE BOOL "Sign Android APK during deployment" FORCE)
        set(_qk4_missing_signing_env "")
        foreach(_qk4_var
                QT_ANDROID_KEYSTORE_PATH
                QT_ANDROID_KEYSTORE_ALIAS
                QT_ANDROID_KEYSTORE_STORE_PASS
                QT_ANDROID_KEYSTORE_KEY_PASS)
            if(NOT DEFINED ENV{${_qk4_var}} OR "$ENV{${_qk4_var}}" STREQUAL "")
                list(APPEND _qk4_missing_signing_env "${_qk4_var}")
            endif()
        endforeach()
        if(_qk4_missing_signing_env)
            string(JOIN ", " _qk4_missing_signing_env_list ${_qk4_missing_signing_env})
            message(FATAL_ERROR
                "Android RELEASE packaging requires signing credentials. Missing environment variables: "
                "${_qk4_missing_signing_env_list}. "
                "For local device testing, configure with -DQK4_ANDROID_DEPLOYMENT_TYPE=DEBUG.")
        endif()
        unset(_qk4_missing_signing_env_list)
        unset(_qk4_missing_signing_env)
    endif()

    message(STATUS "QK4 Mobile deployment type: ${_qk4_android_deployment_type}")
    unset(_qk4_android_deployment_type)
endif()

# Core Qt components (GuiPrivate handled separately for cross-platform compatibility)
# QtSerialPort is used only by the desktop serial keyer path; the HaliKey/KPOD
# serial code is stubbed on both iOS and Android, so require SerialPort on
# desktop only (the mobile Qt kits may not ship it).
set(QK4_QT_COMPONENTS Core Widgets Network Multimedia ShaderTools Gui Svg)
if(NOT IOS AND NOT ANDROID)
    list(APPEND QK4_QT_COMPONENTS SerialPort)
endif()
find_package(Qt6 REQUIRED COMPONENTS ${QK4_QT_COMPONENTS})

# GuiPrivate is needed for QRhi access but may not have CMake config on all platforms
if(APPLE)
    # macOS Homebrew Qt includes GuiPrivate CMake config
    find_package(Qt6 REQUIRED COMPONENTS GuiPrivate)
    set(QT_GUI_PRIVATE_FOUND TRUE)
elseif(WIN32)
    # Windows aqtinstall binary packages may not include GuiPrivate CMake config
    # Try to find it, but fall back to manual include paths if not found
    find_package(Qt6 COMPONENTS GuiPrivate QUIET)
    if(Qt6GuiPrivate_FOUND)
        set(QT_GUI_PRIVATE_FOUND TRUE)
    else()
        message(STATUS "Qt6GuiPrivate CMake config not found, using manual include paths")
        set(QT_GUI_PRIVATE_FOUND FALSE)
    endif()
else()
    # Linux: Debian cross-compilation may not ship GuiPrivate CMake config
    find_package(Qt6 COMPONENTS GuiPrivate QUIET)
    if(Qt6GuiPrivate_FOUND)
        set(QT_GUI_PRIVATE_FOUND TRUE)
    else()
        message(STATUS "Qt6GuiPrivate CMake config not found, using manual include paths")
        set(QT_GUI_PRIVATE_FOUND FALSE)
    endif()
endif()

add_subdirectory(src/ft8)

# TLS-PSK backend for the K4 link. QSslSocket only works where Qt's OpenSSL
# TLS backend plus an OpenSSL runtime are available (Android, Windows, macOS,
# Linux); platforms without it (iOS, which ships only Secure Transport) drive
# OpenSSL directly instead (see src/network/psktlssocket_openssl.cpp). The
# PskTlsSocket wrapper (src/network/psktlssocket.h) hides the difference from
# TcpClient so the rest of the app is backend-agnostic.
if(IOS)
    set(_qk4_psk_openssl_default ON)
else()
    set(_qk4_psk_openssl_default OFF)
endif()
option(QK4_PSK_TLS_OPENSSL "Use OpenSSL directly for TLS-PSK instead of QSslSocket" ${_qk4_psk_openssl_default})
unset(_qk4_psk_openssl_default)
set(QK4_OPENSSL_ROOT "" CACHE PATH "OpenSSL install prefix (include/, lib/) used when QK4_PSK_TLS_OPENSSL is ON")

# Platform-specific dependency handling
if(ANDROID)
    # Android: HID/MIDI hardware features are disabled, Opus is still required for RX/TX audio.
    set(HIDAPI_INCLUDE_DIRS "")
    set(HIDAPI_LIBRARIES "")
    set(OPUS_INCLUDE_DIRS "")
    set(OPUS_LIBRARIES "")

    if(QK4_OPUS_INCLUDE_DIR AND QK4_OPUS_LIBRARY)
        # Accept both "<prefix>/include" and "<prefix>/include/opus" from callers.
        get_filename_component(_qk4_opus_inc_leaf "${QK4_OPUS_INCLUDE_DIR}" NAME)
        if(_qk4_opus_inc_leaf STREQUAL "opus" AND EXISTS "${QK4_OPUS_INCLUDE_DIR}/opus.h")
            get_filename_component(OPUS_INCLUDE_DIRS "${QK4_OPUS_INCLUDE_DIR}" DIRECTORY)
        else()
            set(OPUS_INCLUDE_DIRS "${QK4_OPUS_INCLUDE_DIR}")
        endif()
        unset(_qk4_opus_inc_leaf)
        set(OPUS_LIBRARIES "${QK4_OPUS_LIBRARY}")
    else()
        find_package(Opus CONFIG QUIET)
        if(TARGET Opus::opus)
            set(OPUS_LIBRARIES Opus::opus)
        else()
            find_path(OPUS_INCLUDE_DIRS NAMES opus/opus.h)
            find_library(OPUS_LIBRARIES NAMES opus)
        endif()
    endif()

    if(NOT TARGET Opus::opus AND (NOT OPUS_INCLUDE_DIRS OR NOT OPUS_LIBRARIES))
        message(FATAL_ERROR
            "Android build requires Opus. Provide -DQK4_OPUS_INCLUDE_DIR and -DQK4_OPUS_LIBRARY, "
            "or install an Opus package that exports Opus::opus.")
    endif()
elseif(IOS)
    # iOS: HID/serial/MIDI hardware is stubbed. Opus and OpenSSL are static
    # fat libraries (x86_64 simulator + arm64 device) under third_party/ios;
    # see third_party/ios/README.md for how they are built.
    set(HIDAPI_INCLUDE_DIRS "")
    set(HIDAPI_LIBRARIES "")
    if(NOT QK4_OPUS_INCLUDE_DIR OR NOT QK4_OPUS_LIBRARY)
        set(QK4_OPUS_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/third_party/ios/opus/include")
        set(QK4_OPUS_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/third_party/ios/opus/lib/libopus.a")
    endif()
    if(NOT EXISTS "${QK4_OPUS_INCLUDE_DIR}/opus/opus.h" OR NOT EXISTS "${QK4_OPUS_LIBRARY}")
        message(FATAL_ERROR
            "iOS build requires a static Opus. Expected ${QK4_OPUS_INCLUDE_DIR}/opus/opus.h and "
            "${QK4_OPUS_LIBRARY}; see third_party/ios/README.md.")
    endif()
    set(OPUS_INCLUDE_DIRS "${QK4_OPUS_INCLUDE_DIR}")
    set(OPUS_LIBRARIES "${QK4_OPUS_LIBRARY}")
    if(NOT QK4_OPENSSL_ROOT)
        set(QK4_OPENSSL_ROOT "${CMAKE_CURRENT_SOURCE_DIR}/third_party/ios/openssl")
    endif()
elseif(APPLE)
    # macOS with Homebrew
    set(OPUS_PREFIX "/opt/homebrew/opt/opus")
    set(OPUS_INCLUDE_DIRS "${OPUS_PREFIX}/include")
    set(OPUS_LIBRARIES "${OPUS_PREFIX}/lib/libopus.dylib")

    set(HIDAPI_PREFIX "/opt/homebrew/opt/hidapi")
    set(HIDAPI_INCLUDE_DIRS "${HIDAPI_PREFIX}/include")
    set(HIDAPI_LIBRARIES "${HIDAPI_PREFIX}/lib/libhidapi.dylib")
elseif(WIN32)
    # Windows with vcpkg
    find_package(Opus CONFIG REQUIRED)
    find_package(hidapi CONFIG REQUIRED)
    set(OPUS_INCLUDE_DIRS "")
    set(HIDAPI_INCLUDE_DIRS "")
    set(OPUS_LIBRARIES Opus::opus)
    set(HIDAPI_LIBRARIES hidapi::hidapi)
else()
    # Linux with pkg-config
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(OPUS REQUIRED opus)
    pkg_check_modules(HIDAPI REQUIRED hidapi-libusb)
endif()
set(SOURCES
    src/main.cpp
    src/mainwindow.cpp
    src/network/tcpclient.cpp
    src/network/psktlssocket.h
    src/network/protocol.cpp
    src/network/kpa1500client.cpp
    src/network/catserver.cpp
    src/audio/audioengine.cpp
    src/audio/opusdecoder.cpp
    src/audio/opusencoder.cpp
    src/audio/digitaltxguard.cpp
    src/audio/digitaltxguard.h
    src/audio/sidetonegenerator.cpp
    src/sstv/sstvmoderegistry.cpp
    src/sstv/sstvencoder.cpp
    src/sstv/sstvdecoder.cpp
    src/sstv/sstvstorage.cpp
    src/android/sstvorientation.cpp
    src/android/deviceinfo.cpp
    src/ui/layoutsettingspage.cpp
    src/android/sstvmedia.cpp
    src/hardware/iambickeyer.cpp
    src/hardware/midimapping.cpp
    src/hardware/midiinputrouter.cpp
    src/hardware/ctr2mididevice.cpp
    src/dsp/minipan_rhi.cpp
    src/dsp/poweraverager.cpp
    src/settings/fnkeymemory.cpp
    src/settings/radiosettings.cpp
    src/settings/k4macrobackup.cpp
    src/models/radiostate.cpp
    src/models/menumodel.cpp
    src/ui/radiomanagerdialog.cpp
    src/ui/dualcontrolbutton.cpp
    src/ui/adjustoverlay.cpp
    src/ui/sidecontrolpanel.cpp
    src/ui/bottommenubar.cpp
    src/ui/menuoverlay.cpp
    src/ui/micmeterwidget.cpp
    src/ui/vfowidget.cpp
    src/ui/frequencydisplaywidget.cpp
    src/ui/frequencyentryparser.cpp
    src/ui/vforowwidget.cpp
    src/ui/filterindicatorwidget.cpp
    src/ui/bandpopupwidget.cpp
    src/ui/buttonrowpopup.cpp
    src/ui/displaypopupwidget.cpp
    src/ui/optionsdialog.cpp
    src/ui/ctr2mappingeditor.cpp
    src/ui/inwindowdialog.cpp
    src/ui/digitalaudiosetupdialog.cpp
    src/ui/digitalaudiosetupdialog.h
    src/ui/rightsidepanel.cpp
    src/ui/featuremenubar.cpp
    src/ui/modepopupwidget.cpp
    src/ui/txmeterwidget.cpp
    src/ui/fnpopupwidget.cpp
    src/ui/rxeqpopupwidget.cpp
    src/ui/antennacfgpopup.cpp
    src/ui/lineoutpopup.cpp
    src/ui/lineinpopup.cpp
    src/ui/micinputpopup.cpp
    src/ui/micconfigpopup.cpp
    src/ui/voxpopup.cpp
    src/ui/ssbbwpopup.cpp
    src/ui/keyingweightpopup.cpp
    src/ui/fmplpopup.cpp
    src/ui/dtmfpopup.cpp
    src/ui/txmodepopup.cpp
    src/ui/softwarelistpopup.cpp
    src/ui/dxprefixlistdialog.cpp
    src/ui/sstvscreen.cpp
    src/ui/sstvcomposercanvas.cpp
    src/ui/textdecodewindow.cpp
    src/ui/macrodialog.cpp
    src/ui/notificationwidget.cpp
    src/ui/k4styles.cpp
    src/ui/k4popupbase.cpp
    src/ui/kpa1500panel.cpp
    src/ui/kpa1500window.cpp
    src/ui/sidecontroloverlay.cpp
    src/ui/monoverlay.cpp
    src/ui/baloverlay.cpp
    src/ui/wheelaccumulator.cpp
)

if(QK4_PSK_TLS_OPENSSL)
    list(APPEND SOURCES src/network/psktlssocket_openssl.cpp)
else()
    list(APPEND SOURCES src/network/psktlssocket_qssl.cpp)
endif()

if(IOS)
    # iOS-only AVAudioSession backend (Objective-C++). Needed so the mic can be
    # captured for TX; RX works without it. Built with ARC.
    list(APPEND SOURCES
        src/ios/iosaudiosession.mm src/ios/iosaudiosession.h
        src/ios/iosorientation.mm src/ios/iosorientation.h
        src/ios/iossecurecredentials.mm src/ios/iossecurecredentials.h
        src/ios/iosbluetoothmidi.mm src/ios/iosbluetoothmidi.h)
    set_source_files_properties(
        src/ios/iosaudiosession.mm src/ios/iosorientation.mm src/ios/iossecurecredentials.mm
        src/ios/iosbluetoothmidi.mm
        PROPERTIES COMPILE_FLAGS "-fobjc-arc")
endif()

if(ANDROID)
    # Android: KPOD/HaliKey serial+MIDI keying is stubbed (no-op implementations).
    list(APPEND SOURCES
        src/hardware/kpoddevice.cpp
        src/hardware/halikeydevice.cpp
    )
elseif(IOS)
    # iOS: MIDI keyer only (CoreMIDI via RtMidi). No serial/HID V14 worker; KPOD
    # stays stubbed inside kpoddevice.cpp.
    list(APPEND SOURCES
        src/hardware/kpoddevice.cpp
        src/hardware/halikeydevice.cpp
        src/hardware/halikeyworkerbase.cpp
        src/hardware/halikeymidiworker.cpp
        third_party/rtmidi/RtMidi.cpp
    )
else()
    list(APPEND SOURCES
        src/hardware/kpoddevice.cpp
        src/hardware/halikeydevice.cpp
        src/hardware/halikeyworkerbase.cpp
        src/hardware/halikeyv14worker.cpp
        src/hardware/halikeymidiworker.cpp
        third_party/rtmidi/RtMidi.cpp
    )
endif()

set(HEADERS
    src/mainwindow.h
    src/network/tcpclient.h
    src/network/protocol.h
    src/network/kpa1500client.h
    src/network/catserver.h
    src/audio/audioengine.h
    src/audio/opusdecoder.h
    src/audio/opusencoder.h
    src/audio/sidetonegenerator.h
    src/sstv/sstvmoderegistry.h
    src/sstv/sstvencoder.h
    src/sstv/sstvdecoder.h
    src/sstv/sstvstorage.h
    src/android/sstvorientation.h
    src/android/deviceinfo.h
    src/ui/layoutsettingspage.h
    src/android/sstvmedia.h
    src/hardware/iambickeyer.h
    src/hardware/midimapping.h
    src/hardware/midiinputrouter.h
    src/hardware/ctr2mididevice.h
    src/dsp/minipan_rhi.h
    src/settings/fnkeymemory.h
    src/settings/radiosettings.h
    src/settings/k4macrobackup.h
    src/models/radiostate.h
    src/models/menumodel.h
    src/ui/radiomanagerdialog.h
    src/ui/touchtextedit.h
    src/ui/dualcontrolbutton.h
    src/ui/adjustoverlay.h
    src/ui/sidecontrolpanel.h
    src/ui/bottommenubar.h
    src/ui/menuoverlay.h
    src/ui/micmeterwidget.h
    src/ui/vfowidget.h
    src/ui/frequencyentryparser.h
    src/ui/frequencydisplaywidget.h
    src/ui/vforowwidget.h
    src/ui/filterindicatorwidget.h
    src/ui/bandpopupwidget.h
    src/ui/buttonrowpopup.h
    src/ui/displaypopupwidget.h
    src/ui/optionsdialog.h
    src/ui/ctr2mappingeditor.h
    src/ui/rightsidepanel.h
    src/ui/featuremenubar.h
    src/ui/modepopupwidget.h
    src/ui/txmeterwidget.h
    src/ui/fnpopupwidget.h
    src/ui/rxeqpopupwidget.h
    src/ui/antennacfgpopup.h
    src/ui/lineoutpopup.h
    src/ui/lineinpopup.h
    src/ui/micinputpopup.h
    src/ui/micconfigpopup.h
    src/ui/voxpopup.h
    src/ui/ssbbwpopup.h
    src/ui/keyingweightpopup.h
    src/ui/fmplpopup.h
    src/ui/dtmfpopup.h
    src/ui/txmodepopup.h
    src/ui/softwarelistpopup.h
    src/ui/dxprefixlistdialog.h
    src/ui/sstvscreen.h
    src/ui/sstvcomposercanvas.h
    src/ui/textdecodewindow.h
    src/ui/macrodialog.h
    src/ui/notificationwidget.h
    src/ui/k4styles.h
    src/ui/k4popupbase.h
    src/ui/inwindowpopup.h
    src/ui/inwindowdialog.h
    src/ui/accessibilityteardown.h
    src/ui/kpa1500panel.h
    src/ui/kpa1500window.h
    src/ui/sidecontroloverlay.h
    src/ui/monoverlay.h
    src/ui/baloverlay.h
    src/ui/wheelaccumulator.h
)

if(ANDROID)
    list(APPEND HEADERS
        src/hardware/kpoddevice.h
        src/hardware/halikeydevice.h
    )
elseif(IOS)
    list(APPEND HEADERS
        src/hardware/kpoddevice.h
        src/hardware/halikeydevice.h
        src/hardware/halikeyworkerbase.h
        src/hardware/halikeymidiworker.h
    )
else()
    list(APPEND HEADERS
        src/hardware/kpoddevice.h
        src/hardware/halikeydevice.h
        src/hardware/halikeyworkerbase.h
        src/hardware/halikeyv14worker.h
        src/hardware/halikeymidiworker.h
    )
endif()

# On Android, create Qt executable package target
if(ANDROID)
    qt_add_executable(${PROJECT_NAME} MANUAL_FINALIZATION ${SOURCES} ${HEADERS})
elseif(IOS)
    # Qt for iOS is static and needs qt_add_executable for plugin import.
    # Build with the Xcode generator (qt-cmake defaults to it) and pick the
    # SDK at build time: cmake --build . -- -sdk iphonesimulator
    # Apple's marketing version has exactly three numeric components, while
    # CFBundleVersion has one to three. Keep Android's full version (including
    # a point-release fourth component) separate from these iOS bundle values.
    if(NOT QK4_VERSION_FULL MATCHES "^([0-9]+)\\.([0-9]+)\\.([0-9]+)")
        message(FATAL_ERROR "Cannot derive an iOS marketing version from '${QK4_VERSION_FULL}'.")
    endif()
    set(_qk4_ios_marketing_default "${CMAKE_MATCH_1}.${CMAKE_MATCH_2}.${CMAKE_MATCH_3}")
    set(QK4_IOS_MARKETING_VERSION "${_qk4_ios_marketing_default}" CACHE STRING
        "Three-component iOS marketing version")
    if(NOT QK4_IOS_MARKETING_VERSION MATCHES "^[0-9]+\\.[0-9]+\\.[0-9]+$")
        message(FATAL_ERROR "QK4_IOS_MARKETING_VERSION must contain exactly three numeric components.")
    endif()
    if(NOT DEFINED QK4_IOS_BUILD_NUMBER)
        set(QK4_IOS_BUILD_NUMBER "${QK4_IOS_MARKETING_VERSION}")
    endif()
    if(NOT QK4_IOS_BUILD_NUMBER MATCHES "^[0-9]+(\\.[0-9]+)?(\\.[0-9]+)?$")
        message(FATAL_ERROR "QK4_IOS_BUILD_NUMBER must contain one to three numeric components.")
    endif()
    # Pass a new QK4_IOS_BUILD_NUMBER for each TestFlight/App Store upload.
    set(MACOSX_BUNDLE_BUNDLE_NAME ${PROJECT_NAME})
    set(MACOSX_BUNDLE_BUNDLE_VERSION ${QK4_IOS_BUILD_NUMBER})
    set(MACOSX_BUNDLE_SHORT_VERSION_STRING ${QK4_IOS_MARKETING_VERSION})
    # Bundle identifier. Defaults to the worldwideDX id used for the primary
    # App Store listing; forks and TestFlight builds signed by a different
    # Apple team override with -DQK4_IOS_BUNDLE_ID=your.reverse.dns.id
    set(QK4_IOS_BUNDLE_ID "com.w9wdx.qk4phone" CACHE STRING "iOS bundle identifier")
    set(MACOSX_BUNDLE_GUI_IDENTIFIER "${QK4_IOS_BUNDLE_ID}")
    # App icon: compile the iOS asset catalog (AppIcon) into the bundle.
    set(QK4_IOS_ASSETS "${CMAKE_SOURCE_DIR}/resources/ios/Assets.xcassets")
    set_source_files_properties(${QK4_IOS_ASSETS} PROPERTIES MACOSX_PACKAGE_LOCATION Resources)
    # App privacy manifest. Static Qt's own PrivacyInfo.xcprivacy files are not
    # bundled, so the app declares the required-reason APIs its binary uses.
    set(QK4_IOS_PRIVACY_MANIFEST "${CMAKE_SOURCE_DIR}/resources/ios/PrivacyInfo.xcprivacy")
    set_source_files_properties(${QK4_IOS_PRIVACY_MANIFEST} PROPERTIES MACOSX_PACKAGE_LOCATION Resources)
    qt_add_executable(${PROJECT_NAME} MANUAL_FINALIZATION MACOSX_BUNDLE ${SOURCES} ${HEADERS}
        ${QK4_IOS_ASSETS} ${QK4_IOS_PRIVACY_MANIFEST})
    set_target_properties(${PROJECT_NAME} PROPERTIES
        MACOSX_BUNDLE_INFO_PLIST "${CMAKE_SOURCE_DIR}/resources/Info.plist.ios.in"
        XCODE_ATTRIBUTE_PRODUCT_BUNDLE_IDENTIFIER "${QK4_IOS_BUNDLE_ID}"
        XCODE_ATTRIBUTE_TARGETED_DEVICE_FAMILY "1,2"
        XCODE_ATTRIBUTE_ASSETCATALOG_COMPILER_APPICON_NAME "AppIcon"
        # Sign only the application bundle. A global Xcode signing setting also
        # marks static helper libraries as signable and makes Xcode demand a
        # development team for targets such as qk4_ft8 and qk4_ft8_codec.
        XCODE_ATTRIBUTE_CODE_SIGNING_ALLOWED "YES"
        XCODE_ATTRIBUTE_CODE_SIGN_STYLE "Automatic"
        # Emit a dSYM so App Store Connect can symbolicate crash reports; the
        # CMake Xcode generator otherwise defaults to plain DWARF and archives
        # ship without one (ITMS "Upload Symbols Failed" warning).
        XCODE_ATTRIBUTE_DEBUG_INFORMATION_FORMAT "dwarf-with-dsym"
    )
    # AVAudioSession (src/ios/iosaudiosession.mm) lives in AVFoundation.
    # CoreAudioKit provides the standard Bluetooth MIDI browser
    # (src/ios/iosbluetoothmidi.mm); BLE MIDI peripherals are not discoverable
    # from CoreMIDI until the operator pairs one there.
    target_link_libraries(${PROJECT_NAME} PRIVATE "-framework AVFoundation" "-framework Foundation" "-framework Security" "-framework UIKit" "-framework CoreAudioKit")
    # Static Qt auto-imports every Multimedia plugin. QK4 only uses
    # QAudioSink/QAudioSource/QMediaDevices, which live in QtMultimedia itself,
    # so drop the FFmpeg plugin and its five xcframeworks.
    qt_import_plugins(${PROJECT_NAME} EXCLUDE Qt6::QFFmpegMediaPlugin)
# On macOS, create an app bundle
elseif(APPLE)
    set(MACOSX_BUNDLE_BUNDLE_NAME ${PROJECT_NAME})
    set(MACOSX_BUNDLE_BUNDLE_VERSION ${QK4_VERSION_FULL})
    set(MACOSX_BUNDLE_SHORT_VERSION_STRING ${QK4_VERSION_FULL})
    set(MACOSX_BUNDLE_GUI_IDENTIFIER "com.ai5qk.qk4")
    set(MACOSX_BUNDLE_ICON_FILE QK4.icns)

    # Set the icon file as a resource
    set(APP_ICON_MACOS "${CMAKE_SOURCE_DIR}/resources/QK4.icns")
    set_source_files_properties(${APP_ICON_MACOS} PROPERTIES MACOSX_PACKAGE_LOCATION "Resources")

    add_executable(${PROJECT_NAME} MACOSX_BUNDLE ${SOURCES} ${HEADERS} ${APP_ICON_MACOS})

    # Set the app bundle output directory
    set_target_properties(${PROJECT_NAME} PROPERTIES
        MACOSX_BUNDLE TRUE
        MACOSX_BUNDLE_INFO_PLIST "${CMAKE_SOURCE_DIR}/resources/Info.plist.in"
    )
elseif(WIN32)
    # Configure Windows version resource file
    configure_file(
        ${CMAKE_SOURCE_DIR}/resources/QK4.rc.in
        ${CMAKE_BINARY_DIR}/QK4.rc
        @ONLY
    )
    # WIN32 flag creates a GUI app without console window
    add_executable(${PROJECT_NAME} WIN32 ${SOURCES} ${HEADERS} ${CMAKE_BINARY_DIR}/QK4.rc)
else()
    add_executable(${PROJECT_NAME} ${SOURCES} ${HEADERS})
endif()

target_include_directories(${PROJECT_NAME} PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party/rtmidi
    ${OPUS_INCLUDE_DIRS}
    ${HIDAPI_INCLUDE_DIRS}
)

# Pass version to source code as compile definition
target_compile_definitions(${PROJECT_NAME} PRIVATE
    QK4_VERSION="${QK4_VERSION_FULL}"
)

# Add Qt private headers for QRhi access
get_target_property(QT_GUI_INCLUDE_DIRS Qt6::Gui INTERFACE_INCLUDE_DIRECTORIES)
foreach(dir ${QT_GUI_INCLUDE_DIRS})
    target_include_directories(${PROJECT_NAME} PRIVATE "${dir}/${Qt6_VERSION}")
    target_include_directories(${PROJECT_NAME} PRIVATE "${dir}/${Qt6_VERSION}/QtGui")
endforeach()

# Qt's Android AAudio backend accepts an Android AudioDeviceInfo id through a
# QAudioDevice. The USB headset types missing from Qt's public enumerator need
# the private device factory to create that endpoint.
if(ANDROID)
    get_target_property(QT_MULTIMEDIA_INCLUDE_DIRS Qt6::Multimedia INTERFACE_INCLUDE_DIRECTORIES)
    foreach(dir ${QT_MULTIMEDIA_INCLUDE_DIRS})
        target_include_directories(${PROJECT_NAME} PRIVATE "${dir}/${Qt6_VERSION}")
        target_include_directories(${PROJECT_NAME} PRIVATE "${dir}/${Qt6_VERSION}/QtMultimedia")
    endforeach()
endif()

target_link_libraries(${PROJECT_NAME} PRIVATE
    qk4_ft8
    Qt6::Core
    Qt6::Widgets
    Qt6::Network
    Qt6::Multimedia
    Qt6::Gui
    Qt6::Svg
    ${OPUS_LIBRARIES}
    ${HIDAPI_LIBRARIES}
)
if(NOT IOS AND NOT ANDROID)
    target_link_libraries(${PROJECT_NAME} PRIVATE Qt6::SerialPort)
endif()

# Link GuiPrivate if found via CMake, otherwise private headers are included manually
if(QT_GUI_PRIVATE_FOUND)
    target_link_libraries(${PROJECT_NAME} PRIVATE Qt6::GuiPrivate)
endif()

# Static OpenSSL for the psktlssocket_openssl.cpp TLS-PSK backend.
if(QK4_PSK_TLS_OPENSSL)
    if(NOT QK4_OPENSSL_ROOT)
        message(FATAL_ERROR "QK4_PSK_TLS_OPENSSL requires QK4_OPENSSL_ROOT (prefix with include/ and lib/).")
    endif()
    foreach(_qk4_ssl_file "include/openssl/ssl.h" "lib/libssl.a" "lib/libcrypto.a")
        if(NOT EXISTS "${QK4_OPENSSL_ROOT}/${_qk4_ssl_file}")
            message(FATAL_ERROR "Missing ${QK4_OPENSSL_ROOT}/${_qk4_ssl_file}.")
        endif()
    endforeach()
    unset(_qk4_ssl_file)
    target_compile_definitions(${PROJECT_NAME} PRIVATE QK4_PSK_TLS_OPENSSL)
    target_include_directories(${PROJECT_NAME} PRIVATE "${QK4_OPENSSL_ROOT}/include")
    target_link_libraries(${PROJECT_NAME} PRIVATE
        "${QK4_OPENSSL_ROOT}/lib/libssl.a"
        "${QK4_OPENSSL_ROOT}/lib/libcrypto.a"
    )
endif()

# macOS frameworks for KPOD hotplug detection (IOKit)
if(APPLE AND NOT IOS)
    target_link_libraries(${PROJECT_NAME} PRIVATE
        "-framework IOKit"
        "-framework CoreFoundation"
    )
endif()

# RtMidi platform-specific MIDI backend
if(ANDROID)
    # No RtMidi backend on Android (HaliKey/KPOD serial+MIDI stubbed).
elseif(IOS)
    # iOS uses the CoreMIDI backend (RtMidi guards the bits unavailable on iOS).
    target_compile_definitions(${PROJECT_NAME} PRIVATE __MACOSX_CORE__)
    target_link_libraries(${PROJECT_NAME} PRIVATE
        "-framework CoreMIDI"
        "-framework CoreAudio"
        "-framework CoreFoundation"
    )
elseif(APPLE)
    target_compile_definitions(${PROJECT_NAME} PRIVATE __MACOSX_CORE__)
    target_link_libraries(${PROJECT_NAME} PRIVATE
        "-framework CoreMIDI"
        "-framework CoreAudio"
    )
elseif(WIN32)
    target_compile_definitions(${PROJECT_NAME} PRIVATE __WINDOWS_MM__)
    target_link_libraries(${PROJECT_NAME} PRIVATE winmm)
else()
    target_compile_definitions(${PROJECT_NAME} PRIVATE __LINUX_ALSA__)
    target_link_libraries(${PROJECT_NAME} PRIVATE asound)
endif()

# Compile shaders for QRhi (Metal/DirectX/Vulkan/OpenGL)
qt6_add_shaders(${PROJECT_NAME} "panadapter_shaders"
    BATCHABLE
    PRECOMPILE
    PREFIX "/shaders"
    FILES
        src/dsp/shaders/spectrum.vert
        src/dsp/shaders/spectrum.frag
        src/dsp/shaders/spectrum_blue.vert
        src/dsp/shaders/spectrum_blue_amp.frag
        src/dsp/shaders/waterfall.vert
        src/dsp/shaders/waterfall.frag
        src/dsp/shaders/overlay.vert
        src/dsp/shaders/overlay.frag
)

# Embed Inter font family for crisp HD rendering
qt_add_resources(${PROJECT_NAME} "fonts"
    PREFIX "/"
    BASE "resources"
    FILES
        resources/fonts/Inter-Regular.ttf
        resources/fonts/Inter-Medium.ttf
        resources/fonts/Inter-SemiBold.ttf
        resources/fonts/Inter-Bold.ttf
)

# Embed UI icons (SVG)
qt_add_resources(${PROJECT_NAME} "icons"
    PREFIX "/"
    BASE "resources"
    FILES
        resources/icons/check.svg
        resources/icons/globe.svg
        resources/icons/help.svg
)

if(ANDROID)
    set_target_properties(${PROJECT_NAME} PROPERTIES
        # Keep the phone build installable alongside an existing QK4 APK that
        # may be signed with a different developer certificate.
        QT_ANDROID_PACKAGE_NAME "com.w9wdx.qk4phone"
        QT_ANDROID_MIN_SDK_VERSION 26
        QT_ANDROID_TARGET_SDK_VERSION 34
        QT_ANDROID_PACKAGE_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/android"
    )

    # Qt ships the Android OpenSSL TLS backend plugin, but not OpenSSL itself.
    # Bundle the ARM64 OpenSSL 3 runtime under suffixed names so it cannot be
    # confused with Android's system SSL libraries.  main.cpp selects this
    # suffix before QSslSocket is first used.
    set(QK4_ANDROID_OPENSSL_DIR
        "${CMAKE_CURRENT_SOURCE_DIR}/third_party/android/openssl/arm64-v8a")
    set(QK4_ANDROID_OPENSSL_LIBS
        "${QK4_ANDROID_OPENSSL_DIR}/libcrypto_3.so"
        "${QK4_ANDROID_OPENSSL_DIR}/libssl_3.so")
    foreach(_qk4_openssl_library IN LISTS QK4_ANDROID_OPENSSL_LIBS)
        if(NOT EXISTS "${_qk4_openssl_library}")
            message(FATAL_ERROR "Missing bundled Android OpenSSL runtime: ${_qk4_openssl_library}")
        endif()
    endforeach()
    set_property(TARGET ${PROJECT_NAME} APPEND PROPERTY
        QT_ANDROID_EXTRA_LIBS ${QK4_ANDROID_OPENSSL_LIBS})
    unset(_qk4_openssl_library)
    # Qt 6.11 encodes Android permission entries as structured metadata.  The
    # direct property strings used by older Qt releases produce invalid APK
    # deployment JSON, so use Qt's helper to retain the required permissions.
    _qt_internal_add_android_permission(${PROJECT_NAME}
        NAME "android.permission.INTERNET")
    _qt_internal_add_android_permission(${PROJECT_NAME}
        NAME "android.permission.RECORD_AUDIO")
endif()

# =============================================================================
# Deployment / Bundling - Create self-contained distributable app
# =============================================================================

if(APPLE AND NOT IOS)
    # Find macdeployqt
    find_program(MACDEPLOYQT_EXECUTABLE macdeployqt HINTS "${Qt6_DIR}/../../../bin")

    # OpenSSL locations (check both Apple Silicon and Intel paths)
    set(OPENSSL_SEARCH_PATHS
        "/opt/homebrew/opt/openssl@3/lib"   # Apple Silicon
        "/usr/local/opt/openssl@3/lib"      # Intel Mac
        "/opt/homebrew/opt/openssl/lib"
        "/usr/local/opt/openssl/lib"
    )

    foreach(OPENSSL_PATH ${OPENSSL_SEARCH_PATHS})
        if(EXISTS "${OPENSSL_PATH}/libssl.3.dylib")
            set(OPENSSL_LIB_DIR ${OPENSSL_PATH})
            break()
        endif()
    endforeach()

    if(OPENSSL_LIB_DIR)
        message(STATUS "Found OpenSSL at: ${OPENSSL_LIB_DIR}")
    else()
        message(WARNING "OpenSSL not found - TLS/PSK will not be available in bundled app")
    endif()

    # Get the real (resolved) path for OpenSSL - Homebrew uses symlinks
    execute_process(
        COMMAND realpath "${OPENSSL_LIB_DIR}"
        OUTPUT_VARIABLE OPENSSL_REAL_DIR
        OUTPUT_STRIP_TRAILING_WHITESPACE
    )
    message(STATUS "OpenSSL real path: ${OPENSSL_REAL_DIR}")

    # Custom target to create distributable app bundle
    add_custom_target(deploy
        COMMAND ${MACDEPLOYQT_EXECUTABLE} "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app" -always-overwrite
        # Copy OpenSSL libraries
        COMMAND ${CMAKE_COMMAND} -E make_directory "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app/Contents/Frameworks"
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "${OPENSSL_LIB_DIR}/libssl.3.dylib"
            "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app/Contents/Frameworks/"
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "${OPENSSL_LIB_DIR}/libcrypto.3.dylib"
            "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app/Contents/Frameworks/"
        # Copy Opus library
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "${OPUS_LIBRARIES}"
            "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app/Contents/Frameworks/"
        # Copy HIDAPI library
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "${HIDAPI_LIBRARIES}"
            "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app/Contents/Frameworks/"
        # Fix OpenSSL library paths - use real Cellar path for -change
        COMMAND install_name_tool -id "@executable_path/../Frameworks/libssl.3.dylib"
            "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app/Contents/Frameworks/libssl.3.dylib"
        COMMAND install_name_tool -id "@executable_path/../Frameworks/libcrypto.3.dylib"
            "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app/Contents/Frameworks/libcrypto.3.dylib"
        COMMAND install_name_tool -change "${OPENSSL_REAL_DIR}/libcrypto.3.dylib"
            "@executable_path/../Frameworks/libcrypto.3.dylib"
            "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app/Contents/Frameworks/libssl.3.dylib"
        # Fix Opus library path
        COMMAND install_name_tool -id "@executable_path/../Frameworks/libopus.dylib"
            "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app/Contents/Frameworks/libopus.dylib" || true
        COMMAND install_name_tool -id "@executable_path/../Frameworks/libopus.0.dylib"
            "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app/Contents/Frameworks/libopus.0.dylib" || true
        # Fix HIDAPI library path
        COMMAND install_name_tool -id "@executable_path/../Frameworks/libhidapi.dylib"
            "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app/Contents/Frameworks/libhidapi.dylib" || true
        # Re-sign the app bundle (required after modifying libraries)
        # Uses ad-hoc signing by default; set CODESIGN_IDENTITY for Developer ID
        COMMAND codesign --force --deep --sign "$ENV{CODESIGN_IDENTITY}"
            "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app" ||
            codesign --force --deep --sign - "${CMAKE_BINARY_DIR}/${PROJECT_NAME}.app"
        COMMENT "Creating deployable app bundle with all dependencies..."
        DEPENDS ${PROJECT_NAME}
    )

elseif(WIN32)
    # Find windeployqt
    find_program(WINDEPLOYQT_EXECUTABLE windeployqt HINTS "${Qt6_DIR}/../../../bin")

    # Custom target to create distributable package
    add_custom_target(deploy
        COMMAND ${WINDEPLOYQT_EXECUTABLE} --release --no-translations
            "$<TARGET_FILE:${PROJECT_NAME}>"
        COMMENT "Deploying Qt dependencies for Windows..."
        DEPENDS ${PROJECT_NAME}
    )
endif()

if(ANDROID OR IOS)
    qt_finalize_executable(${PROJECT_NAME})
endif()

if(BUILD_TESTING AND NOT ANDROID AND NOT IOS)
    find_package(Qt6 REQUIRED COMPONENTS Test)
    qt_add_executable(test_frequencyentryparser
        tests/test_frequencyentryparser.cpp
        src/ui/frequencyentryparser.cpp
        src/ui/frequencyentryparser.h
    )
    target_include_directories(test_frequencyentryparser PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src)
    target_link_libraries(test_frequencyentryparser PRIVATE Qt6::Core Qt6::Test)
    add_test(NAME frequencyentryparser COMMAND test_frequencyentryparser)

    qt_add_executable(test_radiostate
        tests/test_radiostate.cpp
        src/models/radiostate.cpp
        src/models/radiostate.h
    )
    target_include_directories(test_radiostate PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src)
    target_link_libraries(test_radiostate PRIVATE Qt6::Core Qt6::Test)
    add_test(NAME radiostate COMMAND test_radiostate)

    qt_add_executable(test_modepopupwidget
        tests/test_modepopupwidget.cpp
        src/ui/modepopupwidget.cpp
        src/ui/modepopupwidget.h
        src/ui/k4popupbase.cpp
        src/ui/k4popupbase.h
        src/ui/k4styles.cpp
        src/ui/k4styles.h
    )
    target_include_directories(test_modepopupwidget PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src)
    target_link_libraries(test_modepopupwidget PRIVATE Qt6::Core Qt6::Gui Qt6::Widgets Qt6::Test)
    add_test(NAME modepopupwidget COMMAND test_modepopupwidget)

    qt_add_executable(test_sstvencoder
        tests/test_sstvencoder.cpp
        src/sstv/sstvmoderegistry.cpp
        src/sstv/sstvmoderegistry.h
        src/sstv/sstvencoder.cpp
        src/sstv/sstvencoder.h
        src/sstv/sstvdecoder.cpp
        src/sstv/sstvdecoder.h
    )
    target_include_directories(test_sstvencoder PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src)
    target_link_libraries(test_sstvencoder PRIVATE Qt6::Core Qt6::Gui Qt6::Test)
    add_test(NAME sstvencoder COMMAND test_sstvencoder)

    qt_add_executable(test_sstvcomposer
        tests/test_sstvcomposer.cpp
        src/ui/sstvcomposercanvas.cpp
        src/ui/sstvcomposercanvas.h
    )
    target_include_directories(test_sstvcomposer PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src)
    target_link_libraries(test_sstvcomposer PRIVATE Qt6::Core Qt6::Gui Qt6::Widgets Qt6::Test)
    add_test(NAME sstvcomposer COMMAND test_sstvcomposer)

    qt_add_executable(test_sstvstorage
        tests/test_sstvstorage.cpp
        src/sstv/sstvstorage.cpp
        src/sstv/sstvstorage.h
    )
    target_include_directories(test_sstvstorage PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src)
    target_link_libraries(test_sstvstorage PRIVATE Qt6::Core Qt6::Gui Qt6::Test)
    add_test(NAME sstvstorage COMMAND test_sstvstorage)
endif()
