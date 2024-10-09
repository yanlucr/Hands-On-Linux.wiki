#  1 - Montar o prototipo ESP32 e firmware a partir das especificações

Relatório (Use a aba Wiki do repositório)
Titulo: 1 - Montar o prototipo ESP32 e firmware a partir das especificações

Descrever o esquema de montagem indicando os pinos usados e fotos da montagem e interação com o monitor serial
Descrever possiveis duvidas e soluções da atividade
Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)



#  2 - Compilar e rodar o driver mínimo no notebook

Relatório (Use a aba Wiki do repositório)

Comandos utilizados:
- lsusb -t (verificar VENDOR_ID e PROD_ID, assim como qual driver está operando atualmente)
- insmod e rmmod (instalar e remover módulo do sistema respectivamente)

Alunos responsáveis:
- Álvaro
- Yan

#  2.1.1 Alterar Firmware para leitura da serial
 * Não é necessario relátorio

#  2.1.2 Alterar função usb_read_serial

Alunos responsáveis:
- Silas
- Yan

Implementação: ler caractere por caractere até ler a resposta esperada, depois ler apenas a parte numérica da resposta e retornar.

Observações e dificuldades:
- Diferentes placas ESP-32 exibiram comportamentos diferentes: enquanto algumas tinha bastante lixo serial e retornava um caractere por vez, outras não exibiam lixo serial e retornavam a string inteira de uma vez.
- Uma das dificuldades enfrentadas foi o tratamento da string retornada pelo ESP. Essa string poderia vir prefixada com muito lixo serial e também não terminava com o caractere 0, que caracteriza uma string, tornando inconsistente o uso de funções como strstr, sprintf, etc.

#  2.2 Escrever na Serial

Comandos utilizados:
- lsusb -t (verificar VENDOR_ID e PROD_ID, assim como qual driver está operando atualmente)
- insmod e rmmod (instalar e remover módulo do sistema respectivamente)

Alunos responsáveis:
- Yan

Implementação: armazenar tanto o comando quanto seu parâmetro dentro da variável usb_out_buffer antes de enviar para o usb_bulk_msg.

Observações: trabalhar com strings em baixo nível é relativamente parecido com outras linguagens e bibliotecas, mudando apenas a abordagem, funções ou parâmetros utilizados.

#  2.3- Sysfs no driver
Relatório Individual (Use a aba Wiki do repositório)
Titulo: 2.3 - Sysfs no driver

Os prints das interações com os arquivos
Descreva os atributos da struct kobj_attribute
Liste os seus 4 atributos e explique as suas funções
Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)
![image](https://github.com/user-attachments/assets/09ea9c8d-e3d9-4d8e-a9f6-43477b8320d6)

#  3.1.1 Integração - Criar função usb_send_cmd
 * Não é necessario relátorio



#  3.1.2 Integração - Sysfs
 * Não é necessario relátorio

#  4- Adicionar DHT
 * Não é necessario relátorio

#  4.1 Adicionar DHT no protótipo e firmware

Comandos novos:
- GET_TEM (Função responsável por ler os valores do DHT e destinados a temperatura  e retorná-los no serial) 
- GET_HUM (Função responsável por ler os valores do DHT e destinados a umidade e retorná-los no serial)

Alunos responsáveis:
- Juan
- Darlysson
