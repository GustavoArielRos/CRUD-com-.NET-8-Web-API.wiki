* o Controller que tem os métodos especifico a tabela que queremos pegar
* appsetting.json que tem a conectionstring que faz a conexão com o banco
* no Program.cs temos que adicionar o context
* o DataContext recebe a interface DbContext para conseguir usas as classes criadas com os parametros herdados do DbContext que é algo que tem haver com banco de dados
* o Migration é algo que colocamos no package manager console(indo em tools(ferramentas)) e la que cria de fato a tabela e o banco de dados
* usamos o update para colocar no sqlserver mesmo
* as Entidades é onde vai ter os atributos no caso as colunas que queremos criar para a tabela