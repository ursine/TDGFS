cmake_minimum_required(VERSION 4.2)
project(tdgfs LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS ON)

include(CheckIPOSupported)
check_ipo_supported(RESULT ipo_supported)

if(ipo_supported)
  set(CMAKE_INTERPROCEDURAL_OPTIMIZATION TRUE)
endif()

add_executable(tdgfsserver src/main.cc)

target_compile_options(tdgfsserver PRIVATE -Wall -Wextra -Wpedantic -Werror)
