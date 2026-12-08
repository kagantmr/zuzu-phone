# zuzu-phone - a Raspberry Pi 4 phone on zuzuOS.
#
#   cmake --preset phone
#   cmake --build --preset phone                    kernel, programs, initrd
#   cmake --build --preset phone --target bootfs    the boot partition
#
# zuzuOS (the zuzuos/ submodule, which carries the kernel) builds everything; this
# project adds its drivers in user/ and its own manifests in boards/.

cmake_minimum_required(VERSION 3.31)
project(zuzu-phone NONE)

set(ZUZUOS_EXTRA_DIRS
  ${CMAKE_SOURCE_DIR}/user/bcm2711gpiodrv
  ${CMAKE_SOURCE_DIR}/user/bcm2835drv
  CACHE STRING "Program directories added to the zuzuOS userland")
set(ZUZUOS_BOARDS_DIR ${CMAKE_SOURCE_DIR}/boards CACHE PATH "Board manifests")

include(zuzuos/cmake/superbuild.cmake)
