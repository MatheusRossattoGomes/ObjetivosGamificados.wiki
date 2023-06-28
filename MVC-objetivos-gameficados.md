
## Introdução
### Esse projeto tem como objetivo fornecer uma solução com o mínimo viável sobre uma demanda de um professor parceiro. A solução consistem em uma aplicação composta por uma api C# e um front-end JS que gerencia objetivos.


## Estrutura do projeto
* ApiObjGamificado - Nesta pasta se encontra o back-end em liguagem C#;
* FrontTest - Nesta pasta se encontra o front-end em liguagem JS;
* jsonExamples - Nesta pasta tem alguns exemplos de JSON enviados pelo front-end ao back-end;
* sql - Nesta pasta se encontra os scripts para criação do banco de dados e população do enum.



## Requisitos
* SQL server;
* Compilador de sua preferencia (Recomenda-se o VsCode).


## Como executar

### 1. Baixar o projeto
* Deve se fazer o git clone de todo o projeto para uma pasta da sua escolha.

### 2. Criar banco de dados
* Recomenda se a utilização do SQL server, a tecnologia MySql não é compatível com a versão do projeto. Outras tecnologias não foram testadas;
* O nome do banco utilizado foi "ObjGamificados" com o usuário padrão "sa" e senha "123456" caso deseja trocar alguma dessas informações é presciso lembrar de alterar "DefaultConnection" no arquivo "ApiObjGamificado/appsetings.json";
* Após isso é só rodar os scripts da pasta "sql" sendo respectivamente "CreateBanco" e depois "ScriptTiposObjetivosEnum".

### 3. Executar back-end
* É necessário abrir a pasta "ApiObjGamificado" em um compilador C#;
* Instalar as dependências do mesmo;
* Ao executar a aplicação rodará no local host na porta 5002 (http://localhost:5002/swagger/index.html);

### 4. Executar front-end
* É necessário abrir a pasta "FrontTeste" em um compilador JS;
* Instalar as dependências do mesmo;
* Abrir o arquivo main.js, a execução deve ser feita nesse arquivo via node.js;
* Ao executar a aplicação rodará no local host na porta 5000 (http://localhost:5000);



 

