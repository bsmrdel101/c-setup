cmake_minimum_required(VERSION 3.26)
project(c-setup C)

set(CMAKE_C_STANDARD 23)
set(CMAKE_TOOLCHAIN_FILE "${CMAKE_SOURCE_DIR}/vcpkg/scripts/buildsystems/vcpkg.cmake")
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})

file(GLOB SOURCES "src/*.c")

add_executable(c-setup ${SOURCES})

find_package(fmt CONFIG REQUIRED)
target_link_libraries(c-setup PRIVATE
  fmt::fmt
)
