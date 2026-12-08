zuzu_add_program(bcm2835drv
  LIBS zuzu::dev zuzu::util
  SOURCES main.c)
target_include_directories(bcm2835drv PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/../../include)
