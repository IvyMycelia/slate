cmake_minimum_required(VERSION 3.16)
project(Slate C)
set(CMAKE_C_STANDARD 11)

# Automatically Collect All Source & Header Files
file(GLOB_RECURSE SOURCES "src/*.c")
file(GLOB_RECURSE HEADERS "include/*.h")

# Create The Executables
add_executable(${PROJECT_NAME} ${SOURCES} ${HEADERS})

# Include Directories
target_include_directories(${PROJECT_NAME} PRIVATE src include)

# Link OpenGL & GLFW
find_package(OpenGL REQUIRED)
find_package(glfw3 3.3 REQUIRED)

target_link_libraries(${PROJECT_NAME} PRIVATE OpenGL::GL glfw)


# Subdirectory for external libraries
#if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/external/CMakeLists.txt")
#    add_subdirectory(external)
#endif()

# Specify where binaries go
set_target_properties(${PROJECT_NAME} PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/bin
)
