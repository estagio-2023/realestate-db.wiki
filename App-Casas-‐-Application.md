<a name="readme-top"></a>

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/silva096/app-casas">
    <img src="https://github.com/estagio-2023/appcasas-db/raw/master/imagens/logo/casas-high-resolution-logo.png" width="180" height="150"></img>
  </a>

<h3 align="center">Aplicação Casas</h3>

  <p align="center">
    An application that allows you to list your home on the real estate market.
    <br />
    <br />
    ·
    <a href="https://github.com/silva096/app-casas/issues">Reportar um Bug</a>
    ·
  </p>
</div>

<!-- About the project -->
## About the project

<div align="center">
      <img src="https://github.com/estagio-2023/appcasas-db/raw/master/imagens/product_demo.png"/>
</div>

### Definitions
- **Property**: property that is inserted in order to be advertised in our application.

- **Seller**: person that works for the real estate agency and that takes care of the bureaucracy and also takes care of the visit requests.

- **Customer**: person that registers and account in our application, in order to announce it's property in the house market.

- **Visit Request**: when a potential buyer submits their details in order to schedule a visit to the property.


- **Property Type**: the type of property to be advertised.
(Garage, Room, House, Apartment, Studio)

- **City**: Portugal's cities list

- **Amenities**: Property extras.
(Laundry, Balcony, Swimming pool, Terrace, Storage room)

- **Typology**: number of rooms in a property (if applicable)
(T0, T1, T2, T3, T4, T5)

### Business Rules
Sellers are associated with a property, so they are responsible for visits and bureaucracy, in the case of a proposal to acquire the property.
Each advertised property has an associated seller.

Whenever a client wishes to use the platform to advertise their property, they must register.
He must provide all the necessary information (Name, Email, Password).

When registering the property to be advertised, the client must indicate what amenities it has, the type of property, the city where it belongs and its type.

Whenever a potential buyer wants to visit the house, we must register their information (name, email)

### Technologies

* [![Angular][Angular.io]][Angular-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Database
<div align="center">
<img src="https://github.com/estagio-2023/appcasas-db/raw/master/BaseDados/DB_Diagram.png"/>
</div>

<!-- GETTING STARTED -->
## Pre Requisites
<ul>
  <li>PostgreSQL</li>
  <li>Git</li>
  <li>Visual Studio Code</li>
</ul>
Para este projeto, será necessário seguir os passos abaixo:

### Download e Instalação do PostgreSQL

  <ol>
    <li>Faça o download do PostgreSQL através do link <a href="https://www.postgresql.org/download/">https://www.postgresql.org/download/</a> de acordo com seu sistema operacional</li>
    <li>Defina um password para o superuser da database. Podes usar "postgres", por exemplo, e deixar todas as opções como default. </br> <img src="imagens/instructions/password pgsql.jpg" alt="password screenshot"></li>
    <li>Para começar a utilizar o programa, procure por pgAdmin4 e execute.</li>
    
  </ol>

### Fazer download do Git 

<ol>
    <li>Acesse o link <a href="http://git-scm.com/download/win">http://git-scm.com/download/win </a> e faça o download do git para Windows. O download inciará automaticamente. </li>
    <li>Quando o git estiver instalado no seu pc, será possível realizar mudanças e controle de versões do projeto no repositório do GitHub, assim como fazer commits e criar branches. </li>  
  </ol>



<!-- ROADMAP -->
## Roadmap

- [ ] Base de Dados
    - [X] Desenho do Modelo de Dados | Diagrama
    - [ ] Desenvolvimento do Código para Criar a BD
    - [ ] Documentação
- [ ] Back-End
- [ ] Front-End

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACTOS -->
## Contactos

Your Name - email@email_client.com

Project Link: [https://github.com/silva096/app-casas](https://github.com/silva096/app-casas)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[database-diagram]: BaseDados/DB_Diagram.png
[product-screenshot]: imagens/product_demo.png
[Angular.io]: https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white
[Angular-url]: https://angular.io/
[Bootstrap.com]: https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white
[Bootstrap-url]: https://getbootstrap.com