cmake_minimum_required(VERSION 3.25)

project(VulkanRenderer)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Vulkan REQUIRED)
find_package(glfw3 CONFIG REQUIRED)
find_package(glm CONFIG REQUIRED)

add_executable(VulkanRenderer main.cpp)

target_link_libraries(VulkanRenderer PRIVATE
    Vulkan::Vulkan
    glfw
    glm::glm
)