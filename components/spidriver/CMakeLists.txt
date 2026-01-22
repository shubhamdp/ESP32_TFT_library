FILE(GLOB SOURCES *.c)

if (IDF_VERSION_MAJOR LESS 6)
    list(APPEND component_list driver)
else()
    list(APPEND component_list esp_driver_uart esp_driver_gpio esp_hw_support)
endif()

idf_component_register(SRCS ${SOURCES} INCLUDE_DIRS "."
                       PRIV_REQUIRES ${component_list})
