Este repositorio contiene un programa de hello world.
El propósito es aprender sobe el manejo de git, github y del ecosistema del desarrollo software profesional

Requisitos: Compilador C++17, CMake 3.20 o superior

Para configurar el compilador, compilar y ejecutar el programa:
cmake -S . -B build -G Ninja
cmake --build build
.\build\hello.exe