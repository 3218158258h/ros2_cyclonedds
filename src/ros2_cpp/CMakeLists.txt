cmake_minimum_required(VERSION 3.8)
project(ros2_cpp)
if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()
# 查找依赖包
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)
# 编译发布者节点
add_executable(pub src/pub.cpp)
ament_target_dependencies(pub rclcpp std_msgs)
# 编译订阅者节点
add_executable(sub src/sub.cpp)
ament_target_dependencies(sub rclcpp std_msgs)
# 安装可执行文件
install(TARGETS
  pub
  sub
  DESTINATION lib/${PROJECT_NAME})
if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  ament_lint_auto_find_test_dependencies()
endif()
ament_package()
