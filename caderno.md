 # Caderno Python
# 1- Olá mundo

este é um exemplo de código python:

`print("Óla Mundo")`

No sistema operacional Windows o interpretador Python deverá ser instalado para que possa ser utilizado, nos sistemas operacionais derivados de Linux na sua maioria já vem com o interpretador Python instalado por padrão, no macOS também. Para saber se o interpretador Python está instalado e qual sua versão utilize o comando a seguir:

`python --version `

Caso não tenha o interpretador Python instalado, faça a instalação, é um pré-requisito para poder construir programas e scripts em Python.

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

`cmd`

Para entrar no prompt do python digitar python:

`python`

Para sair do prompt do python digitar:

`exit()`

Identação no python(TAB) significa um bloco de código, em outras linguagens de programação usamos {} em python usa-se a identação(TAB)

# 2 - Exercicios de programação
1 - Faça um programa que receba a como entrada dois números inteiros e faça a multiplicação entre esses dois números
https://github.com/amandaanaju23/cadernopython/blob/main/multiplicador.py

2- Faça um programa que pergunte ao usuario sua idade, o programa responde se ele é de maior ou menor de idade
https://github.com/amandaanaju23/cadernopython/blob/main/idadee.py


# 3 - Jogo RENPY
Perguntas:

3.1 - O que é RENPY?

R:Ren'Py é um mecanismo de novela visual - usado por milhares de criadores de todo o mundo, que ajuda você a usar palavras, imagens e sons para contar histórias interativas que rodam em computadores e dispositivos móveis. além de ser uma linguagem facil de aprender.

3.2 - Como feito para instalar e criar um novo jogo no RENPY?

R:Depois de baixar o Ren'Py, você deseja extraí-lo e executá-lo.
No Windows, clique duas vezes no arquivo executável que você baixou. Ele extrairá o Ren'Py em uma pasta chamada renpy-<version>. Você pode mudar para essa pasta e executar renpy.exe. (O arquivo renpy.exe pode ser apresentado como renpy se as extensões estiverem ocultas.)

Crie um novo projeto escolhendo "Criar novo projeto" no iniciador.O iniciador solicitará um nome de projeto. Como "A pergunta" já foi respondida, você deve inserir algo diferente, como "Minha pergunta" e digitar enter.Depois disso, o iniciador solicitará que você selecione a resolução do projeto. 1280x720 é um bom compromisso entre o tamanho do jogo e a qualidade da imagem.O iniciador solicitará que você escolha um esquema de cores.Neste ponto, Ren'Py processará um pouco e cuspirá um modelo de jogo simples. O modelo usava arte e texto de espaço reservado, mas é executável e oferece suporte aos recursos esperados, como reversão, carregamento e salvamento. Escolha "Launch Project" para executá-lo.

3.3 - Qual o comando para criar um novo personagem?

R:`define e= character("NOME DO PERSONAGEM")`

  `define b= character("NOME DO PERSONAGEM")`

3.4 - Como exibir a fala do personagem?

R:é preciso anunciar qual personagem vai falar usando o comando:

`show` nome do personagem
em seguida digite o "Character" que define o personagem e na mesma linha escreva dentro de aspas a fala 

# 4 - Menu interativo RENPY
4.1 - Descreva como Criar um menu interativo na Engine RENPY, mostre um exemplo de código:

R:A `menu `declaração permite apresentar uma escolha ao jogador:


    `s "Sure, but what's a \"visual novel?\""`

`menu:`

    `"It's a videogame.":`
        `jump game`

    `"It's an interactive book.":`
        `jump book`

`label game:`

    `m "It's a kind of videogame you can play on your computer or a console."`

    `jump marry`

`label book:`

    `m "It's like an interactive book that you can read on a computer or a console."`

    `jump marry`

`label marry:`

    `"And so, we become a visual novel creating duo."`

# 5 - Exercícios Python
5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário].

r: https://github.com/amandaanaju23/cadernopython/commit/5d9f3937e598627a755489202c65ee1e19407df9

`nome=input("Qual seu nome?")`

`print("Seja bem vindo",nome)`

5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.

r: https://github.com/amandaanaju23/cadernopython/commit/02d22344aa2a716dcec74312381070bb00830e7b

`C = 5 * ((F-32) / 9).`

5.3 - Faça um programa que peça para o usuário digite uma letra e verifique se a letra é vogal ou consoante

r: https://github.com/amandaanaju23/cadernopython/blob/main/letra.py

`char=input("digite uma letra")`

`if char == "a":`

   `print("voce digitou uma vogal")`

`senão :`

   `print ( "voce digitou uma consoante" )`
