cmake_minimum_required(VERSION 3.5)
project(usb_cam)

# Default to C++17
if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 17)
endif()

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic -Werror)
endif()

find_package(ament_cmake_auto REQUIRED)
ament_auto_find_build_dependencies()

find_package(OpenCV REQUIRED)

find_package(PkgConfig REQUIRED)

# On macOS there is no V4L2 at all -- no linux/videodev2.h, no /dev/video*, no VIDIOC ioctls -- so
# the UAPI subset this package uses and the syscalls it makes against it come from v4l2_compat,
# which implements them over libuvc. USB Video Class is the protocol Linux's own uvcvideo driver
# speaks to these cameras, so the mapping is direct rather than emulated at a higher level.
if(APPLE)
  find_package(v4l2_compat REQUIRED)
endif()
pkg_check_modules(avcodec REQUIRED libavcodec)
pkg_check_modules(avutil REQUIRED libavutil)
pkg_check_modules(swscale REQUIRED libswscale)

if(EXISTS ${avcodec})
  message(STATUS "Found libavcodec: ${avcodec}")
endif()

if(EXISTS ${avutil})
  message(STATUS "Found libavutil: ${avutil}")
endif()

if(EXISTS ${swscale})
  message(STATUS "Found libswscale: ${swscale}")
endif()

## Build the USB camera library
## Do not use ament_auto here so as to not link to rclcpp
add_library(${PROJECT_NAME} SHARED
  src/usb_cam.cpp
)

target_include_directories(${PROJECT_NAME} PUBLIC
  "include"
  ${OpenCV_INCLUDE_DIRS}
)

# The ffmpeg include and library directories from pkg_check_modules above. On Linux these resolve to
# /usr/include and /usr/lib, which the compiler searches anyway, so leaving them out is invisible
# there; on macOS ffmpeg sits in a package-manager prefix and the build stops at
# "'libavutil/pixfmt.h' file not found". <PREFIX>_LIBRARIES is also a list of bare names, so the
# directories are needed for the link as well as the compile.
target_include_directories(${PROJECT_NAME} PUBLIC
  ${avcodec_INCLUDE_DIRS}
  ${avutil_INCLUDE_DIRS}
  ${swscale_INCLUDE_DIRS}
)
target_link_directories(${PROJECT_NAME} PUBLIC
  ${avcodec_LIBRARY_DIRS}
  ${avutil_LIBRARY_DIRS}
  ${swscale_LIBRARY_DIRS}
)

target_link_libraries(${PROJECT_NAME}
  ${avcodec_LIBRARIES}
  ${avutil_LIBRARIES}
  ${swscale_LIBRARIES}
  ${OpenCV_LIBRARIES})

# v4l2_compat is linked onto the target directly rather than being declared in package.xml, because
# a package.xml dependency is unconditional and this one exists only on platforms without V4L2 --
# naming it there would break the Linux build, where the real uvcvideo driver and the kernel's own
# linux/videodev2.h are what this package should use. PUBLIC because include/usb_cam/utils.hpp pulls
# the shim header in, so anything compiling against this library needs the include path too.
if(APPLE)
  target_link_libraries(${PROJECT_NAME} v4l2_compat::v4l2_compat)
endif()

ament_export_libraries(${PROJECT_NAME})

## Declare a ROS 2 composible node as a library
ament_auto_add_library(${PROJECT_NAME}_node SHARED
  src/usb_cam_node.cpp
)

target_link_libraries(${PROJECT_NAME}_node
  ${PROJECT_NAME})

## Use node to generate an executable
rclcpp_components_register_node(${PROJECT_NAME}_node
  PLUGIN "usb_cam::UsbCamNode"
  EXECUTABLE ${PROJECT_NAME}_node_exe
)

# To fix `DSO missing from command line` error with clang
target_link_libraries(${PROJECT_NAME}_node_exe stdc++)

if(SANITIZE)
  target_compile_options(${PROJECT_NAME} PUBLIC -fsanitize=address -fsanitize=leak)
  target_link_libraries(${PROJECT_NAME} -fsanitize=address -fsanitize=leak)
  target_compile_options(${PROJECT_NAME}_node PUBLIC -fsanitize=address -fsanitize=leak)
  target_link_libraries(${PROJECT_NAME}_node -fsanitize=address -fsanitize=leak)
  target_link_libraries(${PROJECT_NAME}_node_exe -fsanitize=address -fsanitize=leak)
endif()

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  ament_lint_auto_find_test_dependencies()
  find_package(ament_cmake_gtest)
  # Unit tests
  ament_add_gtest(test_usb_cam_utils
    test/test_usb_cam_utils.cpp)
  target_link_libraries(test_usb_cam_utils
    ${PROJECT_NAME} m stdc++)
  ament_add_gtest(test_pixel_formats
    test/test_pixel_formats.cpp)
  target_link_libraries(test_pixel_formats
    ${PROJECT_NAME} m stdc++)
  if(INTEGRATION_TESTS)
    ament_add_gtest(test_usb_cam_lib
      test/test_usb_cam_lib.cpp)
    target_link_libraries(test_usb_cam_lib
      ${PROJECT_NAME})
  endif()
endif()

install(
  PROGRAMS scripts/show_image.py
  DESTINATION lib/${PROJECT_NAME})

install(TARGETS
  ${PROJECT_NAME}
  ${PROJECT_NAME}_node
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION lib
)

ament_auto_package(
  INSTALL_TO_SHARE
    launch
    config
)
