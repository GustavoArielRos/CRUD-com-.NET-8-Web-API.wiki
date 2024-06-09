# Integração de banco de dados: adicionando Entity Framework e banco de dados SQL Server

* agora vamos usar a base de dados
* criar uma pasta chamada "Data"
* dentro dela criar um arquivo chamada dataconext( é nesse arquivo que faz a conexão com o banco de dados)

![image](https://github.com/GustavoArielRos/CRUD-com-.NET-8-Web-API/assets/101509337/52fc28d2-d26e-43ac-8c89-d5add2369de0)

* ali acima que tem a conexão com o banco de dados, porém chamamos a conectionstring la do "appsettings.json"

![image](https://github.com/GustavoArielRos/CRUD-com-.NET-8-Web-API/assets/101509337/62ef9bec-baea-4706-a7ae-fec2250de417)

* essa parte aqui eu criei e é la que pegamos o "token" que conecta com o banco de dados
* a conectio string tem que ser algo parecido com isso

![image](https://github.com/GustavoArielRos/CRUD-com-.NET-8-Web-API/assets/101509337/b28259e9-6735-4aaa-824d-26e0aed61960)

* no Program.cs registrar no data context la,vamos adicionar o serviço de DbContext
* Microsoft.EntityFrameworkCore.SqkServe ---> a gente tem que baixar isso para poder o "UseSqlServer"

![image](https://github.com/GustavoArielRos/CRUD-com-.NET-8-Web-API/assets/101509337/7bbf8134-1513-4ffc-a521-49fe3d4e2d7a)


