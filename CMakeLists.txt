cmake_minimum_required(VERSION 3.20)
project(notstd LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_library(notstd INTERFACE)
target_include_directories(notstd INTERFACE include)

option(NOTSTD_BUILD_TESTS "Build unit tests" ON)

if(NOTSTD_BUILD_TESTS)
    include(FetchContent)
    FetchContent_Declare(
        googletest
        GIT_REPOSITORY https://github.com/google/googletest.git
        GIT_TAG v1.15.2
    )

    set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(googletest)

    enable_testing()
    include(GoogleTest)

    add_executable(notstd_tests
        tests/test_dynamic_array.cpp
        # tests/test_linked_list.cpp
        # tests/test_hash_map.cpp
        # tests/test_bst.cpp
    )

    target_link_libraries(notstd_tests PRIVATE
        notstd
        GTest::gtest_main
    )

    target_compile_options(notstd_tests PRIVATE
        -Wall -Wextra -Wpedantic -Wshadow
    )

    if(CMAKE_BUILD_TYPE STREQUAL "Debug")
        target_compile_options(notstd_tests PRIVATE -fsanitize=address,undefined -fno-omit-frame-pointer)
        target_link_options(notstd_tests PRIVATE -fsanitize=address,undefined)
    endif()

    gtest_discover_tests(notstd_tests)
endif()