cmake_minimum_required(VERSION 3.14)

project(vscpl1drv_vectorxl LANGUAGES C CXX)

include(FetchContent)

# VSCP is used for headers and dllist.c, not as a CMake subproject.
if(POLICY CMP0169)
    cmake_policy(SET CMP0169 OLD)
endif()

FetchContent_Declare(
    vscp
    GIT_REPOSITORY https://github.com/grodansparadis/vscp.git
    GIT_TAG 27e09e6e035b9ce53a6b971add3b74be2fd30884
)

FetchContent_GetProperties(vscp)
if(NOT vscp_POPULATED)
    FetchContent_Populate(vscp)
endif()

if(WIN32)
    set(VECTOR_XL_SDK_ROOT "" CACHE PATH "Path to the Vector XL Driver Library SDK")

    find_path(
        VECTOR_XL_INCLUDE_DIR
        NAMES vcand.h
        HINTS "${VECTOR_XL_SDK_ROOT}" "$ENV{VECTOR}" "$ENV{VECTORDRV}"
        PATH_SUFFIXES include Include
    )

    if(CMAKE_SIZEOF_VOID_P EQUAL 8)
        set(_vector_xl_library_names vcandm64 vcand64)
    else()
        set(_vector_xl_library_names vcandm32 vcand32)
    endif()

    find_library(
        VECTOR_XL_LIBRARY
        NAMES ${_vector_xl_library_names}
        HINTS "${VECTOR_XL_SDK_ROOT}" "$ENV{VECTOR}" "$ENV{VECTORDRV}"
        PATH_SUFFIXES lib lib64 Lib
    )

    if(NOT VECTOR_XL_INCLUDE_DIR OR NOT VECTOR_XL_LIBRARY)
        message(FATAL_ERROR
            "Vector XL Driver Library SDK not found. Set VECTOR_XL_SDK_ROOT, "
            "or set VECTOR_XL_INCLUDE_DIR and VECTOR_XL_LIBRARY explicitly."
        )
    endif()

    add_library(vscpl1_vectorxldrv SHARED
        common/dlldrvobj.cpp
        common/vectorxlobj.cpp
        windows/vectorxldrv.cpp
        windows/vectorxldrv.def
        "${vscp_SOURCE_DIR}/src/common/dllist.c"
    )

    target_include_directories(vscpl1_vectorxldrv PRIVATE
        common
        "${vscp_SOURCE_DIR}/src/common"
        "${vscp_SOURCE_DIR}/src/vscp/common"
        "${VECTOR_XL_INCLUDE_DIR}"
    )

    target_compile_definitions(vscpl1_vectorxldrv PRIVATE
        WIN32
        _CRT_SECURE_NO_WARNINGS
    )

    target_link_libraries(vscpl1_vectorxldrv PRIVATE "${VECTOR_XL_LIBRARY}")

    set_target_properties(vscpl1_vectorxldrv PROPERTIES
        CXX_STANDARD 11
        CXX_STANDARD_REQUIRED YES
        CXX_EXTENSIONS NO
        OUTPUT_NAME vscpl1_vectorxldrv
    )
else()
    message(STATUS "The Vector XL driver target is only available on Windows.")
endif()
