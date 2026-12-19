cmake_minimum_required(VERSION 3.16)
set(EXTRA_COMPONENT_DIRS $ENV{IDF_PATH}/examples/bluetooth/esp_hid_device/main)
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(esp32s3_hid_bridge)
