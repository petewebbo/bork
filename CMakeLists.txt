cmake_minimum_required(VERSION 3.16)
project(bork VERSION 0.1.0 LANGUAGES C CXX)


set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

option(USE_JACK "Build PortAudio's JACK backend" OFF)
if(USE_JACK)
    # PortAudio 19.7's CMake build enables JACK only on non-Apple Unix.
    if(NOT UNIX OR APPLE)
        message(FATAL_ERROR "USE_JACK requires a non-Apple Unix system with JACK development files")
    endif()
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(JACK REQUIRED IMPORTED_TARGET jack)
endif()
set(PA_USE_JACK ${USE_JACK} CACHE BOOL "Enable PortAudio JACK support" FORCE)

include(FetchContent)
# PortAudio 19.7 predates CMake 4's minimum-policy requirement.
if(CMAKE_VERSION VERSION_GREATER_EQUAL 4.0)
    set(CMAKE_POLICY_VERSION_MINIMUM 3.5)
endif()
set(PA_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(PA_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(PA_BUILD_SHARED OFF CACHE BOOL "" FORCE)
set(PA_BUILD_STATIC ON CACHE BOOL "" FORCE)
FetchContent_Declare(portaudio
    GIT_REPOSITORY https://github.com/PortAudio/portaudio.git
    GIT_TAG v19.7.0
    GIT_SHALLOW TRUE
)
FetchContent_Declare(fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt.git
    GIT_TAG 11.1.4
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(portaudio fmt)
if(USE_JACK)
    target_link_libraries(portaudio_static PkgConfig::JACK)
endif()
include(cmake/SPSCQueue.cmake)

include(cmake/CPM.cmake)
CPMAddPackage(
    NAME AudioFile
    GITHUB_REPOSITORY adamstark/AudioFile
    VERSION 1.1.3
    GIT_TAG 1.1.3
    OPTIONS "BUILD_TESTS OFF" "BUILD_EXAMPLES OFF"
)

include(cmake/FTXUI.cmake)
find_package(Threads REQUIRED)

set(BORK_UI_SOURCES
    src/ui/pattern_grid.cpp
    src/ui/editor_component.cpp
    src/ui/run_tui.cpp
)
add_executable(bork src/app/main.cpp ${BORK_UI_SOURCES})
target_include_directories(bork PRIVATE src)
target_link_libraries(bork PRIVATE
    fmt::fmt
    portaudio_static
    AudioFile
    SPSCQueue::SPSCQueue
    Threads::Threads
    ftxui::ftxui
)
if(USE_JACK)
    target_compile_definitions(bork PRIVATE BORK_USE_JACK)
endif()

# add_executable(bork_preview src/app/preview.cpp ${BORK_UI_SOURCES})
# target_include_directories(bork_preview PRIVATE src)
# target_link_libraries(bork_preview PRIVATE
    # ftxui::ftxui SPSCQueue::SPSCQueue Threads::Threads)

include(CTest)
if(BUILD_TESTING)
    add_executable(bork_tests
        tests/main.cpp
        tests/portaudio_test.cpp
        tests/grid_tui_test.cpp
        tests/pattern_switch_test.cpp
        tests/edit_batch_test.cpp
        tests/selection_clipboard_test.cpp
        tests/playhead_test.cpp
        tests/ui_component_test.cpp
        ${BORK_UI_SOURCES}
    )
    target_include_directories(bork_tests PRIVATE src)
    target_link_libraries(bork_tests PRIVATE
        portaudio_static SPSCQueue::SPSCQueue AudioFile fmt::fmt Threads::Threads ftxui::ftxui)
    add_test(NAME bork_tests COMMAND bork_tests)
    set_tests_properties(bork_tests PROPERTIES TIMEOUT 10)
endif()

