cmake_minimum_required(VERSION 3.10)
project(Lab5 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(MSVC)
    add_compile_options(/Zc:__cplusplus)
endif()

# Путь к OpenCV
set(OpenCV_DIR "C:/opencv/build")

# Явно указываем рантайм компилятора (vc16 = MSVC 2026)
set(OpenCV_RUNTIME vc16)

# Подключаем ТОЛЬКО те модули, которые реально используются в main.cpp
find_package(OpenCV REQUIRED COMPONENTS core imgproc highgui videoio)

add_executable(${PROJECT_NAME} main.cpp)
target_include_directories(${PROJECT_NAME} PRIVATE ${OpenCV_INCLUDE_DIRS})
target_link_libraries(${PROJECT_NAME} PRIVATE ${OpenCV_LIBS})

# Копирование DLL рядом с exe
if(WIN32)
    file(GLOB OPENCV_DLLS "${OpenCV_DIR}/x64/vc16/bin/*.dll")
    if(NOT OPENCV_DLLS)
        file(GLOB OPENCV_DLLS "${OpenCV_DIR}/x64/vc15/bin/*.dll")
    endif()
    if(NOT OPENCV_DLLS)
        file(GLOB OPENCV_DLLS "${OpenCV_DIR}/x64/vc17/bin/*.dll")
    endif()

    if(OPENCV_DLLS)
        add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
            COMMAND ${CMAKE_COMMAND} -E copy_if_different ${OPENCV_DLLS} $<TARGET_FILE_DIR:${PROJECT_NAME}>
        )
    endif()
endif()