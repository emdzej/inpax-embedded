cmake_minimum_required(VERSION 3.20)
project(inpax-embedded C)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

option(IPX_BUILD_TESTS "Build the host tools and tests" ON)

add_library(inpax src/ipo.c src/vm.c src/sched.c src/builtin.c src/systab.c)
target_include_directories(inpax PUBLIC include)
target_link_libraries(inpax PUBLIC $<$<NOT:$<C_COMPILER_ID:MSVC>>:m>)
if(CMAKE_C_COMPILER_ID MATCHES "Clang|GNU")
  target_compile_options(inpax PRIVATE -Wall -Wextra)
endif()

if(IPX_BUILD_TESTS)
  add_executable(ipodump test/ipodump.c)
  target_link_libraries(ipodump inpax)
  add_executable(ipxrun test/ipxrun.c)
  target_link_libraries(ipxrun inpax)
endif()
