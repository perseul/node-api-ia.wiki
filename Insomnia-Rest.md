# Instalando o Insomnia REST (Download Insomnia)

1. _**Primeiro passo para utilizar o insomnia rest é fazer o download na pagina oficial https://insomnia.rest/download e instalar o arquivo .exe**_

![insomnia down](https://github.com/perseul/node-api/assets/53841377/603c2fa9-8343-48f9-9abf-e5e17ff6e6fc)

# Criando requisições http (Create requests)

1. _**Para realizar os requests devemos estar com a nossa api desenvolvida conectada e escutando a porta 3001: [node api wiki](https://github.com/perseul/node-api/wiki/Node-api)**_

![node1](https://github.com/perseul/node-api/assets/53841377/94a349c7-fb1f-4e9a-bda3-565813b4d424)

2. _**Agora sim partimos para a interface do Insomnia REST, clique no icone (+) ou digite o atalho ctrl + n para criar um novo "request http"**_

![insomnia 1](https://github.com/perseul/node-api/assets/53841377/03cfbe48-a7ae-406d-a163-a574f66717de)

3. _**Escolha o método da requisição a ser utilizado clicando na setinha para baixo, no caso da nossa aplicação teremos a seguinte estrutura de métodos (2 get, 1 post, 1 put e 1 delete)**_

![methods](https://github.com/perseul/node-api/assets/53841377/0c458973-1e0a-4555-ad01-06dc3d782866)

4. _**No final teremos a seguinte estrutura para manipular os dados dos produtos de nossa API:**_

![estrutura](https://github.com/perseul/node-api/assets/53841377/e8fd4e34-9d45-44ab-84fa-0df9f7e2ce9a)

# Configurando requests (Request config)

1. _**Para configurarmos os requests devemos adicionar o URL do request e também o body com o json, porém o body só vai precisar ser informado para o post e o update de produtos**_

2. _**List products example, devemos fazer a requisição no endpoint http://localhost:3001/api/products e assim podemos ver no objeto de resposta a listagem com todos os produtos registrados no banco.**_

![get1](https://github.com/perseul/node-api/assets/53841377/d5358a54-7c33-41e7-ab72-095bf1d66c00)

![get1 example](https://github.com/perseul/node-api/assets/53841377/6425fac0-9225-4d84-8549-030005076a5d)



3. _**Product info, aqui devemos informar um id no final do endpoint exemplo: http://localhost:3001/api/products/6487abe9abe87c7e250e7329 para obter as informações de um unico produto em especifico, voce pode consultar o id dos produtos no objeto de resposta da primeira requisição (list products example)**_

![get2](https://github.com/perseul/node-api/assets/53841377/410fdf30-21ad-4166-a229-30bf3b81adc4)


![get2 example](https://github.com/perseul/node-api/assets/53841377/467f33e0-88c0-4f54-b392-0de9114a5df9)

4. _**Add products, para adicionar produtos devemos enviar um request post no endpoint http://localhost:3001/api/products informando também um body com as informações do produto: body de exemplo**_
```
{
  "title":"playstation 5 teste",
	"description":"playstation 5",				 
  "avatar":"https://images.kabum.com.br/produtos/fotos/sync_mirakl/181395/          Console-Playstation-5-825GB-Leitor-Digital-PS5-_1658863170_g.jpg",
	"value":"50000",  
	"url":"https://pt.wikipedia.org/wiki/PlayStation_5"
}
```
![body1](https://github.com/perseul/node-api/assets/53841377/6641c091-f408-4367-944a-5471b2a83686)

![body example](https://github.com/perseul/node-api/assets/53841377/18754bb9-f5e0-43d0-a5ae-2c45ce8c97bf)

5. _**Update products, para atualizar os produtos informamos o endpoint com o id do produto a ser alterado: http://localhost:3001/api/products/6487abe9abe87c7e250e7329 juntamente com o body informando as informações novas que o produto alterado terá**_

![update1](https://github.com/perseul/node-api/assets/53841377/e9963d87-e775-4208-9cba-8a32e9ab4349)

6. _**Delete products, para deletar basta escolher o método delete e informar no final do endpoint o id do produto a ser deletado: http://localhost:3001/api/products/6487abe9abe87c7e250e7329**_

![delete1](https://github.com/perseul/node-api/assets/53841377/418ca820-00c2-475a-b17d-af67cea76e55)

# Requests com insomnia [repo]
1. **_Nesse repo voce irá encontrar as coleções de requests no insomnia, se quiser pode clonar e sincronizar no seu workspace_**
https://github.com/perseul/insomnia-rest

