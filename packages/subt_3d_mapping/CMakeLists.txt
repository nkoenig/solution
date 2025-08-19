cmake_minimum_required(VERSION 3.0.2)
project(subt_3d_mapping)

## default to C++11
if (NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 11)
endif()

find_package(catkin REQUIRED COMPONENTS
  laser_assembler
  nodelet
  pcl_ros
  roscpp
  sensor_msgs
)

catkin_package()

include_directories(
  ${catkin_INCLUDE_DIRS}
)

add_executable(3d_mapping_snapshotter src/snapshotter.cpp)

target_link_libraries(3d_mapping_snapshotter
  ${catkin_LIBRARIES}
)

install(TARGETS
  3d_mapping_snapshotter
  RUNTIME DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
)
