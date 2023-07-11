# Conhecendo o projeto
O Akaitem ia foi desenvolvido utilizando o framework React e tem como objetivo consumir uma api de produtos e ter um sistema de checkout, onde nossa api registra os dados do pedido. Uma das curiosidades sobre esse projeto é a sua perfomance de execução, pois utilizamos um api com node e um banco de dados não relacional, tudo pensado para ter uma aplicação com grande escala de banco de dados sem perder a velocidade.

# Componentes / pages

Irei fazer uma breve descrição sobre os componentes e suas funções desenvolvidas nesse projeto, além de também mostrar estilizações dos mesmos com css dinâmico

1. Pagina Main

_Na pagina inicial podemos observar uma lista com os produtos registrados no banco, além de um header e um footer._
![1](https://github.com/perseul/node-api/assets/53841377/7b250fec-ba41-4c13-8c9e-87f3118fe4fd)

_No header podemos observar dois componentes, um logotipo com uma elipse giratória (ao clicar no logo, somos redirecionados pra pagina main) e um botão de carrinho de compras (ao clicar nos leva ao componente do carrinho)_

![header](https://github.com/perseul/node-api/assets/53841377/4996f7e6-eaf4-4730-afba-6439305723b0)

_Temos uma função de coloração "hover" ao passar o mouse em cima dos botões:_

![hover1](https://github.com/perseul/node-api/assets/53841377/f7276472-c5de-4573-b84f-893097b005d3)

![hover2](https://github.com/perseul/node-api/assets/53841377/963466c5-466c-4970-87ab-86dd91d9bed1)

_No footer temos dois botões importantes para a paginação de da listagem de nossos produtos, que atualmente estão configurados para 10 produtos em cada pagina:_

![footer](https://github.com/perseul/node-api/assets/53841377/f458b23b-a229-4f6f-8c8b-00e0ff81a98d)

2. Carrinho de compras

_aqui podemos realizar o checkout dos produtos, utilizando uma integração com o paypal para realizar o pagamento, lembrando que a conta no paypal está como sandbox, então os pagamentos e valores são fictícios (em breve terá um guia com a config do sandbox paypal), além de contar com botões para limpar e carregar produtos do carrinho_

![checkout](https://github.com/perseul/node-api/assets/53841377/8862b162-c4cf-4f6b-ab98-7a622cc13063)

![paypal](https://github.com/perseul/node-api/assets/53841377/90b87954-be9e-413b-bcc6-3fc297838447)


# Donwload / install Node

1. _**Ao clonar esse repo certifique-se que tenha o Node.js instalado em sua maquina para conseguir utilizar os comandos NPM faça o download através desse link: https://nodejs.org/pt-br/download**_ 


![node download](https://github.com/perseul/node-api/assets/53841377/c835c287-64b1-4eab-8e69-d9ff7a2668ae)

2. _**Execute o arquivo baixado e prossiga com a instalação**_

![node exe](https://github.com/perseul/node-api/assets/53841377/a8ea4325-81cb-42e8-870a-8841a8ebf5bc)

# Iniciando o aplicativo

1. _**Com o node instalado em sua maquina e o repo clonado podemos partir para inicializar o nosso server, o primeiro passo é ter a pasta node_modules, digite o seguinte comando para instalar as dependencias de nosso projeto:**_
```
npm install --force
```

* após a execução desse comando no seu CMD você irá se deparar com a seguinte estrutura de pastas e arquivos:

![estrutura](https://github.com/perseul/node-api/assets/53841377/717e55fd-eab0-4768-8c75-f254ec3f05a3)

2. Certifique que a api desenvolvida com node esteja em execução e tenha produtos adicionados, ao contrario disso o aplicativo não ira listar nenhum produto, link do repo node api: https://github.com/perseul/node-api 

![npm run dev](https://github.com/perseul/node-api/assets/53841377/586e7986-adb8-466f-96ff-1f78bf037d00)

3. Após certificar que está tudo certo com nossa api, pode iniciar o aplicativo utilizando o seguinte comando, lembrando que dessa maneira voce pode acessar o nosso app em qualquer dispositivo que estiver na rede local (conectado no wifi na mesma rede):

```
npm start
```
![npm start](https://github.com/perseul/node-api/assets/53841377/47e27b63-b0be-4dd2-90d5-4f3c0e558b84)

