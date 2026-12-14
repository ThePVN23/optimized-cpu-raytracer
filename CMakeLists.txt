cmake_minimum_required(VERSION 3.10)

project(InOneWeekend)

add_executable(InOneWeekend
    main.cc
)

if(WIN32)
    target_link_libraries(InOneWeekend
        gdi32
        user32
    )
endif()

set_property(TARGET InOneWeekend PROPERTY CXX_STANDARD 20)
