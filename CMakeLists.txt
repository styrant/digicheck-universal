cmake_minimum_required(VERSION 3.24)   # muscriptor.cpp needs 3.24

# Fully static MSVC runtime: the .exe runs on any Windows 10/11 PC without installers.
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")

# One version for everything (app, tools, installer, a future plugin): major.minor from the VERSION file's
# first line; the patch counts CI builds since the build number on its second line (0 for local builds).
file(STRINGS "${CMAKE_CURRENT_SOURCE_DIR}/VERSION" DCU_VERSION_LINES LIMIT_COUNT 2)
list(GET DCU_VERSION_LINES 0 DCU_VERSION_MAJOR_MINOR)
list(LENGTH DCU_VERSION_LINES DCU_VERSION_NLINES)
set(DCU_VERSION_BASE 0)
if(DCU_VERSION_NLINES GREATER 1)
    list(GET DCU_VERSION_LINES 1 DCU_VERSION_BASE)
endif()
if(DEFINED ENV{GITHUB_RUN_NUMBER})
    math(EXPR DCU_VERSION_PATCH "$ENV{GITHUB_RUN_NUMBER} - ${DCU_VERSION_BASE}")
    if(DCU_VERSION_PATCH LESS 0)
        set(DCU_VERSION_PATCH 0)
    endif()
    set(DCU_VERSION "${DCU_VERSION_MAJOR_MINOR}.${DCU_VERSION_PATCH}")
else()
    set(DCU_VERSION "${DCU_VERSION_MAJOR_MINOR}.0")
endif()

project(Spectroscope VERSION ${DCU_VERSION} LANGUAGES C CXX)
message(STATUS "Ultimate Audio Viewer ${DCU_VERSION}")
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# the plugin is a shared library: everything linked into it (ggml, the transcription engine) must be PIC
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

include(FetchContent)

# JUCE: use a local checkout if given (-DJUCE_DIR=...), otherwise download the pinned release.
set(JUCE_DIR "" CACHE PATH "Path to a local JUCE checkout")
if(JUCE_DIR)
    add_subdirectory(${JUCE_DIR} juce EXCLUDE_FROM_ALL)
else()
    FetchContent_Declare(JUCE
        GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
        GIT_TAG 9.0.7
        GIT_SHALLOW TRUE)
    FetchContent_MakeAvailable(JUCE)
endif()

# ---- Chords & melody: NeuralNote v2's transcription engine, muscriptor.cpp (MIT), pinned to the commit
# that styrant/NeuralNote uses as its submodule. It fetches ggml itself. With the Vulkan SDK installed
# it is built with GPU support (Vulkan, loaded lazily so the app still starts without it); otherwise
# it runs on the CPU. Its headers need C++23, so it sits behind dcu_transcribe, a small C++23 library
# with a plain C++20 interface (Source/transcribe/TranscribeEngine.h): the app itself stays C++20.
set(MUSCRIPTOR_DIR "" CACHE PATH "Path to a local muscriptor.cpp checkout")
set(MUSCRIPTOR_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(MUSCRIPTOR_BUILD_BENCH OFF CACHE BOOL "" FORCE)
if(MUSCRIPTOR_DIR)
    add_subdirectory(${MUSCRIPTOR_DIR}/cpp muscriptor EXCLUDE_FROM_ALL)
else()
    FetchContent_Declare(muscriptor
        GIT_REPOSITORY https://github.com/DamRsn/muscriptor.cpp.git
        GIT_TAG 8589219cc3b584bce970f95aec2ec4a04e53b280
        SOURCE_SUBDIR cpp)
    FetchContent_MakeAvailable(muscriptor)
endif()

add_library(dcu_transcribe STATIC Source/transcribe/TranscribeEngine.cpp)
target_compile_features(dcu_transcribe PRIVATE cxx_std_23)
target_link_libraries(dcu_transcribe PRIVATE muscriptor_ggml)      # PRIVATE: C++23 doesn't reach the app
if(MUSCRIPTOR_VULKAN)
    target_compile_definitions(dcu_transcribe PRIVATE DCU_TRANSCRIBE_GPU)
endif()

# Ultimate Audio Viewer (UAV): files carry the full name, the UI says UAV (Source/AppInfo.h). The CMake
# target names (Spectroscope, DigiCheckUniversal, TargetBuilder) are the project's internal ones.
juce_add_gui_app(Spectroscope
    PRODUCT_NAME "Ultimate Audio Viewer"
    COMPANY_NAME "Styrant Audio"
    BUNDLE_ID "com.digicheckuniversal.spectroscope"      # fixed now so it never changes (docs/VST3.md)
    ICON_BIG "${CMAKE_CURRENT_SOURCE_DIR}/Resources/icon.png"
    ICON_SMALL "${CMAKE_CURRENT_SOURCE_DIR}/Resources/icon.png")

juce_generate_juce_header(Spectroscope)

# Everything but the app shell (Main.cpp) and the standalone-only audio input (AudioEngine, WASAPI
# loopback) is shared code that a future plugin target builds unchanged: see docs/VST3.md.
set(DCU_SHARED_SOURCES
    Source/AnalysisEngine.cpp
    Source/Reassigner.cpp
    Source/LoudnessMeter.cpp
    Source/SpectrogramView.cpp
    Source/SettingsDialog.cpp
    Source/BottomBar.cpp
    Source/analyzer/PluginProcessor.cpp
    Source/analyzer/ui/AnalyzerView.cpp
    Source/analyzer/ui/SettingsPanel.cpp
    Source/key/KeyNet.cpp
    Source/key/KeyNetBase.cpp
    Source/key/KeyNetAvx2.cpp
    Source/key/KeyCqt.cpp
    Source/key/KeyFinder.cpp
    Source/key/KeyPage.cpp
    Source/balance/TonalAnalysis.cpp
    Source/balance/LiveBalance.cpp
    Source/balance/TargetLibrary.cpp
    Source/balance/BalanceView.cpp
    Source/transcribe/Harmony.cpp
    Source/transcribe/Resample.cpp
    Source/transcribe/ModelStore.cpp
    Source/transcribe/TranscriptionSession.cpp
    Source/transcribe/TranscriptionPlayer.cpp
    Source/transcribe/NoteFilter.cpp
    Source/scope/ScopeModel.cpp
    Source/scope/ScopeTheme.cpp
    Source/scope/ScopePage.cpp
    Source/monitor/MonitorModel.cpp
    Source/monitor/MonitorPage.cpp
    Source/fft/FftAnalyzer.cpp
    Source/fft/FftView.cpp
    Source/listen/BandIsolator.cpp
    Source/listen/ListenPanel.cpp
    Source/AppInfo.cpp
    Source/ClipboardImage.cpp
    Source/CrashReport.cpp
    Source/bridge/Bridge.cpp
    Source/reference/ReferenceTrack.cpp
    Source/reference/ReferencePanel.cpp
    Source/MainComponent.cpp            # the main view: the app window and the plugin editor both show it
    Source/AudioEngine.cpp              # the standalone's audio input (the plugin never creates one)
    Source/LoopbackCapture.cpp)

target_sources(Spectroscope PRIVATE
    Source/Main.cpp
    Source/HdrInfo.cpp
    Source/LayoutCheck.cpp
    ${DCU_SHARED_SOURCES})

# Key finder model (OpenKeyScan KeyNet, MIT; exported by tools/export_keynet.py)
juce_add_binary_data(SpectroscopeData SOURCES Resources/keynet.bin)
target_link_libraries(Spectroscope PRIVATE SpectroscopeData)

# the network's matrix maths is the only hot loop that benefits from AVX2 / FMA: KeyNetAvx2.cpp is built
# with them and KeyNetBase.cpp without; KeyNet picks one at run time (CPUs without AVX2 must never run it)
if(MSVC AND CMAKE_CXX_COMPILER_ID STREQUAL "Clang")     # clang-cl: /arch:AVX2 alone doesn't turn on FMA
    set_source_files_properties(Source/key/KeyNetAvx2.cpp PROPERTIES COMPILE_OPTIONS "/O2;/arch:AVX2;/fp:fast;/clang:-mfma")
    set_source_files_properties(Source/key/KeyNetBase.cpp PROPERTIES COMPILE_OPTIONS "/O2;/fp:fast")
elseif(MSVC)
    set_source_files_properties(Source/key/KeyNetAvx2.cpp PROPERTIES COMPILE_OPTIONS "/O2;/arch:AVX2;/fp:fast")
    set_source_files_properties(Source/key/KeyNetBase.cpp PROPERTIES COMPILE_OPTIONS "/O2;/fp:fast")
else()
    set_source_files_properties(Source/key/KeyNetAvx2.cpp PROPERTIES COMPILE_OPTIONS "-O3;-mavx2;-mfma")
    set_source_files_properties(Source/key/KeyNetBase.cpp PROPERTIES COMPILE_OPTIONS "-O3")
endif()

target_compile_definitions(Spectroscope PRIVATE
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_APPLICATION_NAME_STRING="$<TARGET_PROPERTY:Spectroscope,JUCE_PRODUCT_NAME>"
    JUCE_APPLICATION_VERSION_STRING="$<TARGET_PROPERTY:Spectroscope,JUCE_VERSION>"
    JUCE_WASAPI=1
    JUCE_DIRECTSOUND=0
    JUCE_ASIO=1)               # ASIO SDK headers are bundled with JUCE (GPLv3), personal use

target_link_libraries(Spectroscope
    PRIVATE
        dcu_transcribe
        juce::juce_cryptography
        juce::juce_audio_utils
        juce::juce_audio_devices
        juce::juce_gui_extra
        juce::juce_opengl
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags)

if(WIN32)
    target_link_libraries(Spectroscope PRIVATE ole32 dbghelp)
endif()

# ---- The VST3 version: the same views as an analysis plugin, with a sidechain input, the host's tempo and
# transport (Scope Sync) and band listening. Codes fixed for good: hosts store them in their projects.
option(DCU_BUILD_VST3 "Build the VST3 plugin" ON)
# Symbols for crash reports (Source/CrashReport.h): debug info in the objects (/Z7, works with ccache) and
# a PDB per binary in build/symbols (kept out of the exe / VST3 bundle; CI keeps them as an artifact).
# /OPT:REF and /OPT:ICF are restated because /DEBUG would otherwise turn them off.
file(MAKE_DIRECTORY ${CMAKE_BINARY_DIR}/symbols)
function(dcu_symbols target binary pdbname)
    if(MSVC)
        target_compile_options(${target} PRIVATE /Z7)
        target_link_options(${binary} PRIVATE /DEBUG /OPT:REF /OPT:ICF "/PDB:${CMAKE_BINARY_DIR}/symbols/${pdbname}.pdb")
    endif()
endfunction()
dcu_symbols(Spectroscope Spectroscope Spectroscope)

if(DCU_BUILD_VST3)
    juce_add_plugin(DigiCheckUniversal
        PRODUCT_NAME "Ultimate Audio Viewer"           # the bundle: Ultimate Audio Viewer.vst3
        COMPANY_NAME "Styrant Audio"           # (the plugin and manufacturer codes stay, so projects still find it)
        BUNDLE_ID "com.digicheckuniversal.plugin"
        PLUGIN_MANUFACTURER_CODE Dcun
        PLUGIN_CODE Dcu1
        FORMATS VST3
        VST3_CATEGORIES Analyzer Tools
        IS_SYNTH FALSE
        NEEDS_MIDI_INPUT FALSE
        NEEDS_MIDI_OUTPUT FALSE
        IS_MIDI_EFFECT FALSE
        EDITOR_WANTS_KEYBOARD_FOCUS TRUE
        COPY_PLUGIN_AFTER_BUILD FALSE
        VERSION ${DCU_VERSION})
    juce_generate_juce_header(DigiCheckUniversal)
    target_sources(DigiCheckUniversal PRIVATE
        Source/plugin/PluginProcessor.cpp
        Source/plugin/PluginEditor.cpp
        Source/plugin/InstanceLink.cpp
        ${DCU_SHARED_SOURCES})
    target_compile_definitions(DigiCheckUniversal PUBLIC
        JUCE_WEB_BROWSER=0
        JUCE_USE_CURL=0
        JUCE_VST3_CAN_REPLACE_VST2=0
        JUCE_WASAPI=1
        JUCE_DIRECTSOUND=0
        JUCE_ASIO=0)               # a plugin never opens an audio device of its own (the Key page's preview uses Windows Audio)
    target_link_libraries(DigiCheckUniversal
        PRIVATE
            SpectroscopeData
            dcu_transcribe
            juce::juce_cryptography
            juce::juce_audio_utils
            juce::juce_audio_devices
            juce::juce_gui_extra
            juce::juce_opengl
        PUBLIC
            juce::juce_recommended_config_flags
            juce::juce_recommended_lto_flags
            juce::juce_recommended_warning_flags)
    if(WIN32)
        target_link_libraries(DigiCheckUniversal PRIVATE ole32 dbghelp)
    endif()

    dcu_symbols(DigiCheckUniversal DigiCheckUniversal_VST3 DigiCheckUniversal)

    # UAV Bridge: a tiny VST3 that only sends its track to the app's From DAW input (no analysis, no
    # OpenGL, no data), with codes of its own so it can sit next to the full plugin
    juce_add_plugin(UAVBridge
        PRODUCT_NAME "UAV Bridge"                      # UAV Bridge.vst3 (was Ultimate Audio Viewer Bridge.vst3)
        COMPANY_NAME "Styrant Audio"
        BUNDLE_ID "com.digicheckuniversal.bridge"
        PLUGIN_MANUFACTURER_CODE Dcun
        PLUGIN_CODE Dcub
        FORMATS VST3
        VST3_CATEGORIES Fx Tools
        IS_SYNTH FALSE
        NEEDS_MIDI_INPUT FALSE
        NEEDS_MIDI_OUTPUT FALSE
        IS_MIDI_EFFECT FALSE
        EDITOR_WANTS_KEYBOARD_FOCUS FALSE
        COPY_PLUGIN_AFTER_BUILD FALSE
        VERSION ${DCU_VERSION})
    juce_generate_juce_header(UAVBridge)
    target_sources(UAVBridge PRIVATE Source/bridgeplugin/BridgePlugin.cpp Source/bridge/Bridge.cpp)
    target_compile_definitions(UAVBridge PUBLIC
        JUCE_WEB_BROWSER=0
        JUCE_USE_CURL=0
        JUCE_VST3_CAN_REPLACE_VST2=0)
    target_link_libraries(UAVBridge
        PRIVATE
            juce::juce_audio_processors
        PUBLIC
            juce::juce_recommended_config_flags
            juce::juce_recommended_lto_flags
            juce::juce_recommended_warning_flags)
    dcu_symbols(UAVBridge UAVBridge_VST3 UAVBridge)

    # loads the Bridge VST3 like a DAW: pass-through bit for bit, and its audio arrives in shared memory
    juce_add_console_app(bridge_plugin_test PRODUCT_NAME "bridge_plugin_test")
    target_sources(bridge_plugin_test PRIVATE tests/bridge_plugin_test.cpp Source/bridge/Bridge.cpp)
    target_compile_definitions(bridge_plugin_test PRIVATE JUCE_PLUGINHOST_VST3=1 JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0 JUCE_STANDALONE_APPLICATION=1)
    target_link_libraries(bridge_plugin_test PRIVATE juce::juce_audio_processors juce::juce_recommended_config_flags)
    juce_generate_juce_header(bridge_plugin_test)

    # a minimal host: loads the built VST3 with a sidechain and a play head (tests/plugin_host_test.cpp)
    juce_add_console_app(plugin_host_test PRODUCT_NAME "plugin_host_test")
    target_sources(plugin_host_test PRIVATE tests/plugin_host_test.cpp)
    target_compile_definitions(plugin_host_test PRIVATE JUCE_MODAL_LOOPS_PERMITTED=1 JUCE_PLUGINHOST_VST3=1 JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0 JUCE_STANDALONE_APPLICATION=1)
    target_link_libraries(plugin_host_test PRIVATE juce::juce_audio_utils juce::juce_gui_extra juce::juce_recommended_config_flags)
    juce_generate_juce_header(plugin_host_test)
endif()

# Stand-alone DSP calibration test (no JUCE)
add_executable(dsp_test tests/dsp_test.cpp Source/Reassigner.cpp)
add_executable(loudness_test tests/loudness_test.cpp Source/LoudnessMeter.cpp)
add_executable(analyzer_dsp_test tests/analyzer_dsp_test.cpp)   # Spectrum Analyzer 2's own DSP tests
add_executable(key_test tests/key_test.cpp Source/key/KeyNet.cpp Source/key/KeyNetBase.cpp Source/key/KeyNetAvx2.cpp Source/key/KeyCqt.cpp)   # key finder vs PyTorch / librosa
add_executable(balance_test tests/balance_test.cpp Source/balance/TonalAnalysis.cpp)       # tonal balance measurement
add_executable(harmony_test tests/harmony_test.cpp Source/transcribe/Harmony.cpp Source/transcribe/Resample.cpp Source/transcribe/NoteFilter.cpp)   # chords, melody, key, resampling
add_executable(fft_test tests/fft_test.cpp Source/fft/FftAnalyzer.cpp)                       # the Analyzer's FFT style
add_executable(monitor_test tests/monitor_test.cpp Source/monitor/MonitorModel.cpp Source/LoudnessMeter.cpp)   # the Monitor page's meters
add_executable(isolator_test tests/isolator_test.cpp Source/listen/BandIsolator.cpp)          # VST3 band listening
add_executable(scope_test tests/scope_test.cpp Source/scope/ScopeModel.cpp)                  # the oscilloscope engine
add_executable(transcribe_test tests/transcribe_test.cpp Source/transcribe/Harmony.cpp Source/transcribe/Resample.cpp)  # the engine end to end
target_link_libraries(transcribe_test PRIVATE dcu_transcribe)
juce_add_console_app(player_test PRODUCT_NAME "player_test")       # the Key page's playback, without a sound card
target_sources(player_test PRIVATE tests/player_test.cpp Source/transcribe/TranscriptionPlayer.cpp)
target_compile_definitions(player_test PRIVATE JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0 JUCE_STANDALONE_APPLICATION=1)
target_link_libraries(player_test PRIVATE juce::juce_audio_utils juce::juce_recommended_config_flags)
juce_generate_juce_header(player_test)

juce_add_console_app(bridge_test)                                                           # the DAW bridge's shared memory
juce_generate_juce_header(bridge_test)
target_sources(bridge_test PRIVATE tests/bridge_test.cpp Source/bridge/Bridge.cpp)
target_compile_definitions(bridge_test PRIVATE JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0)
target_link_libraries(bridge_test PRIVATE juce::juce_core PUBLIC juce::juce_recommended_config_flags)

juce_add_console_app(target_loader_test)                                                    # reading target files
juce_generate_juce_header(target_loader_test)
target_sources(target_loader_test PRIVATE tests/target_loader_test.cpp Source/balance/TargetLibrary.cpp Source/balance/TonalAnalysis.cpp Source/AppInfo.cpp)
target_compile_definitions(target_loader_test PRIVATE JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0)
target_link_libraries(target_loader_test PRIVATE juce::juce_core PUBLIC juce::juce_recommended_config_flags)

# TargetBuilder: window app (and --cli mode) that makes tonal balance targets from songs
juce_add_gui_app(TargetBuilder
    PRODUCT_NAME "Ultimate Audio Viewer Target Builder"
    COMPANY_NAME "Styrant Audio"
    BUNDLE_ID "com.digicheckuniversal.targetbuilder"
    ICON_BIG "${CMAKE_CURRENT_SOURCE_DIR}/Resources/icon.png"
    ICON_SMALL "${CMAKE_CURRENT_SOURCE_DIR}/Resources/icon.png")
juce_generate_juce_header(TargetBuilder)
target_sources(TargetBuilder PRIVATE
    Source/tools/TargetBuilderApp.cpp
    Source/tools/TargetBuilderCli.cpp
    Source/tools/TargetCore.cpp
    Source/AppInfo.cpp
    Source/balance/TonalAnalysis.cpp)
target_compile_definitions(TargetBuilder PRIVATE
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_APPLICATION_NAME_STRING="$<TARGET_PROPERTY:TargetBuilder,JUCE_PRODUCT_NAME>"
    JUCE_APPLICATION_VERSION_STRING="$<TARGET_PROPERTY:TargetBuilder,JUCE_VERSION>")
target_link_libraries(TargetBuilder
    PRIVATE juce::juce_audio_formats juce::juce_gui_extra
    PUBLIC juce::juce_recommended_config_flags juce::juce_recommended_lto_flags juce::juce_recommended_warning_flags)
