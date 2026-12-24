cmake_minimum_required(VERSION 3.19)
project(maas LANGUAGES CXX)

find_package(Qt6 6.5 REQUIRED COMPONENTS Core Widgets LinguistTools)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

qt_standard_project_setup()

qt_add_executable(maas
    WIN32 MACOSX_BUNDLE
    src/main.cpp
    src/mainwindow.cpp
    src/mainwindow.h
    src/mainwindow.ui
)

qt_add_translations(
    TARGETS maas
    TS_FILES i18n/maas_en_US.ts
)

target_link_libraries(maas
    PRIVATE
        Qt::Core
        Qt::Widgets
)

install(TARGETS maas
    BUNDLE DESTINATION .
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

qt_generate_deploy_app_script(
    TARGET maas
    OUTPUT_SCRIPT deploy_script
    NO_UNSUPPORTED_PLATFORM_ERROR
)
install(SCRIPT ${deploy_script})
