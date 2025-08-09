cmake_minimum_required(VERSION 3.10)
project(SFMLProject)

set(CMAKE_CXX_STANDARD 17)
set(SOURCE_FILES main.cpp)

find_package(SFML 2.5 COMPONENTS graphics window system REQUIRED)

add_executable(SFMLProject ${SOURCE_FILES})
target_link_libraries(SFMLProject sfml-graphics sfml-window sfml-system)

