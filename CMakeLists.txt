cmake_minimum_required(VERSION 3.15)
project(mathlib LANGUAGES CXX)
add_library(mathlib src/add.cpp src/subtract.cpp)
target_include_directories(mathlib PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>)
target_compile_features(mathlib PUBLIC cxx_std_17)
set_target_properties(mathlib PROPERTIES OUTPUT_NAME mathlib)
