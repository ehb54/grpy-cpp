cmake_minimum_required( VERSION 3.16 )
project( grpy-cpp VERSION 1.0.0 LANGUAGES CXX )

# GRPY is a translation of GRPY.f (Copyright (C) 2017 Pawel Jan Zuk) and is GPLv3.
# See LICENSE and the provenance notes at the top of each header.

set( CMAKE_CXX_STANDARD 17 )
set( CMAKE_CXX_STANDARD_REQUIRED ON )

# Built on its own, or by another project's add_subdirectory()? SOMO's CMake build does the
# latter, to compile the program for the machine it is built on. The program stays a
# separate executable either way. As a subdirectory it leaves the other project's build
# type, tests and install alone.
if( CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR )
   set( GRPY_TOP_LEVEL ON )
else()
   set( GRPY_TOP_LEVEL OFF )
endif()

if( GRPY_TOP_LEVEL AND NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES )
   set( CMAKE_BUILD_TYPE Release CACHE STRING "" FORCE )
endif()

# Eigen is header-only and is the only dependency. Point EIGEN_INCLUDE_DIR at a copy
# (UltraScan vendors one at us_somo/develop/include) or install Eigen3 system-wide.
set( EIGEN_INCLUDE_DIR "" CACHE PATH "Directory containing the Eigen/ header directory" )

if( EIGEN_INCLUDE_DIR AND EXISTS "${EIGEN_INCLUDE_DIR}/Eigen/Dense" )
   set( GRPY_EIGEN_INCLUDE "${EIGEN_INCLUDE_DIR}" )
else()
   find_package( Eigen3 3.3 QUIET NO_MODULE )
   if( TARGET Eigen3::Eigen )
      get_target_property( GRPY_EIGEN_INCLUDE Eigen3::Eigen INTERFACE_INCLUDE_DIRECTORIES )
   else()
      message( FATAL_ERROR
               "Eigen was not found. Install Eigen3, or configure with\n"
               "  -DEIGEN_INCLUDE_DIR=/path/to/eigen  (the directory holding Eigen/Dense)" )
   endif()
endif()
message( STATUS "GRPY: using Eigen headers from ${GRPY_EIGEN_INCLUDE}" )

find_package( Threads REQUIRED )

# Optimization for this machine's processor. The program may then not run on another
# machine, so it is off by default and must stay off for anything distributed.
option( GRPY_NATIVE "Optimize for the processor of the machine doing the build" OFF )
set( GRPY_NATIVE_FLAG "" )
if( GRPY_NATIVE )
   list( LENGTH CMAKE_OSX_ARCHITECTURES GRPY_ARCHITECTURES )
   if( WIN32 )
      message( WARNING "GRPY: GRPY_NATIVE is ignored on Windows, where GCC does not keep the"
                       " stack alignment that AVX code needs." )
   elseif( CMAKE_CROSSCOMPILING OR GRPY_ARCHITECTURES GREATER 1 )
      message( WARNING "GRPY: GRPY_NATIVE is ignored when building for another or several architectures." )
   else()
      include( CheckCXXCompilerFlag )
      check_cxx_compiler_flag( -march=native GRPY_HAS_MARCH_NATIVE )
      check_cxx_compiler_flag( -mcpu=native GRPY_HAS_MCPU_NATIVE )
      if( GRPY_HAS_MARCH_NATIVE )
         set( GRPY_NATIVE_FLAG -march=native )
      elseif( GRPY_HAS_MCPU_NATIVE )
         set( GRPY_NATIVE_FLAG -mcpu=native )
      else()
         message( WARNING "GRPY: this compiler has no option for the local processor; GRPY_NATIVE is ignored." )
      endif()
   endif()
endif()

add_executable( grpy src/grpy_main.cpp )
target_include_directories( grpy PRIVATE include/grpy "${GRPY_EIGEN_INCLUDE}" )
target_link_libraries( grpy PRIVATE Threads::Threads )

# The numeric core is memory-bound and the factorization dominates; -O2 is the level every
# published validation of this port was measured at.
target_compile_options( grpy PRIVATE $<$<NOT:$<CXX_COMPILER_ID:MSVC>>:-O2> ${GRPY_NATIVE_FLAG} )
if( NOT GRPY_TOP_LEVEL )
   # whatever the other project's build type: Eigen's checks are costly here
   target_compile_definitions( grpy PRIVATE NDEBUG )
endif()
if( GRPY_NATIVE_FLAG )
   message( STATUS "GRPY: optimized for this machine's processor (${GRPY_NATIVE_FLAG})" )
else()
   message( STATUS "GRPY: portable build" )
endif()

# The headers are the library: a caller wanting GRPY in-process includes them directly.
add_library( grpy_headers INTERFACE )
target_include_directories( grpy_headers INTERFACE
                            $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include/grpy> )

if( GRPY_TOP_LEVEL )
   install( TARGETS grpy RUNTIME DESTINATION bin )
   install( DIRECTORY include/grpy DESTINATION include )

   enable_testing()
   add_test( NAME goldens
             COMMAND ${CMAKE_CURRENT_SOURCE_DIR}/tests/run.sh $<TARGET_FILE:grpy> )
endif()
