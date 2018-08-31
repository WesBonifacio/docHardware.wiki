# Introdução
Na parte eletrônica do projeto da “Casa Automatizada” optamos por utilizar um microprocessador chamado “Raspberry Pi”, na qual irá fazer comunicar as luzes da maquete para elas acenderem ou apagarem conforme a instrução passada pelo usuário, por meio do aplicativo e da conexão à nuvem.

# Raspbian
O Raspbian é o sistema operacional da Rasp, é necessário configura-lo para usar. Conforme a documentação, abaixo o passo a passo para instalação:
1.	Primeiro, você adiciona uma "linha de código-fonte" ao seu arquivo /etc/apt/sources.list e instala as dependências de construção.
2.	Então você faz o download da fonte (como usuário normal ).
3.	Então você executa o dpkg-buildpackage para construir o DEB.
4.	Finalmente, você instala o DEB (s) com dpkg -i

Para mais informações acesse:

http://forums.debian.net/viewtopic.php?f=16&t=38976 

https://www.raspbian.org/RaspbianDocumentation

