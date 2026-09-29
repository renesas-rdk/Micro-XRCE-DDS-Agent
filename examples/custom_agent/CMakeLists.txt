# examples/custom_agent/CMakeLists.txt
add_executable(CustomXRCEAgent
    custom_agent.cpp
    helper.c
    rz_rproc.c
    platform_info.c
)

if(TARGET CustomXRCEAgent)
    # OpenAMP and libmetal ship neither a pkg-config file nor a CMake package
    # config, so they have to be located by hand. In a cross build the toolchain
    # sets CMAKE_FIND_ROOT_PATH to the sysroot and CMAKE_FIND_ROOT_PATH_MODE_*
    # to ONLY, so find_path()/find_library() resolve inside the sysroot; do not
    # hardcode host paths here, they would point at the build machine's headers.
    find_path(OPENAMP_INCLUDE_DIR
        NAMES openamp/open_amp.h
        DOC "Directory containing openamp/open_amp.h")

    find_path(METAL_INCLUDE_DIR
        NAMES metal/io.h
        DOC "Directory containing metal/io.h")

    # Link against the unversioned development symlinks rather than a specific
    # soname: OpenAMP went from libopen_amp.so.0 to libopen_amp.so.1 in the 1.x
    # releases, and pinning the soname breaks the build on every bump.
    find_library(OPENAMP_LIBRARY
        NAMES open_amp
        DOC "Path to libopen_amp")

    find_library(METAL_LIBRARY
        NAMES metal
        DOC "Path to libmetal")

    message(STATUS "OPENAMP_INCLUDE_DIR = ${OPENAMP_INCLUDE_DIR}")
    message(STATUS "METAL_INCLUDE_DIR   = ${METAL_INCLUDE_DIR}")
    message(STATUS "OPENAMP_LIBRARY     = ${OPENAMP_LIBRARY}")
    message(STATUS "METAL_LIBRARY       = ${METAL_LIBRARY}")

    if(NOT OPENAMP_INCLUDE_DIR OR NOT METAL_INCLUDE_DIR)
        message(FATAL_ERROR
            "OpenAMP/Metal headers NOT FOUND. Install libopen-amp-dev and "
            "libmetal-dev (into the sysroot when cross compiling), or set "
            "OPENAMP_INCLUDE_DIR and METAL_INCLUDE_DIR manually.")
    endif()

    if(NOT OPENAMP_LIBRARY OR NOT METAL_LIBRARY)
        message(FATAL_ERROR
            "OpenAMP/Metal libraries NOT FOUND. Install libopen-amp-dev and "
            "libmetal-dev (into the sysroot when cross compiling), or set "
            "OPENAMP_LIBRARY and METAL_LIBRARY manually.")
    endif()

    if(OPENAMP_LIBRARY MATCHES "^/usr/local" OR METAL_LIBRARY MATCHES "^/usr/local")
        message(FATAL_ERROR
            "Library detected in /usr/local is NOT valid. Please install it in /usr or remove the conflicting /usr/local version.")
    endif()

    target_include_directories(CustomXRCEAgent PRIVATE
        ${OPENAMP_INCLUDE_DIR}
        ${METAL_INCLUDE_DIR}
    )

    target_link_libraries(CustomXRCEAgent PRIVATE
        ${PROJECT_NAME}
        ${OPENAMP_LIBRARY}
        ${METAL_LIBRARY}
        rt
        dl
    )

    set_target_properties(CustomXRCEAgent PROPERTIES
        CXX_STANDARD 11
        CXX_STANDARD_REQUIRED YES
    )
endif()
