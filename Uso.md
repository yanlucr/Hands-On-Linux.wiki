# Interação com sysfs

O driver interage com o sistema através de arquivos no /sys/kernel. Para acessar esses arquivos, use o terminal com permissão de root.

## Ler Valores

Para ler os valores do driver:
* cat /sys/kernel/smartlamp/led
* cat /sys/kernel/smartlamp/ldr


### Escrever valores:
Para escrever valores no arquivo led:
* echo 1 > /sys/kernel/smartlamp/led

Verifique a mensagem do kernel com:
* sudo dmesg -w

