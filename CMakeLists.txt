cmake_minimum_required(VERSION 3.26)
project(StrawberryTectonics)
include(FetchContent)


if (PROJECT_IS_TOP_LEVEL)
  FetchContent_Declare(StrawberryConfig
    GIT_REPOSITORY "https://github.com/StrawberryDan/Config.git"
    GIT_TAG "main")
  FetchContent_MakeAvailable(StrawberryConfig)
  include(StrawberryConfig)
endif()


if (NOT TARGET StrawberryTectonics)
  find_strawberry_library(NAMES Core)

  new_strawberry_library(NAME StrawberryTectonics SOURCE
    src/Strawberry/Tectonics/World.hpp
    src/Strawberry/Tectonics/World.cpp
  )
  target_include_directories(StrawberryTectonics PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/src)


  new_strawberry_tests(NAME "StrawberryTectonics" TESTS
    test/MapGen.cpp
  )
endif()
