cmake_minimum_required(VERSION 3.15)

project(dhutil
        VERSION 0.2.0
        LANGUAGES C CXX)

include(GNUInstallDirs)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(DHUTIL_VERSION_SO 0)

find_package(Gettext)
find_package(PkgConfig)

# GLib is required by all of the projects.
pkg_search_module(GLIB REQUIRED glib-2.0)

# This is required by most all of the projects.
option(DHUTIL_BUILD_STRING_UTIL "Build dhutil's string utility" ON)
if(${DHUTIL_BUILD_STRING_UTIL})
  message("Dhutil's string utility will be built.")
  set(STRING_HEADERS dh_string_util.h)
  set(STRING_SOURCES dh_string_util.c)
  add_library(dhutil_string SHARED "${STRING_SOURCES}" "${STRING_HEADERS}")
  target_include_directories(dhutil_string PUBLIC ${GLIB_INCLUDE_DIRS})
  target_link_libraries(dhutil_string PUBLIC ${GLIB_LIBRARIES})
  # configure_file("${CMAKE_CURRENT_SOURCE_DIR}/library_config/dhutil_string.pc.in"
  #         "${CMAKE_CURRENT_BINARY_DIR}/dhutil_string.pc" @ONLY)

  option(DHUTIL_BUILD_STRING_EXAMPLE
    "Build example of the dhutil's string utility" OFF)
  if(${DHUTIL_BUILD_STRING_EXAMPLE})
    add_executable(example example.c)
    target_link_libraries(example PUBLIC dhutil_string)
  endif()
  set_target_properties(dhutil_string
          PROPERTIES
          SOVERSION "${DHUTIL_VERSION_SO}"
          VERSION "${PROJECT_VERSION}")
endif()

option(DHUTIL_BUILD_TYPE_MAP "Build dhutil's type pointers map." OFF)
if(${DHUTIL_BUILD_TYPE_MAP} AND ${DHUTIL_BUILD_STRING_UTIL})
  message("Dhutil's type pointers map will be built.")
  set(TYPE_HEADERS dh_type.h)
  set(TYPE_SOURCES dh_type.c)
  add_library(dhutil_type SHARED ${TYPE_HEADERS} ${TYPE_SOURCES})
  target_include_directories(dhutil_type PUBLIC ${GLIB_INCLUDE_DIRS})
  target_link_libraries(dhutil_type PUBLIC ${GLIB_LIBRARIES} dhutil_string)
  set_target_properties(dhutil_type
          PROPERTIES
          SOVERSION "${DHUTIL_VERSION_SO}"
          VERSION "${PROJECT_VERSION}")
endif()

# dhutil_cli depends on string
option(DHUTIL_BUILD_CLI "Build dhutil's cli library." OFF)
if (${DHUTIL_BUILD_CLI})
  pkg_search_module(GOBJECT REQUIRED gobject-2.0)
  message("Dhutil's cli library will be built.")
  # Replace Readline with libedit
  if (${WIN32})
    pkg_search_module(el REQUIRED wineditline)
  else ()
    pkg_search_module(el REQUIRED libedit)
  endif ()
  if (${el_FOUND})
    add_definitions(-DDH_EDITLINE_USED)
  endif ()
  set(CMAKE_CXX_STANDARD 17)
  set(CLI_HEADERS dh_validator_cpp.hpp dh_readline_cpp.hpp)
  set(CLI_SOURCES dh_validator_cpp.cpp dh_readline_cpp.cpp)
  add_library(dhutil_cli SHARED "${CLI_HEADERS}" "${CLI_SOURCES}")
  target_link_libraries(dhutil_cli PUBLIC
    ${el_LIBRARIES} ${GOBJECT_LIBRARIES} dhutil_string)
  target_include_directories(dhutil_cli PUBLIC ${GOBJECT_INCLUDE_DIRS})
  add_executable(example_cpp example.cpp)
  target_link_libraries(example_cpp PUBLIC dhutil_cli dhutil_string)
  set_target_properties(dhutil_cli
            PROPERTIES
            SOVERSION "${DHUTIL_VERSION_SO}"
            VERSION "${PROJECT_VERSION}")
endif ()

option(DHUTIL_BUILD_FILE_LIB "Build dhutil's file library" OFF)
if(${DHUTIL_BUILD_FILE_LIB} AND ${DHUTIL_BUILD_STRING_UTIL})
  pkg_search_module(GIO REQUIRED gio-2.0)
  message("Dhutil's file library will be built.")
  set(FILELIB_HEADERS dh_file_util.h dh_list_util.h)
  set(FILELIB_SOURCES dh_file_util.c dh_list_util.c)
  add_library(dhutil_file SHARED ${FILELIB_HEADERS} ${FILELIB_SOURCES})
  target_include_directories(dhutil_file PUBLIC ${GIO_INCLUDE_DIRS})
  target_link_libraries(dhutil_file PUBLIC ${GIO_LIBRARIES} dhutil_string)
  # configure_file("${CMAKE_CURRENT_SOURCE_DIR}/library_config/dhutil_file.pc.in"
  #         "${CMAKE_CURRENT_BINARY_DIR}/dhutil_file.pc" @ONLY)
  set_target_properties(dhutil_file
          PROPERTIES
          SOVERSION "${DHUTIL_VERSION_SO}"
          VERSION "${PROJECT_VERSION}")
endif()

option(DHUTIL_BUILD_DL "Build dhutil's download library." OFF)
if(${DHUTIL_BUILD_DL} AND ${DHUTIL_BUILD_FILE_LIB})
  pkg_search_module(CURL REQUIRED libcurl)
  message("Dhutil's download library will be built.")
  set(DL_HEADERS dh_dl.h)
  set(DL_SOURCES dh_dl.c)
  add_library(dhutil_dl SHARED ${DL_HEADERS} ${DL_SOURCES})
  target_include_directories(dhutil_dl PUBLIC ${GIO_INCLUDE_DIRS})
  target_link_libraries(dhutil_dl PUBLIC
    ${GIO_LIBRARIES} ${CURL_LIBRARIES} dhutil_file)
  set_target_properties(dhutil_dl
            PROPERTIES
            SOVERSION "${DHUTIL_VERSION_SO}"
            VERSION "${PROJECT_VERSION}")
endif()

# I don't get ready for installation.
# install(FILES "${CMAKE_CURRENT_BINARY_DIR}/dhutil_string.pc"
#         "${CMAKE_CURRENT_BINARY_DIR}/dhutil_file.pc"
#         DESTINATION "${CMAKE_INSTALL_FULL_LIBDIR}/pkgconfig")
#
# install(TARGETS dhutil_string dhutil_file
#         LIBRARY DESTINATION "${CMAKE_INSTALL_FULL_LIBDIR}")
# install(FILES ${BASE_HEADERS} DESTINATION ${CMAKE_INSTALL_FULL_INCLUDEDIR})
