# _Acesso ao Mongo DB_
1.  **_Crie uma conta ou faça login na plataforma de cloud do MongoDB no seguinte endereço: https://account.mongodb.com/account/login_**

![mongo1](https://github.com/perseul/node-api/assets/53841377/71804754-a76d-4ed3-8cd1-c0a6045d9006)


# Criar base de dados (Create database)

1.  _**Crie um novo projeto**_

![mongo2](https://github.com/perseul/node-api/assets/53841377/78b6b827-da45-4927-b0b0-c746867d0350)

2. _**Crie um database (clique no botao build database)**_

![mongo3](https://github.com/perseul/node-api/assets/53841377/090b9292-c2bc-47c9-891c-2c05cc07caa3)

3. _**Selecione a opção gratuita e clique em "create"**_

![mongo4](https://github.com/perseul/node-api/assets/53841377/634ec18b-2557-4e03-8789-0c1cd997e365)

4. _**Crie um nome de usuario e senha para acessar o banco, Adicione um endereço de ip e clique em finish and close**_

![mongo5](https://github.com/perseul/node-api/assets/53841377/b51f014b-9feb-4824-84c3-5230f49bee3e)
![mongo6](https://github.com/perseul/node-api/assets/53841377/7ea67ccb-6b9f-42bf-ba1d-d306f49d0ff8)

# Conectar api ao banco (Connect)

1. _**Com o cluster criado clique em connect para obter as credenciais e metódos de acesso ao banco, em seguida acesse a seção "drivers"**_
![cluster](https://github.com/perseul/node-api/assets/53841377/1e79a873-aadb-4dd0-baaa-bea48b70598f)
![drivers](https://github.com/perseul/node-api/assets/53841377/4978f1cb-a35b-484e-8932-7c95b6c93a91)

2. _**No nosso caso estamos realizando a integração ao banco via node api, então selecione a versão do node e copie o connection string com as credencias do banco, substitua <password> pela senha registrada quando o banco foi criado.**_
![connect](https://github.com/perseul/node-api/assets/53841377/43ab7776-f499-4929-b0a5-6b4c25307ad3)


# Credenciais na aplicação (Connection string)

1. _**Dentro do arquivo server.js substitua o valor das variaveis com o seu respectivo usuario e senha do banco, além de inserir o restante de seu URL (linha 17) como parametro da função mongoose.connect(`mongodb+srv://${DB_USER}:${DB_PASSWORD}@banco`) MUDE AS CREDENCIAS DENTRO DO ARQUIVO SERVER.JS APENAS SE FOR USAR O SEU BANCO CRIADO, SE QUISER UTILIZAR O MEU PODE INICIAR A APLICAÇÃO COM AS CREDENCIAS QUE JÁ ESTÃO LÁ, ESSA DOCUMENTAÇÃO É APENAS PARA INSTRUIR A CRIAÇÃO DE UMA NOVA BASE**_

![credencias](https://github.com/perseul/node-api/assets/53841377/e6b97893-e69c-494f-90a6-085631867b82)


# Coleções de dados (Collections)

1. _**Após ter seu banco criado e com os dados adicionados podemos consultar os registros clicando em "Browse Collections"**_
![collection1](https://github.com/perseul/node-api/assets/53841377/4f293604-09cc-4faf-8327-c1e0e0c78b20)

2. _**No exemplo abaixo estou listando as coleções criadas pela nossa api, ela irá gerar coleção de produtos e pedidos, enfim nessa aba podemos monitorar os dados gerados. (Irei adicionar a seção da wiki sobre Insomnia e como manipular os dados atráves de requests http em nossa api)**_
![registros](https://github.com/perseul/node-api/assets/53841377/e6f0c6a7-10f7-4b98-b300-1909f0fbfc32)
