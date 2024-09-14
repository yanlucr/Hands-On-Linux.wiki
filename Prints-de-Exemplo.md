# Leitura e Escrita com Sysfs

## Exemplo de leitura de led:
* cat /sys/kernel/smartlamp/ledd
* ADICIONAR PRINTs

## Exemplo de leitura de ldr:
* cat /sys/kernel/smartlamp/ldr
* ADICIONAR PRINTs


## Exemplo de escrita no arquivo led:
* echo 1 > /sys/kernel/smartlamp/ldr
* ADICIONAR PRINTs

## Verifique o valor escrito com dmesg
* sudo dmesg -w
* ADICIOANR PRINT

* Saída no buffer do kernel
* Valor escrito no arquivo led 1
