
# How Web API Works in Theory


* api compartilha tanto dados quanto funções

![image](https://github.com/GustavoArielRos/CRUD-com-.NET-8-Web-API/assets/101509337/870f1bec-3332-4239-91ab-f0f34132e3cf)

* operações de dados são(Create,Read,Update, Delete), elas que interagem com o banco de dados

* para ter essas funções expostas para fora é necessário criar uma web API application

* a Web Aplication roda em um serve

* ai é aquele esquema o App faz as requisições(request) através do protocolo http para se conectar com o banco de dados que está no servidor e assim realizando uma das 4 funções principais(métodos http)

![image](https://github.com/GustavoArielRos/CRUD-com-.NET-8-Web-API/assets/101509337/c5db7fb2-3a3d-4dd8-9fd1-02ed15ce8d45)

* entre o request e o banco de dados, a requisição passa por um "Routing" para saber qual método http deve ser acionado

![image](https://github.com/GustavoArielRos/CRUD-com-.NET-8-Web-API/assets/101509337/4ae44271-80db-4d39-8a3b-1ac7eab96ef2)

* os verbos (POST, GET , PUT/PATCH, DELETE) corresponde com as funções do WebAPI

![image](https://github.com/GustavoArielRos/CRUD-com-.NET-8-Web-API/assets/101509337/d958c4ef-cbe8-40df-b0b8-760402da47dd)


* entçao a URL combina com os verbos para ajudar o routing a saber qual método acessar

![image](https://github.com/GustavoArielRos/CRUD-com-.NET-8-Web-API/assets/101509337/3eb786fb-e3aa-4d16-9007-74f697fd8d05)

video: https://www.youtube.com/watch?v=5wVcxKbwgSc&list=PLgRlicSxjeMOUGRV28LGyqDgL0IySmGJ6


