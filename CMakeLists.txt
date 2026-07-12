cmake_minimum_required(VERSION 3.20)

project(RaylibPlatformer)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_executable(
    RaylibPlatformer
    main.cpp
)

target_link_libraries(
    RaylibPlatformer
    raylib
)
