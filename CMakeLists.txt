cmake_minimum_required(VERSION 3.16)
project(MedVisionPreprocessing LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(OpenCV REQUIRED)

add_executable(medvision_preprocess
    cpp/src/main.cpp
    cpp/src/preprocessing.cpp
)

target_include_directories(medvision_preprocess PRIVATE
    cpp/include
    ${OpenCV_INCLUDE_DIRS}
)

target_link_libraries(medvision_preprocess PRIVATE ${OpenCV_LIBS})
