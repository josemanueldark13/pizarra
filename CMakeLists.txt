cmake_minimum_required(VERSION 3.15)
project(MagicSlate VERSION 1.0 LANGUAGES CXX)

# Forzar compilación en x64
set(CMAKE_GENERATOR_PLATFORM x64)

add_executable(MagicSlate main.cpp)

