cmake_minimum_required(VERSION 3.15)
project(sunpos_dni_sampler LANGUAGES CXX)

# Eigen
find_package(Eigen3 3.3 REQUIRED NO_MODULE)

# sunpos sources (exclude their main.cpp)
file(GLOB SUNPOS_SOURCES
    "${CMAKE_CURRENT_SOURCE_DIR}/external/sunpos/src/*.c"
    "${CMAKE_CURRENT_SOURCE_DIR}/external/sunpos/src/*.cc"
    "${CMAKE_CURRENT_SOURCE_DIR}/external/sunpos/src/*.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/external/sunpos/src/*.cxx"
)
list(FILTER SUNPOS_SOURCES EXCLUDE REGEX ".*/main\\.(c|cc|cpp|cxx)$")

if(SUNPOS_SOURCES STREQUAL "")
  message(FATAL_ERROR "No sunpos sources found. Did you init the submodule?")
endif()

add_library(updated_psa_sunpos STATIC ${SUNPOS_SOURCES})
target_include_directories(updated_psa_sunpos PUBLIC
  "${CMAKE_CURRENT_SOURCE_DIR}/external/sunpos/include"
)
target_compile_definitions(updated_psa_sunpos PRIVATE NOMINMAX)
target_compile_features(updated_psa_sunpos PUBLIC cxx_std_20)

# sampler executable
add_executable(sunpos-dni-sampler
  src/main.cpp
  src/DNISeries.cpp
  src/Interpolator.cpp
  src/SunPosition.cpp
)

target_include_directories(sunpos-dni-sampler PRIVATE
  "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

target_link_libraries(sunpos-dni-sampler PRIVATE
  Eigen3::Eigen
  updated_psa_sunpos
)

target_compile_definitions(sunpos-dni-sampler PRIVATE NOMINMAX)
target_compile_features(sunpos-dni-sampler PRIVATE cxx_std_20)

install(TARGETS sunpos-dni-sampler RUNTIME DESTINATION bin)