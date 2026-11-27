cmake_minimum_required(VERSION 3.5)
project(mrs_gazebo_common_resources)

# set the correct standards
set(CMAKE_C_STANDARD 99)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# 1 == use rclcpp::Timer implementation
# 0 == use MRS's thread timer implementation
set(USE_ROS_TIMER 0)

if(${USE_ROS_TIMER})
  MESSAGE(WARNING "[mrs_gazebo_common_resources]: Compiling with ROS Timers. This can cause high CPU load in runtime.")
endif()

# set the compile options to show code warnings
if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra)
endif()

set(DEPENDENCIES
  rclcpp
  std_msgs
  geometry_msgs
  tf2
  tf2_msgs
  tf2_ros
  Eigen3
)

find_package(ament_cmake REQUIRED)

find_package(ros_gz_sim QUIET)
if(NOT ros_gz_sim_FOUND)
  message(STATUS "ros_gz/ros_gz_sim is not installed. Skipping package build.")
  ament_package()
  return()
endif()

foreach(DEP IN LISTS DEPENDENCIES)
  find_package(${DEP} REQUIRED)
endforeach()

# Build the motor model only when a supported Gazebo Sim package is installed.
find_package(gz-simharmonic QUIET)
find_package(gz-sim8 QUIET)

if(gz-simharmonic_FOUND)
  message(STATUS "Found gz-simharmonic")
  set(BUILD_MOTOR_MODEL TRUE)
  set(GZ_SIM_TARGET gz-simharmonic)
elseif(gz-sim8_FOUND)
  message(STATUS "Found gz-sim8")
  set(BUILD_MOTOR_MODEL TRUE)
  set(GZ_SIM_TARGET gz-sim8)
else()
  message(STATUS "Neither gz-simharmonic nor gz-sim8 found. Skipping motor model plugin build.")
  set(BUILD_MOTOR_MODEL FALSE)
endif()

find_package(gz-plugin2 QUIET COMPONENTS register)

include_directories(
  include
  ${rclcpp_INCLUDE_DIRECTORIES}
  ${ros_gz_INCLUDE_DIRECTORIES}
  ${ros_gz_sim_INCLUDE_DIRECTORIES}
)

## --------------------------------------------------------------
## |                            Build                           |
## --------------------------------------------------------------

if(BUILD_MOTOR_MODEL)
  add_library(MrsGazeboCommonResources_MulticopterMotorModel SHARED
    src/mrs_multicopter_motor_model.cpp
  )

  ament_target_dependencies(MrsGazeboCommonResources_MulticopterMotorModel
    rclcpp
  )

  target_link_libraries(MrsGazeboCommonResources_MulticopterMotorModel
    ${GZ_SIM_TARGET}
    gz-plugin2::register
  )
else()
  message(STATUS "Gazebo not found. Skipping motor model plugin build.")
endif()

## --------------------------------------------------------------
## |                           Install                          |
## --------------------------------------------------------------

install(TARGETS ${LIBRARIES}
  EXPORT export_${PROJECT_NAME}
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
)

install(DIRECTORY models
  DESTINATION share/${PROJECT_NAME}
)

install(DIRECTORY worlds
  DESTINATION share/${PROJECT_NAME}
)

install(DIRECTORY include
  DESTINATION include/${PROJECT_NAME}
)

ament_export_include_directories(
  include
)

if(BUILD_MOTOR_MODEL)
  ament_export_libraries(
    MrsGazeboCommonResources_MulticopterMotorModel
  )

  install(
    TARGETS MrsGazeboCommonResources_MulticopterMotorModel
    LIBRARY DESTINATION lib/${PROJECT_NAME}
  )
endif()

ament_export_dependencies(
  ${DEPENDENCIES}
  ros_gz_sim
)

ament_environment_hooks("${CMAKE_CURRENT_SOURCE_DIR}/hooks/extend_gz_sim_resource_path.dsv.in")
ament_environment_hooks("${CMAKE_CURRENT_SOURCE_DIR}/hooks/extend_gz_sim_system_plugin_path.dsv.in")

ament_package()
