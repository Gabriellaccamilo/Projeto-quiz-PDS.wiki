O Tech Quiz utiliza um padrão de Arquitetura em Camadas baseado no framework Spring Boot. Esta escolha visa a separação de responsabilidades, facilitando a manutenção e a testabilidade do sistema para as apresentações orais agendadas para março de 2026.

***🧩 Componentes do Sistema***

A estrutura é dividida em quatro componentes principais que trabalham de forma integrada:
Controller (Camada de Exposição): Representada pela classe UsuarioController.java, gerencia as requisições HTTP e define os endpoints da API REST.
Model/Entity (Camada de Dados): Representada pela classe Usuario.java, utiliza JPA (Java Persistence API) para mapear os dados que serão persistidos no banco de dados.
Repository (Camada de Persistência): Utiliza a interface UsuarioRepository.java, que estende JpaRepository para realizar operações de CRUD sem a necessidade de SQL manual.
Front-end (Camada de Visão): Interface Web (HTML/JS) .

***🛠️ Princípios e Propriedades de Software***

A implementação do back-end segue princípios fundamentais de Programação e Desenvolvimento de Software (PDS) para garantir a qualidade do produto final:
1. Encapsulamento e Ocultação de Informação
Os atributos da classe Usuario (nome, email, senha) são declarados como private.
O acesso aos dados é restrito a métodos públicos get e set, protegendo a integridade do objeto.
2. Responsabilidade Única 
Cada componente possui uma função única: o Controller lida com a Web, o Repository com o banco de dados e o Model com a representação da informação.

