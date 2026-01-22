FILE(GLOB SOURCES *.c)
if (IDF_VERSION_MAJOR LESS 6)
    list(APPEND component_list driver)
else()
    list(APPEND component_list esp_driver_gpio)
endif()
idf_component_register(SRCS ${SOURCES}
                       INCLUDE_DIRS "."
                       REQUIRES spidriver
                       PRIV_REQUIRES ${component_list})
