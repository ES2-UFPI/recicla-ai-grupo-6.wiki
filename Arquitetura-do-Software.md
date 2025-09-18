
<div class="markdown-heading">
<h1 class="heading-element">Visão geral</h1>
</div>
<p>A arquitetura do ReciclaAi segue uma organização top-down, estruturada em módulos principais que se comunicam de forma controlada, visando escalabilidade, manutenção e integração futura com sistemas externos. O padrão adotado é arquitetura em camadas (client–server com API RESTful), adaptado às necessidades do projeto, permitindo a separação clara entre frontend, backend e persistência de dados, além de integração com serviços de terceiros.</p>
    <h2>Módulos e Sub-sistemas</h2>
    <h3>Frontend (Aplicação Web)</h3>
    <ul>
        <li>Linguagem: TypeScript</li>
        <li>Framework: React.js</li>
        <li>Função: Responsável pela interação direta com o usuário (cidadãos, catadores e cooperativas). Fornece interface intuitiva, mapas interativos para localizar pontos de coleta e dashboards para acompanhamento de atividades.</li>
        <li>Comunicação: Realiza chamadas para a API REST do backend via HTTPS.</li>
    </ul>
    <h3>Backend (Serviços e Regras de Negócio)</h3>
    <ul>
        <li>Linguagem: Python</li>
        <li>Framework: Django + Django REST Framework (DRF)</li>
        <li>Função: Centraliza as regras de negócio, autenticação, gerenciamento de usuários, controle de resíduos e rotas de coleta.</li>
        <li>Comunicação: Exposição de API RESTful consumida pelo frontend e potenciais integrações externas.</li>
    </ul>
    <h3>Banco de Dados</h3>
    <ul>
        <li>SGBD: PostgreSQL com PostGIS</li>
        <li>Função: Armazena informações dos usuários, registros de resíduos, localização de pontos de coleta e dados geoespaciais (mapas, rotas).</li>
        <li>Comunicação: Conectado ao backend via ORM (Django ORM).</li>
    </ul>
    <h2>Regras de Comunicação</h2>
    <ul>
        <li>Frontend ↔ Backend: Comunicação via API RESTful, utilizando JSON sobre HTTPS.</li>
        <li>Backend ↔ Banco de Dados: Conexão segura com PostgreSQL utilizando ORM para abstração de queries.</li>
        <li>Backend ↔ Serviços Externos: Integração com APIs de geolocalização, sistemas de notificação (Firebase) e autenticação social.</li>
    </ul>
    <h2>Bibliotecas e Tecnologias de Terceiros</h2>
    <ul>
        <li>Django REST Framework (DRF): Criação de endpoints RESTful.</li>
        <li>PostGIS: Suporte a dados geoespaciais no PostgreSQL.</li>
        <li>React.js: Construção de interface reativa e responsiva.</li>
        <li>TypeScript: Garantia de maior robustez no frontend.</li>
        <li>Leaflet.js ou Mapbox: Exibição de rotas e pontos de coleta.</li>
        <li>Firebase: Envio de notificações push.</li>
    </ul>
    <h2>Padrão Arquitetural</h2>
    <p>O padrão adotado é a arquitetura em camadas (Layered Architecture) com separação em:</p>
    <ul>
        <li>Camada de apresentação (Frontend)</li>
        <li>Camada de aplicação (Backend – lógica de negócio e APIs)</li>
        <li>Camada de dados (Banco de Dados relacional com suporte a dados espaciais)</li>
    </ul>

<p align="center">
<img width="1681" height="439" alt="image" src="https://github.com/user-attachments/assets/6baab491-6dc4-4a8c-9738-5dabb13d0344" />
</p>

<div class="markdown-heading">
<h1 class="heading-element">Detalhamento dos módulos</h1>
</div>


<div class="markdown-heading">
<h3 class="heading-element">Cliente (Frontend)</h3>
</div>
<p> Desenvolvido em **React.js** (JavaScript).

Responsável por renderizar a interface com o usuário.
Faz requisições para a API (backend) para cadastro, login, consulta de pontos de coleta e histórico de reciclagem.
- Exemplos de telas: 
  - Página inicial com mapa de pontos de coleta
  - Tela de login e cadastro
  - Dashboard do usuário com estatísticas de reciclagem</p>

<div class="markdown-heading">
<h3 class="heading-element">Recicla-aí API (Backend)</h3>
</div>
<p>Implementada em **Django + Django REST Framework (Python)**.

Centraliza as regras de negócio e fornece serviços para o frontend.
Principais funcionalidades:
  - Autenticação e autorização de usuários
  - Gerenciamento de pontos de coleta
  - Registro de atividades de reciclagem

Exemplos de endpoints:
  - POST /usuarios/registrar
  - POST /usuarios/login
  - GET /coletas/
  - POST /coletas/registrar</p>

<div class="markdown-heading">
<h3 class="heading-element">Banco de Dados</h3>
</div>
<p>Utiliza PostgreSQL com PostGIS.

Responsável pelo armazenamento persistente das informações.
- Estruturas principais:
  - **Usuários**: dados de cadastro, credenciais
  - **Pontos de Coleta**: localização georreferenciada, tipos de resíduos aceitos
  - **Coletas/Histórico**: registros de reciclagem feitos pelos usuários

PostGIS permite consultas espaciais, facilitando a busca de pontos próximos.</p>

<div class="markdown-heading">
<h3 class="heading-element">Tarefas Assícronas</h3>
</div>
<p>Gerenciadas com Celery + Redis.

Usadas para processamento em background sem travar a aplicação.
- Exemplos de tarefas:
  - Envio de notificações (ex: lembrete de coleta)
  - Processamento de relatórios de reciclagem
  - Integrações externas futuras (ex: APIs de prefeituras ou cooperativas).</p>

<div class="markdown-heading">
<h3 class="heading-element">Integração e Comunicação</h3>
</div>
<p> O Frontend se comunica com o Backend via requisições HTTP/REST.

O Backend acessa o Banco de Dados para salvar e consultar informações.

O Celery/Redis é acionado pelo backend quando há tarefas demoradas que precisam ser executadas em segundo plano.</p>


# Diagrama de Implantação  

Na implantação do ReciclaAi, o **Frontend (React.js)** é executado no **navegador do usuário**, acessando o **Backend (Django + DRF)** hospedado em um servidor web seguro (**HTTPS**).  

O backend se conecta ao **Banco de Dados PostgreSQL com PostGIS**, responsável pelo **armazenamento persistente** e **consultas geoespaciais**. 

Para tarefas assíncronas, o backend envia mensagens ao **Redis**, que atua como **broker**, sendo consumidas pelos **workers do Celery**.  

O sistema também integra serviços externos, como a **API de Geolocalização** para rotas e mapas e o **Firebase** para envio de notificações push.  

Essa organização garante **separação de responsabilidades**, **escalabilidade** e **comunicação segura** entre os módulos.  

![Diagrama de implantação](https://github.com/user-attachments/assets/fad8d15d-4f81-4941-bbfb-da6040bb66a6)



Em resumo, a arquitetura de implantação atende aos requisitos:  
- **Funcionais**: autenticação, geolocalização, notificações em tempo real, registros de coleta.  
- **Não funcionais**: segurança (HTTPS), escalabilidade (Redis + Celery), integridade de dados (PostgreSQL/PostGIS).  


<h1 class="heading-element">Definição tecnológica</h1>
</div>
<p>O projeto Recicla-aí será desenvolvido utilizando um conjunto de tecnologias modernas e robustas, escolhidas para garantir performance, escalabilidade e uma boa experiência de desenvolvimento. A seguir, detalhamos a stack tecnológica para cada camada da aplicação.</p>

| Categoria              | Tecnologia Sugerida     | Linguagem  |
| :--------------------- | :---------------------- | :--------- |
| **Cliente (Frontend)** | React.js                | JavaScript |
| **API (Backend)** | Django + DRF            | Python     |
| **Banco de Dados** | PostgreSQL com PostGIS  | SQL        |
| **Tarefas Assíncronas**| Celery com Redis        | Python     |

<p>Podemos definir também outras tecnologias e serviços que iremos utilizar para desenvolver e implantar:</p>
<ul>
  <li><strong>Visual Studio Code</strong>: editor de código-fonte principal;</li>
  <li><strong>Git & GitHub</strong>: para controle de versão e gerenciamento do projeto;</li>
</ul>
