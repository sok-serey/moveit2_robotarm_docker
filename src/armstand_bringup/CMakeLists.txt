cmake_minimum_required(VERSION 3.8)
project(armstand_bringup)

find_package(ament_cmake REQUIRED)

install(DIRECTORY launch rviz urdf config worlds
  DESTINATION share/${PROJECT_NAME})

install(PROGRAMS scripts/pick_place.py
  DESTINATION lib/${PROJECT_NAME})

ament_package()
