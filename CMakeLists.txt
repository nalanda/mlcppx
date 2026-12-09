cmake_minimum_required(VERSION 3.25)

project(mlcppx
    VERSION 0.1.0
    DESCRIPTION "An efficient C++ machine learning library"
    LANGUAGES CXX
)

# C++ standard configuration
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Generate compile_commands.json
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Header-only interface target (initially)
add_library(mlcppx INTERFACE)

target_include_directories(mlcppx
    INTERFACE
        $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
)

# Initial compiler verification
add_executable(mlcppx_smoke
    examples/smoke.cpp
)

target_link_libraries(mlcppx_smoke
    PRIVATE mlcppx
)

# Enable unit testing
include(CTest)

if(BUILD_TESTING)
    find_package(GTest CONFIG REQUIRED)

    add_subdirectory(tests)
endif()
