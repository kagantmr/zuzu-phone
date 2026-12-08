zuzu_add_program(bcm2711gpiodrv
  LIBS zuzu::dev zuzu::util
  SOURCES main.c)
target_include_directories(bcm2711gpiodrv PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/../../include)
