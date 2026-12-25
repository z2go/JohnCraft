cmake_minimum_required(VERSION 3.20)
project(JohnCraft)

set(CMAKE_CXX_STANDARD 14)

# Tell CMake where Homebrew installs sfml@2 on Apple Silicon
list(APPEND CMAKE_PREFIX_PATH "/opt/homebrew/opt/sfml@2")

# Find the SFML 2 components your project uses
find_package(SFML 2.5 COMPONENTS graphics window system audio network REQUIRED)

include_directories(.)

add_executable(JohnCraft
        Block.cpp
        Block.h
        Entity.cpp
        Entity.h
        FloorItem.cpp
        FloorItem.h
        InventoryItem.cpp
        InventoryItem.h
        main.cpp
        Player.cpp
        Player.h
)

# Link the actual SFML binaries to your executable
target_link_libraries(JohnCraft PRIVATE
        sfml-graphics
        sfml-window
        sfml-system
        sfml-audio
        sfml-network
)

file(COPY ${CMAKE_SOURCE_DIR}/Assets DESTINATION ${CMAKE_BINARY_DIR})