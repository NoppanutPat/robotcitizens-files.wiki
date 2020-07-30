# MQTT compiler
  This use for compile C++ code with PAHO MQTT CPP library on beaglebone blue with kernel version 4.19
## Preparation
    git clone https://github.com/eclipse/paho.mqtt.c.git
    cd paho.mqtt.c
    git checkout v1.3.1
    cmake -Bbuild -H. -DPAHO_WITH_SSL=OFF -DPAHO_ENABLE_TESTING=OFF
    sudo cmake --build build/ --target install
    sudo ldconfig

    git clone https://github.com/eclipse/paho.mqtt.cpp
    cd paho.mqtt.cpp
    cmake -Bbuild -H. -DPAHO_BUILD_DOCUMENTATION=TRUE -DPAHO_BUILD_SAMPLES=TRUE -PAHO_WITH_SSL=FALSE
    sudo cmake --build build/ --target install
    sudo ldconfig
## Usage
    ./compile filename target_name

## Download compiler
  [Download page](https://github.com/NoppanutPat/robotcitizens-files/releases/tag/v1.0.0)
 