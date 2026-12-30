cmake_minimum_required(VERSION 3.5)

project(PhotoResizerQt)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)

find_package(Qt5 COMPONENTS Widgets REQUIRED)

set(SOURCES
    PhotoResizerQt/main.cpp
    PhotoResizerQt/mainwindow.cpp
    PhotoResizerQt/aboutdialog.cpp
    PhotoResizerQt/photoopendialog.cpp
)

set(HEADERS
    PhotoResizerQt/mainwindow.h
    PhotoResizerQt/aboutdialog.h
    PhotoResizerQt/photoopendialog.h
)

set(FORMS
    PhotoResizerQt/mainwindow.ui
    PhotoResizerQt/aboutdialog.ui
    PhotoResizerQt/photoopendialog.ui
)

set(RESOURCES
    PhotoResizerQt/resources.qrc
)

add_executable(PhotoResizerQt
    ${SOURCES}
    ${HEADERS}
    ${FORMS}
    ${RESOURCES}
)

target_include_directories(PhotoResizerQt PRIVATE PhotoResizerQt)
target_link_libraries(PhotoResizerQt PRIVATE Qt5::Widgets)
