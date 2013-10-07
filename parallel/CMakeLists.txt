cmake_minimum_required (VERSION 2.6)
project(LSH_paralelo)


######################################
#include_directories(${LSH_SOURCE_DIR}/sequential)
include_directories(${PROJECT_SOURCE_DIR}/../sequential)
# Make sure the compiler can find the library in LSH directory
link_directories(${PROJECT_SOURCE_DIR}/../sequential)

######################################


SET(CMAKE_C_COMPILER mpicc)
SET(CMAKE_CXX_COMPILER mpicxx)

set(CMAKE_CXX_FLAGS_RELEASE " -O3 -DLSH_IRF_STATS -DLSH_BIF_STATS -DLSH_DPF_STATS ")
set(CMAKE_CXX_FLAGS_DEBUG "${CMAKE_CXX_FLAGS_DEBUG} -DDEBUG_P_IRF -DDEBUG_P_QRF -DDEBUG_P_BIF -DDEBUG_P_AGF -DDEBUG_P_DPF -DDEBUG_P_LS -DDEBUG_P_LSFC -DLSH_IRF_STATS -DLSH_BIF_STATS -DLSH_DPF_STATS")


# Define source files used by the LSH library
set(lshlibsrc 
QueryReceiver.cpp  
BucketsIndex.cpp 
InputReader.cpp
DataPoints.cpp 
Aggregator.cpp
LSDataPointMsg.cpp
LSBucketMsg.cpp 
LSBucketPointsMsg.cpp
LSQueryBucketMsg.cpp
LSAnnMsg.cpp
LabelStream.cpp
LabelStreamFC.cpp
) 

# Set name of the library
set(lshparlibname lshpar)

set(lshlibname lsh)


# Add rule to generate the lsh shared library
add_library("${lshparlibname}" SHARED ${lshlibsrc})
target_link_libraries("${lshparlibname}" ${lshlibname})


set(programs main)
foreach(program ${programs})
        # Add an executable to be built from the files listed
        add_executable(${program} ${program}.cpp)

#        target_link_libraries(${program} ${lshlibname})
        # Link the executable to the Features Computation library
       	target_link_libraries(${program} ${lshparlibname})

endforeach(program)

#if(BUILD_EXAMPLE_APPLICATIONS)
#        add_subdirectory("examples/")
#endif(BUILD_EXAMPLE_APPLICATIONS)
