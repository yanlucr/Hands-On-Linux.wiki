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
Relatório Individual (Use a aba Wiki do repositório)
Titulo: 2.1.2 - Fazer o driver ler uma mensagem pela porta serial

Descreva a sua implementação.
Descreva as dificuldades para tratar com o buffer e string em baixo nivel.

Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)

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

#  4- Finalizar o Repositório
 * Não é necessario relátorio

