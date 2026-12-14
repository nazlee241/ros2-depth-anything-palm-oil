# Copyright 2025 Institute for Automotive Engineering (ika), RWTH Aachen University
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

cmake_minimum_required(VERSION 3.16)
project(depth_anything_v3)

# Default to C++17
if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 17)
endif()

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# Find dependencies
find_package(ament_cmake REQUIRED)
find_package(ament_index_cpp REQUIRED)
find_package(rclcpp REQUIRED)
find_package(rclcpp_components REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(cv_bridge REQUIRED)
find_package(message_filters REQUIRED)
find_package(image_transport REQUIRED)
find_package(OpenCV 4 REQUIRED)

# Find CUDA
find_package(CUDA REQUIRED)
enable_language(CUDA)

# Find TensorRT
# Set TENSORRT_ROOT (as -DTENSORRT_ROOT=... or an environment variable) to use a TensorRT
# install outside the CUDA toolkit, such as an extracted TensorRT tarball. When it is set,
# only that folder is searched, so an older TensorRT inside the CUDA toolkit is not picked up.
# The value is cached, so later builds keep using it.
set(TENSORRT_ROOT "$ENV{TENSORRT_ROOT}" CACHE PATH "Root of the TensorRT install to use")
if(TENSORRT_ROOT)
  set(_TENSORRT_SEARCH HINTS ${TENSORRT_ROOT} NO_DEFAULT_PATH)
else()
  set(_TENSORRT_SEARCH HINTS ${TENSORRT_BUILD} ${CUDA_TOOLKIT_ROOT_DIR})
endif()
# Search again when TENSORRT_ROOT changes, instead of keeping the cached paths of the old one.
if(NOT "${TENSORRT_ROOT}" STREQUAL "${_TENSORRT_ROOT_USED}")
  unset(TENSORRT_INCLUDE_DIR CACHE)
  unset(TENSORRT_LIBRARY_INFER CACHE)
  unset(TENSORRT_LIBRARY_INFER_PLUGIN CACHE)
  unset(TENSORRT_LIBRARY_ONNXPARSER CACHE)
  set(_TENSORRT_ROOT_USED "${TENSORRT_ROOT}" CACHE INTERNAL "")
endif()
find_path(TENSORRT_INCLUDE_DIR NvInfer.h
  ${_TENSORRT_SEARCH}
  PATH_SUFFIXES include)
find_library(TENSORRT_LIBRARY_INFER nvinfer
  ${_TENSORRT_SEARCH}
  PATH_SUFFIXES lib lib64 lib/x64)
find_library(TENSORRT_LIBRARY_INFER_PLUGIN nvinfer_plugin
  ${_TENSORRT_SEARCH}
  PATH_SUFFIXES lib lib64 lib/x64)
find_library(TENSORRT_LIBRARY_ONNXPARSER nvonnxparser
  ${_TENSORRT_SEARCH}
  PATH_SUFFIXES lib lib64 lib/x64)
if(NOT TENSORRT_INCLUDE_DIR OR NOT TENSORRT_LIBRARY_INFER OR NOT TENSORRT_LIBRARY_ONNXPARSER)
  message(FATAL_ERROR "TensorRT not found (TENSORRT_ROOT='${TENSORRT_ROOT}')")
endif()
foreach(_part MAJOR MINOR PATCH)
  file(STRINGS "${TENSORRT_INCLUDE_DIR}/NvInferVersion.h" _line
    REGEX "^#define NV_TENSORRT_${_part} [0-9]+")
  string(REGEX MATCH "[0-9]+" TENSORRT_VERSION_${_part} "${_line}")
endforeach()
message(STATUS "TensorRT ${TENSORRT_VERSION_MAJOR}.${TENSORRT_VERSION_MINOR}.${TENSORRT_VERSION_PATCH}: ${TENSORRT_INCLUDE_DIR}")

# A TensorRT outside the system library path must be on LD_LIBRARY_PATH at runtime: libnvinfer
# loads parts of itself (libnvinfer_builder_resource) with dlopen. Sourcing the workspace's
# setup file runs this hook, so no change to ~/.bashrc is needed.
if(TENSORRT_ROOT)
  get_filename_component(_TENSORRT_LIB_DIR "${TENSORRT_LIBRARY_INFER}" DIRECTORY)
  file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/env_hook/tensorrt_library_path.sh"
    "ament_prepend_unique_value LD_LIBRARY_PATH \"${_TENSORRT_LIB_DIR}\"\n")
  file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/env_hook/tensorrt_library_path.dsv"
    "prepend-non-duplicate;LD_LIBRARY_PATH;${_TENSORRT_LIB_DIR}\n")
  ament_environment_hooks(
    "${CMAKE_CURRENT_BINARY_DIR}/env_hook/tensorrt_library_path.sh"
    "${CMAKE_CURRENT_BINARY_DIR}/env_hook/tensorrt_library_path.dsv")
endif()

set(TENSORRT_LIBRARY ${TENSORRT_LIBRARY_INFER} ${TENSORRT_LIBRARY_INFER_PLUGIN} ${TENSORRT_LIBRARY_ONNXPARSER})

# Common utilities are included in the include/ and src/ directories

# Include directories
include_directories(
  include
  ${TENSORRT_INCLUDE_DIR}
  ${CUDA_INCLUDE_DIRS}
  ${OpenCV_INCLUDE_DIRS}
)

# Create TensorRT depth inference library
add_library(tensorrt_depth_anything SHARED
  src/tensorrt_depth_anything/preprocess_gpu.cu
  src/tensorrt_depth_anything/postprocess_gpu.cu
  src/tensorrt_depth_anything/tensorrt_depth_anything.cpp
  src/tensorrt_common/tensorrt_common.cpp
  src/tensorrt_common/simple_profiler.cpp
)

target_link_libraries(tensorrt_depth_anything
  ${TENSORRT_LIBRARY}
  ${CUDA_LIBRARIES}
  ${OpenCV_LIBRARIES}
  ${CUDA_CUBLAS_LIBRARIES}
  ${CUDA_curand_LIBRARY}
  ${CUDA_cusparse_LIBRARY}
)

ament_target_dependencies(tensorrt_depth_anything
  rclcpp
  sensor_msgs
  cv_bridge
  ament_index_cpp
)

# Create Depth Anything v3 node library
add_library(depth_anything_v3_node SHARED
  src/depth_anything_v3_node/depth_anything_v3_node.cpp
)

target_link_libraries(depth_anything_v3_node
  tensorrt_depth_anything
  ${OpenCV_LIBRARIES}
)

ament_target_dependencies(depth_anything_v3_node
  rclcpp
  rclcpp_components
  sensor_msgs
  cv_bridge
  image_transport
  message_filters
)

# Register component
rclcpp_components_register_nodes(depth_anything_v3_node "depth_anything_v3::DepthAnythingV3Node")

# Create executable
add_executable(depth_anything_v3_main
  src/main.cpp
)

target_link_libraries(depth_anything_v3_main
  depth_anything_v3_node
)

ament_target_dependencies(depth_anything_v3_main
  rclcpp
)

# Create generate_engines executable
add_executable(generate_engines
  src/generate_engines.cpp
  src/tensorrt_common/tensorrt_common.cpp
  src/tensorrt_common/simple_profiler.cpp
)

target_include_directories(generate_engines PRIVATE
  include
  ${OpenCV_INCLUDE_DIRS}
  ${CUDA_INCLUDE_DIRS}
  ${TENSORRT_INCLUDE_DIR}
)

target_compile_definitions(generate_engines PRIVATE DEPTH_ANYTHING_STANDALONE)

target_link_libraries(generate_engines
  ${TENSORRT_LIBRARY}
  ${CUDA_LIBRARIES}
  ${OpenCV_LIBRARIES}
  ${CUDA_CUBLAS_LIBRARIES}
  ${CUDA_curand_LIBRARY}
  ${CUDA_cusparse_LIBRARY}
)

# Install targets
install(TARGETS
  tensorrt_depth_anything
  depth_anything_v3_node
  depth_anything_v3_main
  generate_engines
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION lib/${PROJECT_NAME}
)

install(DIRECTORY include/
  DESTINATION include/
)

install(DIRECTORY config launch models
  DESTINATION share/${PROJECT_NAME}/
)

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  ament_lint_auto_find_test_dependencies()
endif()

ament_export_libraries(tensorrt_depth_anything depth_anything_v3_node)
ament_export_include_directories(include)
ament_package()
