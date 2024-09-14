# Requisitos

## Hardware
* ESP32
* Sensor LDR
* LED
* Protoboard
* Cabos

## Software
* linux com Kernel >= 4.0
* Arduino IDE
* Compilador GCC
* Make

## Passos para instalação

### Firmware ESP32
1. Abra o Arduino IDE
1. Carregue o firmware smartlamp.ino
1. Selecione a placa Node32s em ferramentas -> Placa
1. Escolha a porta USB correta para a placa
1. Carregue o firmware com Skatch -> Upload

Driver do Kernel
1. Clone o repositório do projeto: git clone https://github.com/yanlucr/Hands-On-Linux.git e cd Hands-On-Linux/smartlamp-kernel-module
2. Compile o driver: make
3. Carregue o módulo: sudo insmod sysfs.ko
4. Verifique se o módulo foi carregado: dmesg | tail

   
