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

# Choose Gazebo Sim version (gz-simN)
# Allow override via -DGZ_VERSION or env vars so different ROS/GZ combos can be forced without editing this file again.
if(NOT DEFINED GZ_VERSION)
  if(DEFINED ENV{GZ_VERSION})
    set(GZ_VERSION "$ENV{GZ_VERSION}")
  elseif(DEFINED ENV{GZ_SIM_VERSION})
    set(GZ_VERSION "$ENV{GZ_SIM_VERSION}")
  elseif("$ENV{ROS_DISTRO}" STREQUAL "jazzy")
    set(GZ_VERSION "8")
  elseif("$ENV{ROS_DISTRO}" STREQUAL "humble")
    # This workspace uses Gazebo Harmonic (gz-sim8) with ROS 2 Humble
    set(GZ_VERSION "8")
  else()
    message(FATAL_ERROR "Unsupported ROS/GZ combo. Set -DGZ_VERSION=<N> (e.g. 8 for Harmonic) or export GZ_VERSION/GZ_SIM_VERSION. See https://gazebosim.org/docs/latest/ros_installation/ for valid pairs.")
  endif()
endif()

set(DEPENDENCIES
  ament_cmake
  rclcpp
  ros_gz_sim
  std_msgs
  geometry_msgs
  tf2
  tf2_msgs
  tf2_ros
  Eigen3
)

foreach(DEP IN LISTS DEPENDENCIES)
  find_package(${DEP} REQUIRED)
endforeach()

# Handle different Gazebo naming conventions
if(GZ_VERSION STREQUAL "harmonic")
  # Gazebo Harmonic can be found as either gz-simharmonic or gz-sim8
  find_package(gz-simharmonic QUIET)
  if(NOT gz-simharmonic_FOUND)
    find_package(gz-sim8 QUIET)
    if(NOT gz-sim8_FOUND)
      message(WARNING "Neither gz-simharmonic nor gz-sim8 found. Motor model plugin will not be built.")
      set(BUILD_MOTOR_MODEL FALSE)
    else()
      message(STATUS "Found gz-sim8")
      set(BUILD_MOTOR_MODEL TRUE)
    endif()
  else()
    message(STATUS "Found gz-simharmonic")
    set(BUILD_MOTOR_MODEL TRUE)
  endif()
elseif(GZ_VERSION EQUAL 8)
  # Try versioned name first (gz-sim8), then fall back to harmonic
  find_package(gz-sim8 QUIET)
  if(NOT gz-sim8_FOUND)
    find_package(gz-simharmonic QUIET)
    if(NOT gz-simharmonic_FOUND)
      message(WARNING "Neither gz-sim8 nor gz-simharmonic found. Motor model plugin will not be built.")
      set(BUILD_MOTOR_MODEL FALSE)
    else()
      message(STATUS "Found gz-simharmonic")
      set(BUILD_MOTOR_MODEL TRUE)
    endif()
  else()
    message(STATUS "Found gz-sim8")
    set(BUILD_MOTOR_MODEL TRUE)
  endif()
else()
  find_package(gz-sim${GZ_VERSION} QUIET)
  if(NOT gz-sim${GZ_VERSION}_FOUND)
    message(WARNING "gz-sim${GZ_VERSION} not found. Motor model plugin will not be built.")
    set(BUILD_MOTOR_MODEL FALSE)
  else()
    set(BUILD_MOTOR_MODEL TRUE)
  endif()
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
    $<IF:$<TARGET_EXISTS:gz-simharmonic>,gz-simharmonic,$<IF:$<TARGET_EXISTS:gz-sim8>,gz-sim8,>>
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

ament_export_libraries(
  MrsGazeboCommonResources_MulticopterMotorModel
)

ament_target_dependencies(MrsGazeboCommonResources_MulticopterMotorModel
  rclcpp
)

install(
  TARGETS MrsGazeboCommonResources_MulticopterMotorModel
  LIBRARY DESTINATION lib/${PROJECT_NAME}
)

ament_export_dependencies(
  ${DEPENDENCIES}
)

ament_environment_hooks("${CMAKE_CURRENT_SOURCE_DIR}/hooks/extend_gz_sim_resource_path.dsv.in")
ament_environment_hooks("${CMAKE_CURRENT_SOURCE_DIR}/hooks/extend_gz_sim_system_plugin_path.dsv.in")

ament_package()
