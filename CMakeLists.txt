# Following documentation from https://cmake.org/cmake/help/latest/guide/tutorial/
cmake_minimum_required(VERSION 4.2.3)

project(BreezysPhotoViewer)

add_executable(BreezysPhotoViewer)
target_sources(BreezysPhotoViewer
    PRIVATE
        src/main.cpp
)       