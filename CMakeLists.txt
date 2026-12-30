cmake_minimum_required(VERSION 3.5)

project(PhotoShrinker)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)

find_package(Qt5 COMPONENTS Widgets REQUIRED)

set(SOURCES
    PhotoShrinker/main.cpp
    PhotoShrinker/mainwindow.cpp
    PhotoShrinker/aboutdialog.cpp
    PhotoShrinker/photoopendialog.cpp
)

set(HEADERS
    PhotoShrinker/mainwindow.h
    PhotoShrinker/aboutdialog.h
    PhotoShrinker/photoopendialog.h
)

set(FORMS
    PhotoShrinker/mainwindow.ui
    PhotoShrinker/aboutdialog.ui
    PhotoShrinker/photoopendialog.ui
)

set(RESOURCES
    PhotoShrinker/resources.qrc
)

add_executable(PhotoShrinker
    ${SOURCES}
    ${HEADERS}
    ${FORMS}
    ${RESOURCES}
)

target_include_directories(PhotoShrinker PRIVATE PhotoShrinker)
target_link_libraries(PhotoShrinker PRIVATE Qt5::Widgets)
