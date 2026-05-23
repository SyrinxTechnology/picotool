add_library(model STATIC
        model.cpp)

target_include_directories(model PUBLIC ${CMAKE_CURRENT_LIST_DIR} ${CMAKE_CURRENT_BINARY_DIR})

target_link_libraries(model PUBLIC boot_uf2_headers boot_picoboot_headers pico_platform_headers errors)

# Fix glibc 2.40+ / GCC 13 incompatibility:
# 1. pico-sdk defines __unused as __attribute__((unused)), conflicting with
#    glibc's struct_mutex.h field name -> -U__unused removes it at command-line
#    level so that later header redefinitions override the empty command-line undef;
#    use -D__unused= to effectively no-op it regardless of include order.
# 2. PTHREAD_MUTEX_INITIALIZER changed in glibc 2.40+; ext/concurrence.h tries
#    to use it as a brace-initializer for a class member which now fails.
#    _GTHREAD_USE_MUTEX_INIT_FUNC / _GTHREAD_USE_RECURSIVE_MUTEX_INIT_FUNC tell
#    gthr-default.h to undef the static initializer macros and expose the
#    __gthread_*_init_function helpers instead, which work correctly at runtime.
target_compile_options(model PRIVATE
    -D__unused=__unused_field
    -D_GTHREAD_USE_MUTEX_INIT_FUNC
    -D_GTHREAD_USE_RECURSIVE_MUTEX_INIT_FUNC
)

add_custom_target(unreadable_rom_data DEPENDS
        ${CMAKE_CURRENT_BINARY_DIR}/rp2350_a2_rom_end.h
        ${CMAKE_CURRENT_BINARY_DIR}/rp2350_a3_rom_end.h
        ${CMAKE_CURRENT_BINARY_DIR}/rp2350_a4_rom_end.h)

add_custom_command(OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/rp2350_a2_rom_end.h
        COMMAND ${CMAKE_COMMAND}
            -D BINARY_FILE=${CMAKE_CURRENT_LIST_DIR}/rp2350_a2_rom_end.bin
            -D OUTPUT_NAME=rp2350_a2_rom_end
            -P ${CMAKE_CURRENT_LIST_DIR}/../cmake/binh.cmake
        COMMENT "Configuring rp2350_a2_rom_end.h"
        VERBATIM)
add_custom_command(OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/rp2350_a3_rom_end.h
        COMMAND ${CMAKE_COMMAND}
            -D BINARY_FILE=${CMAKE_CURRENT_LIST_DIR}/rp2350_a3_rom_end.bin
            -D OUTPUT_NAME=rp2350_a3_rom_end
            -P ${CMAKE_CURRENT_LIST_DIR}/../cmake/binh.cmake
        COMMENT "Configuring rp2350_a3_rom_end.h"
        VERBATIM)
add_custom_command(OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/rp2350_a4_rom_end.h
        COMMAND ${CMAKE_COMMAND}
            -D BINARY_FILE=${CMAKE_CURRENT_LIST_DIR}/rp2350_a4_rom_end.bin
            -D OUTPUT_NAME=rp2350_a4_rom_end
            -P ${CMAKE_CURRENT_LIST_DIR}/../cmake/binh.cmake
        COMMENT "Configuring rp2350_a4_rom_end.h"
        VERBATIM)

add_dependencies(model unreadable_rom_data)
