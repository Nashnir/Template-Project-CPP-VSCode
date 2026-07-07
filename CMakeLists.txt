cmake_minimum_required(VERSION 3.24)

project(Template-Project-CPP-VSCode LANGUAGES CXX)

add_executable(Template-Project-CPP-VSCode
    src/main.cpp
)

target_compile_features(Template-Project-CPP-VSCode PRIVATE cxx_std_20)

target_compile_options(Template-Project-CPP-VSCode PRIVATE
    -Wall
    -Wextra
    -Wpedantic
)