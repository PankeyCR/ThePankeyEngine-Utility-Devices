cmake_minimum_required(VERSION 3.15)

project(PankeyEngine_Utility_Devices)

if(NOT TARGET ThePankeyEngine_Utility_Devices)

    add_library(ThePankeyEngine_Utility_Devices INTERFACE)

    target_include_directories(
        ThePankeyEngine_Utility_Devices
          INTERFACE
            ${CMAKE_CURRENT_SOURCE_DIR}
    )

endif()