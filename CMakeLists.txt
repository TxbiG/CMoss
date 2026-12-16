cmake_minimum_required(VERSION 3.20 FATAL_ERROR)

project(CMoss VERSION 0.0.1 LANGUAGES C)

set(REPO_ROOT "${CMAKE_CURRENT_SOURCE_DIR}")


option(CMOSS_SANITIZE_ADDR "Enable ASan + UBSan" OFF)
option(CMOSS_SANITIZE_THREAD "Enable TSan" OFF)

if(CMOSS_SANITIZE_ADDR)
    add_compile_options(-fsanitize=address,undefined -fno-sanitize-recover=all -fno-omit-frame-pointer -g)
    add_link_options(-fsanitize=address,undefined)
elseif(CMOSS_SANITIZE_THREAD)
    add_compile_options(-fsanitize=thread -fno-omit-frame-pointer -g)
    add_link_options(-fsanitize=thread)
endif()

include(src/Moss.cmake)
