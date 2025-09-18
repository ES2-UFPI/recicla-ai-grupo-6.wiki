<div class="markdown-heading">
<h1 class="heading-element">Visão geral</h1>
</div>
<p>[Descrever aqui a visão geral da arquitetura do projeto Recicla-aí. Explicar o modelo de arquitetura escolhido (ex: camadas, microsserviços, SPA com API, etc.) e como os principais componentes se comunicam entre si.]</p>
<p align="center">
  [Inserir aqui o diagrama da arquitetura em camadas do Recicla-aí]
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

<div class="markdown-heading">
<h1 class="heading-element">Diagrama de implantação</h1>
</div>
<p>[Inserir aqui uma descrição textual do diagrama de implantação, explicando como os artefatos de software (aplicação web, API, banco de dados) serão distribuídos nos nós de hardware (servidores, serviços de nuvem, etc.).]</p>
<p align="center">
  [Inserir aqui o Diagrama de Implantação do Recicla-aí]
</p>
<p>[Fornecer detalhes adicionais sobre a implantação, explicando como as diferentes partes se comunicam na infraestrutura de produção.]</p>

<div class="markdown-heading">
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
