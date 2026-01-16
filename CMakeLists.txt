cmake_minimum_required(VERSION 3.20)

project(gallerie LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Warnings (qualité) selon compilateur
if(CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
  set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra")
endif()

add_executable(gallerie
  src/main.cpp
)

# Si tu utilises include/
target_include_directories(gallerie PRIVATE include)

# cmake -S . -B build -G Ninja
# cmake --build build 
# build\gallerie.exe