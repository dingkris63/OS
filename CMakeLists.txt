set(FREERTOS_KERNEL_PATH ${CMAKE_CURRENT_SOURCE_DIR})

add_library(freertos_config INTERFACE)
target_include_directories(freertos_config
    INTERFACE "${FREERTOS_KERNEL_PATH}/FreeRTOS-Kernel/examples/template_configuration")

if (DEFINED FREERTOS_SMP_EXAMPLE AND FREERTOS_SMP_EXAMPLE STREQUAL "1")
    message(STATUS "Build FreeRTOS SMP example")
    # Adding the following configurations to build SMP template port
    add_compile_options( -DconfigNUMBER_OF_CORES=2 -DconfigUSE_PASSIVE_IDLE_HOOK=0 )
endif()

# Select the heap port.  values between 1-4 will pick a heap.
set(FREERTOS_HEAP "4" CACHE STRING "heap4.c always be used in stm32xx" FORCE)
set(FREERTOS_PORT "GCC_ARM_CM4F" CACHE STRING "" FORCE)

# Adding the FreeRTOS-Kernel subdirectory
add_subdirectory(${FREERTOS_KERNEL_PATH}/FreeRTOS-Kernel)
target_compile_definitions(freertos_kernel PRIVATE
    STM32F40_41xxx
    STM32F407xx
)

add_library(os_lib INTERFACE)
target_link_libraries(os_lib INTERFACE freertos_config freertos_kernel)