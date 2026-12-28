cmake_minimum_required(VERSION 3.27)
project(OggaLib VERSION 1.0.0 LANGUAGES C CXX)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

option(OGGA_BUILD_TESTS "Build tests" ${PROJECT_IS_TOP_LEVEL})
option(OGGA_DEV "Enable development-only tests" OFF)

find_package(Threads REQUIRED)

# Library sources
file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS
		src/*.hpp
		src/*.h
		src/*.cpp
		src/*.c
		src/*.tpp
)

# Library target
add_library(ogga STATIC ${SOURCES})

set_target_properties(ogga PROPERTIES
		OUTPUT_NAME "OggaLib"
		EXPORT_NAME "OggaLib"
)

target_compile_features(ogga PUBLIC cxx_std_23)

target_include_directories(ogga PUBLIC
		$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
		$<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

target_link_libraries(ogga PUBLIC Threads::Threads)

# Development tests
if(OGGA_BUILD_TESTS)

	file(GLOB_RECURSE TEST_SOURCES CONFIGURE_DEPENDS
			test/*.cpp
			test/*.c
			test/*.tpp
			test.cpp
	)

	add_executable(ogga_tests ${TEST_SOURCES})

	target_link_libraries(ogga_tests PRIVATE ogga)

	set_target_properties(ogga_tests PROPERTIES
			RUNTIME_OUTPUT_DIRECTORY "${PROJECT_SOURCE_DIR}/bin"
	)

	if(OGGA_DEV)
		target_compile_definitions(ogga_tests PRIVATE OGGA_DEV=1)
	else()
		set_target_properties(ogga_tests PROPERTIES
				EXCLUDE_FROM_ALL TRUE
		)
	endif()

endif()

# Install library
install(TARGETS ogga
		EXPORT OggaLibTargets
		ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

# Install headers
install(
		DIRECTORY include/
		DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

# Export imported target
install(
		EXPORT OggaLibTargets
		FILE OggaLibTargets.cmake
		DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/OggaLib
)

# Generate package configuration
configure_package_config_file(
		"${CMAKE_CURRENT_SOURCE_DIR}/cmake/OggaLibConfig.cmake.in"
		"${CMAKE_CURRENT_BINARY_DIR}/OggaLibConfig.cmake"
		INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/OggaLib
)

install(
		FILES "${CMAKE_CURRENT_BINARY_DIR}/OggaLibConfig.cmake"
		DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/OggaLib
)