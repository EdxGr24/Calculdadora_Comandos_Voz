cmake_minimum_required(VERSION 3.13)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
set(sdkVersion 2.2.0)
set(toolchainVersion 14_2_Rel1)
set(picotoolVersion 2.2.0-a4)
set(picoVscode ${USERHOME}/.pico-sdk/cmake/pico-vscode.cmake)
if (EXISTS ${picoVscode})
    include(${picoVscode})
endif()
# ====================================================================================
set(PICO_BOARD pico2_w CACHE STRING "Board type")

include(pico_sdk_import.cmake)

project(Calculadora_Voz3 C CXX ASM)

pico_sdk_init()

# 1. Definir el ejecutable PRIMERO
add_executable(Calculadora_Voz3 Calculadora_Voz3.cpp)

pico_set_program_name(Calculadora_Voz3 "Calculadora_Voz3")
pico_set_program_version(Calculadora_Voz3 "0.1")

pico_generate_pio_header(Calculadora_Voz3 ${CMAKE_CURRENT_LIST_DIR}/blink.pio)

pico_enable_stdio_uart(Calculadora_Voz3 0)
pico_enable_stdio_usb(Calculadora_Voz3 1)


# --- INTEGRACIÓN DE EDGE IMPULSE (CEREBRO DE LA CALCULADORA) ---
# Le decimos al compilador dónde encontrar los archivos de cabecera (.h)
target_include_directories(Calculadora_Voz3 PRIVATE
    ${CMAKE_CURRENT_LIST_DIR}
    ${CMAKE_CURRENT_LIST_DIR}/edge-impulse-sdk
    ${CMAKE_CURRENT_LIST_DIR}/model-parameters
    ${CMAKE_CURRENT_LIST_DIR}/tflite-model
)

# Usamos las herramientas de Edge Impulse para buscar sus archivos C++
include(${CMAKE_CURRENT_LIST_DIR}/edge-impulse-sdk/cmake/utils.cmake)

# Recolectamos la matemática del modelo y el SDK (excluyendo puertos de otros sistemas operativos)
# Recolectamos la matemática del modelo y el SDK
RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "tflite-model" "*.cpp")
RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "tflite-model" "*.c")
RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "tflite-model" "*.cc")

RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/dsp" "*.cpp")
RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/dsp" "*.c")
RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/dsp" "*.cc")

RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/classifier" "*.cpp")
RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/classifier" "*.c")
RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/classifier" "*.cc")

RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/porting/posix" "*.cpp")
RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/porting/posix" "*.c")
RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/porting/posix" "*.cc")

RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/CMSIS" "*.cpp")
RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/CMSIS" "*.c")
RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/CMSIS" "*.cc")

RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/tensorflow" "*.cpp")
RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/tensorflow" "*.c")
RECURSIVE_FIND_FILE_APPEND(EI_SOURCES "edge-impulse-sdk/tensorflow" "*.cc")


# Inyectamos todos los archivos de machine learning a tu ejecutable principal
target_sources(Calculadora_Voz3 PRIVATE ${EI_SOURCES})

# Optimizaciones de compilador críticas para redes neuronales (-O3)
target_compile_options(Calculadora_Voz3 PRIVATE -O3 -Wno-strict-aliasing)
# ---------------------------------------------------------------


# Vincular las librerías estándar de la Pi Pico
target_link_libraries(Calculadora_Voz3
    pico_stdlib
    hardware_dma
    hardware_pio
    pico_cyw43_arch_none
)

pico_add_extra_outputs(Calculadora_Voz3)