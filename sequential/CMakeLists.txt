cmake_minimum_required (VERSION 2.6)
project(LSH_sequential)

set(CMAKE_CXX_FLAGS_DEBUG "${CMAKE_CXX_FLAGS_DEBUG} -DDEBUG_S_LSH")

# Define source files used by the LSH library
set(lshlibsrc FileIn.cpp 
FileOut.cpp 
FileIO.cpp 
DistPntsZOrder.cpp
LSH.cpp 
DataBucket.cpp
DBPnt.cpp 
HashTable.cpp 
PointsTable.cpp 
Operator.cpp 
ANNPoint.cpp 
PStableHash.cpp 
Util.cpp 
Logger.cpp 
DefaultCalcHashKey.cpp
Multiprobe.cpp)

# Set name of the library
set(lshlibname lsh)

# Add rule to generate the lsh shared library
add_library("${lshlibname}" SHARED ${lshlibsrc})

if(BUILD_EXAMPLE_APPLICATIONS)
        add_subdirectory("examples/")
endif(BUILD_EXAMPLE_APPLICATIONS)
