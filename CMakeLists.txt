cmake_minimum_required(VERSION 3.8)

file(GLOB_RECURSE SRC CMAKE_CONFIGURE_DEPENDS include/** src/**)

add_library(glad STATIC ${SRC})
set_property(TARGET glad PROPERTY C_STANDARD 17)
target_include_directories(glad PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)
