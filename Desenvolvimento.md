# Estrutura do Driver

O arquivo principal do driver é o sysfs.c, que implementa as funções attr_show e attr_store. Estas funções permitem a interação entre o sistema e o hardware via sysfs.

## Função attr_show
* Quando o arquivo led é lido, o nome do desenvolvedor é exibido.
* Quando o arquivo ldr é lido, a string DevTITANS¨ é exibida.


## Função attr_store
* Proíbe a escrita no arquivo ldr, retornando erro
* Permite escrever um valor no arquivo led e exibe o valor escrito no buffer do kernel usando o printk.

## Funções importantes
* usb_probe - função chamada quando o dispositivo é conectado
* usb_disconnect - função chamada quando o dispositivo é desconectado
* attr_show - exibe valores lidos
* attr_store - permite escrever dados ou retornar um erro se houve.
