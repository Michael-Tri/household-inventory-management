cmake_minimum_required(VERSION 4.2)
project(InventoryManagment)

set(CMAKE_CXX_STANDARD 20)

add_executable(InventoryManagment src/main.cpp
        src/Category.cpp
        src/Category.h
        src/Item.cpp
        src/Item.h
        src/Utils.cpp
        src/Utils.h
        src/console.cpp
        src/console.h
        src/Inventory.cpp
        src/Inventory.h)
