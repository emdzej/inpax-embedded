cmake_minimum_required(VERSION 3.20)
project(inpax-embedded C)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

option(IPX_BUILD_TESTS "Build the host tools and tests" ON)

add_library(inpax src/ipo.c src/vm.c src/sched.c src/builtin.c src/systab.c src/jsnum.c src/inpa.c)
target_include_directories(inpax PUBLIC include)

# The probe_inpa handle (include/probe/inpa.h) shares probe/status.h and probe/results.h with the BEST/2 VM; those
# live in ediabasx-embedded (one source), a git submodule at deps/ediabasx-embedded (`git submodule update --init`).
# EDIABASX_DIR overrides it (PROBE points it at its own native/ediabas checkout).
set(EDIABASX_DIR "${CMAKE_CURRENT_SOURCE_DIR}/deps/ediabasx-embedded" CACHE PATH "ediabasx-embedded checkout")
if(EXISTS "${EDIABASX_DIR}/include/probe/status.h")
  target_sources(inpax PRIVATE src/probe_inpa.c)
  target_include_directories(inpax PUBLIC "${EDIABASX_DIR}/include")
else()
  message(STATUS "inpax: ${EDIABASX_DIR}/include/probe not found, building without the probe_inpa handle")
endif()
target_link_libraries(inpax PUBLIC $<$<NOT:$<C_COMPILER_ID:MSVC>>:m>)
if(CMAKE_C_COMPILER_ID MATCHES "Clang|GNU")
  target_compile_options(inpax PRIVATE -Wall -Wextra)
endif()

if(IPX_BUILD_TESTS)
  add_executable(ipodump test/ipodump.c)
  target_link_libraries(ipodump inpax)
  add_executable(jsnum_cli test/jsnum_cli.c)
  target_include_directories(jsnum_cli PRIVATE src)
  target_link_libraries(jsnum_cli inpax)
  add_executable(inpascreen test/inpascreen.c)
  target_link_libraries(inpascreen inpax)
  add_executable(ipxrun test/ipxrun.c)
  target_link_libraries(ipxrun inpax)
  enable_testing()
  add_executable(test_park test/test_park.c)
  target_link_libraries(test_park inpax)
  add_test(NAME ipo_park COMMAND test_park)
endif()
