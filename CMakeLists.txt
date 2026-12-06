cmake_minimum_required(VERSION 3.20)
project(SP_Installer VERSION 4.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(sp_uninstall tools/uninstall/main.cpp)
set_target_properties(sp_uninstall PROPERTIES OUTPUT_NAME "uninstall")

if(WIN32)
    add_executable(sp_setup WIN32 installer/sp_setup.cpp)
endif()
