# README.md

<!--
author:   Andrea Charão

email:    andrea@inf.ufsm.br

version:  0.0.1

language: PT-BR

narrator: Brazilian Portuguese Female

comment:  Material de apoio para a disciplina
          ELC117 - Paradigmas de Programação
          da Universidade Federal de Santa Maria

translation: English  translations/English.md

link:     https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.css

script:   https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.js

-->

<!--
nvm use v14.21.1
liascript-devserver --input README.md --port 3001 --live
-->

[![LiaScript](https://raw.githubusercontent.com/LiaScript/LiaScript/master/badges/course.svg)](https://liascript.github.io/course/?https://raw.githubusercontent.com/elc117/demo-javalin-codespace-2025b/main/README.md)

# Web Service em Java

![A simple diagram showing a web client communicating with a web server (backend)](assets/web-client-server-780.png)

## Framework Javalin

- [Javalin]() é um framework em Java para desenvolvimento backend de aplicações web
- Comparável com [Flask](https://flask.palletsprojects.com/en/stable/) (Python) ou [Express.js](https://expressjs.com/) (JavaScript/Node.js)
- Requer instalação de algumas bibliotecas adicionais (já inclui um servidor HTTP)

## Exemplos


### Exemplo mínimo: hello


Arquivo: [HelloJavalin.java](javalin/src/main/java/demo/HelloJavalin.java)

``` java

```


### Exemplo: random advice

- Um serviço que fornece conselhos aleatórios 😀
- Arquivo: [randomAdviceService.hs](javalin/src/main/java/demo/RandomAdviceService.java)

``` java

```

- Backend com resposta dinâmica: diferente da rota estática do exemplo anterior ("Hello"), aqui a resposta muda a cada requisição.

### Exemplo: random advice (JSON)

- Agora com resposta em formato JSON
- Arquivo: [RandomAdviceServiceJson.java](javalin/src/main/java/demo/RandomAdviceServiceJson.java)


``` java

```



### Exemplo: POI service

- Exemplo que consulta um serviço de Pontos de Interesse



``` java
```

- Rota `/near/:lat/:lon` recebe parâmetros latitude e longitude.
- Retorna aqueles mais próximos (filtragem da lista por distância).

### Exemplo: SQLite

``` java

```

- Integração de Javalin a um banco SQLite, salvando e consultando dados

## Desenvolvimento

### Codespaces

- Todos os códigos deste repositório são executáveis no Codespaces!
- Para isso:

  - Faça login no GitHub
  - Acesse https://github.com/elc117/demo-javalin-codespace-2025b
  - Clique no botão Code -> aba Codespaces -> Create codespace on main
  - Aguarde a criação... (leva algum tempo)



### Compilação e execução

- É fornecido um arquivo [Makefile](javalin/Makefile) que contém vários comandos para compilação, execução e teste
- O [Makefile](javalin/Makefile) é usado pelo programa `make`, que está instalado no Codespaces
- Para executar o serviço `HelloJavalin`:
  ``` bash
  make hello
  ```
- Para executar outros serviços, substitua `hello` por um destes outros serviços: `advice-text`, `advice-json`, `poi` ou `sqlite` 
- Se tudo correr bem, ao iniciar um serviço vai ser criado um servidor web que atenderá às requisições


### Teste

- Para testar cada exemplo, vai ser preciso fazer requisições web para as rotas 
- Todos exemplos aceitam requisições GET (leitura), que podem ser enviadas pelo navegador na URL
- O exemplo com SQLite também aceita POST (escrita), que precisa de parâmetros
- No Codespaces, é possível expor o serviço (escolher modo Public) com uma URL externa e acessá-lo pelo computador local

