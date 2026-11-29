cmake_minimum_required(VERSION 3.20)

project(HelloWorldAdvanced VERSION 0.2.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(hello src/main.cpp)

enable_testing()
add_test(NAME hello_imprime_saludo COMMAND hello)
set_tests_properties(hello_imprime_saludo PROPERTIES PASS_REGULAR_EXPRESSION "Hello, World!")
