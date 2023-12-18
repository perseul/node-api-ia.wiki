# Conhecendo o projeto
_**A ia-node-api foi desenvolvida com node e utiliza comandos NPM (node package manager) para a sua execução, o objetivo dessa api é validar e manipular dados com integração ao banco de dados MongoDb, utilizando a biblioteca do Mongoose para realizar a conexão.**_ 

# Download / Install Node
1. _**Ao clonar esse repo certifique-se que tenha o Node.js instalado em sua maquina para conseguir utilizar os comandos NPM faça o download através desse link: https://nodejs.org/pt-br/download**_ 


![node download](https://github.com/perseul/node-api/assets/53841377/c835c287-64b1-4eab-8e69-d9ff7a2668ae)

2. _**Execute o arquivo baixado e prossiga com a instalação**_

![node exe](https://github.com/perseul/node-api/assets/53841377/a8ea4325-81cb-42e8-870a-8841a8ebf5bc)

# Iniciando o servidor

1. _**Com o node instalado em sua maquina e o repo clonado podemos partir para inicializar o nosso server, o primeiro passo é ter a pasta node_modules, digite o seguinte comando para instalar as dependencias de nosso projeto:**_
```
npm install --force
```
![npm install](https://github.com/perseul/node-api/assets/53841377/d783382a-72bf-4d4c-a5fa-a6745f46c5c9)


* após a execução desse comando no seu CMD você irá se deparar com a seguinte estrutura de pastas e arquivos:

![node modules destacado](https://github.com/perseul/node-api/assets/53841377/7032f538-5af9-499e-9b72-24929af54b16)

2. _**Antes de iniciar o servidor, de uma checada nas credencias de acesso ao banco (connection string) no arquivo server.js, certifique-se de ter o seu endereço de ip registrado para acessar o banco de dados, caso seu IP não esteja registrado, siga o passo a passo para a criação de uma banco de dados e como obter as credenciais com acesso liberado ao seu IP (wiki create database on MongoDB atlas): https://github.com/perseul/node-api/wiki/MongoDB-Atlas---Database**_

![connect](https://github.com/perseul/node-api/assets/53841377/1397d285-9439-4840-8d6c-caa9f39c2550)

* substitua os campos com os valores das credenciais obtidas ao criar o banco no MongoDB Atlas.

3. _**Agora com as credenciais inseridas corretamente, podemos finalmente iniciar o nosso servidor com o comando:**_
```
npm run dev
```

![npm run dev](https://github.com/perseul/node-api/assets/53841377/586e7986-adb8-466f-96ff-1f78bf037d00)

* se deu tudo certo você irá ver a mensagem (Conectamos ao MongoDB!) e já conseguir realizar as requisições na porta 3001 via Insomnia: link da wiki criando e configurando as requisições http via Insomnia rest: https://github.com/perseul/node-api/wiki/Insomnia-Rest , se quiser dar uma olhada no app front end com React que consome os dados dessa api, de uma olhada nesse link: https://github.com/perseul/akaitem

# Testes de integração
Com o server já iniciado e escutando a porta 3001 (mensagem "Conectamos ao mongoDB"), abra uma nova janela de terminal e digite o seguinte comando para executar o arquivo de testes com o mocha:
```
npx mocha ./tests/httpTest.js
```
![tests](https://github.com/perseul/node-api/assets/53841377/330e07e0-5487-4de9-9dc9-dd68d1e23330)


# Swagger
Foi adicionado a interface do Swagger para a documentação da API, com o server iniciado pode acessar essa UI no seguinte endpoint em seu navegador:
```
http://localhost:3001/doc
```
![Swagger](https://github.com/perseul/node-api/assets/53841377/de85e1e5-f0c3-4b0a-9111-b340fc01c7ee)

*Irei continuar complementado essa documentação do Swagger, pois podemos adicionar muitas informações com essa ferramenta.

