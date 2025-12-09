cmake_minimum_required(VERSION 3.26)

# Define project variables
set(PROJECT_NAME project)
set(AS_PROJECT Project.apj)

# Define AS6 installation path
set(AS6_PATH "C:/Program Files (x86)/BrAutomation/AS6")

project(${PROJECT_NAME} C)

set(CMAKE_C_STANDARD 23)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Include AS6 headers
include_directories("${AS6_PATH}/AS/gnuinst/V11.3.0/6.0/arm-eabi/include")

# Include Temp/Includes directories
file(GLOB_RECURSE V_GLOB LIST_DIRECTORIES true Temp/Includes*)
foreach (item ${V_GLOB})
    if (IS_DIRECTORY ${item})
        include_directories(${item})
    endif ()
endforeach ()

# Include Logical directories
file(GLOB_RECURSE V_GLOB LIST_DIRECTORIES true Logical/*)
foreach (item ${V_GLOB})
    if (IS_DIRECTORY ${item})
        include_directories(${item})
    endif ()
endforeach ()

# Gather source files
file(GLOB_RECURSE HEADERS Logical/*.h)
file(GLOB_RECURSE SOURCES Logical/*.c)

add_compile_definitions(_DEFAULT_INCLUDES)

# Custom build target
add_custom_target(${PROJECT_NAME} ALL DEPENDS ${SOURCES})
add_custom_command(
        TARGET ${PROJECT_NAME}
        POST_BUILD
        COMMAND "${AS6_PATH}/bin-en/BR.AS.Build.exe" "${PROJECT_SOURCE_DIR}/${AS_PROJECT}"
)

add_executable(dummy ${HEADERS} ${SOURCES})
