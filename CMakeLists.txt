cmake_minimum_required(VERSION 3.22)

# Reusable components live in the esp-idf-components submodule. Only the ones
# this firmware uses are added: the repo also holds components (BLE, modems,
# sensors) that need settings this build does not turn on.
set(SHARED ${CMAKE_CURRENT_LIST_DIR}/shared/components)
set(EXTRA_COMPONENT_DIRS
    ${SHARED}/identity ${SHARED}/portal ${SHARED}/status_http ${SHARED}/udp_log
    ${SHARED}/ota_rx ${SHARED}/button ${SHARED}/mdns_name ${SHARED}/wifi_net
    ${SHARED}/st7789 ${SHARED}/text ${SHARED}/tdisplay_s3 ${SHARED}/esp_try)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(tdisplay_webserver)
