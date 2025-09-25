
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

<p>A seguir, apresentamos uma visão geral dos módulos que compõem o sistema Recicla-aí, seguida por uma análise detalhada de suas funcionalidades críticas e dos Padrões de Projeto utilizados.</p>

<div class="markdown-heading">
<h3 class="heading-element">Cliente (Frontend)</h3>
</div>
<p> Desenvolvido em <strong>React.js</strong> (JavaScript). Responsável por renderizar a interface com o usuário. Faz requisições para a API (backend) para cadastro, login, consulta de pontos de coleta e histórico de reciclagem.</p>
<ul>
 <li><strong>Exemplos de telas:</strong>
  <ul>
   <li>Página inicial com mapa de pontos de coleta</li>
   <li>Tela de login e cadastro</li>
   <li>Dashboard do usuário com estatísticas de reciclagem</li>
  </ul>
 </li>
</ul>

<div class="markdown-heading">
<h3 class="heading-element">Recicla-aí API (Backend)</h3>
</div>
<p>Implementada em <strong>Django + Django REST Framework (Python)</strong>. Centraliza as regras de negócio e fornece serviços para o frontend.</p>
<ul>
 <li><strong>Principais funcionalidades:</strong>
  <ul>
   <li>Autenticação e autorização de usuários</li>
   <li>Gerenciamento de pontos de coleta</li>
   <li>Registro de atividades de reciclagem</li>
  </ul>
 </li>
 <li><strong>Exemplos de endpoints:</strong>
  <ul>
   <li>POST /usuarios/registrar</li>
   <li>POST /usuarios/login</li>
   <li>GET /coletas/</li>
   <li>POST /coletas/registrar</li>
  </ul>
 </li>
</ul>

<div class="markdown-heading">
<h3 class="heading-element">Banco de Dados</h3>
</div>
<p>Utiliza <strong>PostgreSQL com PostGIS</strong>. Responsável pelo armazenamento persistente das informações. O uso da extensão PostGIS permite consultas espaciais eficientes, facilitando a busca de pontos próximos.</p>
<ul>
 <li><strong>Estruturas principais:</strong>
  <ul>
   <li><strong>Usuários:</strong> dados de cadastro, credenciais.</li>
   <li><strong>Pontos de Coleta:</strong> localização georreferenciada, tipos de resíduos aceitos.</li>
   <li><strong>Coletas/Histórico:</strong> registros de reciclagem feitos pelos usuários.</li>
  </ul>
 </li>
</ul>

<div class="markdown-heading">
<h3 class="heading-element">Tarefas Assícronas</h3>
</div>
<p>Gerenciadas com <strong>Celery + Redis</strong>. Usadas para processamento em background sem travar a aplicação, garantindo uma resposta rápida da API para o usuário.</p>
<ul>
 <li><strong>Exemplos de tarefas:</strong>
  <ul>
   <li>Envio de notificações (ex: lembrete de coleta)</li>
   <li>Processamento de relatórios de reciclagem</li>
   <li>Integrações externas futuras (ex: APIs de prefeituras ou cooperativas)</li>
  </ul>
 </li>
</ul>

<div class="markdown-heading">
<h3 class="heading-element">Integração e Comunicação</h3>
</div>
<p>O Frontend se comunica com o Backend via requisições <strong>HTTP/REST</strong>. O Backend, por sua vez, acessa o Banco de Dados para persistir e consultar informações. O Celery/Redis é acionado pelo backend quando há tarefas demoradas que precisam ser executadas em segundo plano.</p>

<hr>

<div class="markdown-heading">
<h2 class="heading-element">Análise Detalhada de Funcionalidades e Padrões de Projeto</h2>
</div>
<p>Para ilustrar a arquitetura e o uso de padrões de projeto, detalhamos a seguir funcionalidades essenciais do sistema.</p>

<div class="markdown-heading">
<h4 class="heading-element">1. Funcionalidade: Busca de Pontos de Coleta (Padrão Facade)</h4>
</div>
<p><strong>Descrição:</strong> Permite que um usuário encontre pontos de coleta próximos a partir de sua geolocalização. A classe de serviço <code>PontoColetaService</code> atua como uma <strong>Fachada (Facade)</strong>, simplificando a interação entre a View da API e a complexa lógica de consultas geoespaciais no banco de dados PostGIS. A View apenas chama um método simples, como <code>buscar_pontos_proximos(lat, lon)</code>, sem precisar conhecer os detalhes da implementação.</p>
<p><strong>Diagrama de Sequência:</strong></p>
<p><strong>Diagrama de Classes:</strong></p>



<div class="markdown-heading">
<h4 class="heading-element">2. Construção de Relatórios de Reciclagem (Padrão Builder)</h4>
</div>
<p><strong>Descrição:</strong> O sistema precisa gerar relatórios complexos de reciclagem, que podem conter múltiplas seções (dados do usuário, estatísticas de itens, impacto ambiental, período) e ser exportado em diferentes formatos (PDF, CSV). O padrão <strong>Builder</strong> é usado para separar a construção de um objeto complexo de sua representação final.</p>
<p>Um objeto <code>Diretor</code> (<code>GeradorDeRelatorios</code>) coordena a construção passo a passo, utilizando um objeto <code>Builder</code> (<code>RelatorioBuilder</code>). Implementações concretas como <code>RelatorioPDFBuilder</code> e <code>RelatorioCSVBuilder</code> definem como cada parte do relatório é construída para um formato específico.</p>
<p><strong>Diagrama de Classes:</strong></p>
<pre><code class="language-mermaid">
classDiagram
    class GeradorDeRelatorios {
        -builder: RelatorioBuilder
        +construirRelatorio()
    }
    class RelatorioBuilder {
        &lt;&lt;interface&gt;&gt;
        +construirCabecalho()
        +construirCorpo()
        +construirRodape()
        +getResultado()
    }
    class RelatorioPDFBuilder {
        +construirCabecalho()
        +construirCorpo()
        +construirRodape()
        +getResultado(): PDF
    }
    class RelatorioCSVBuilder {
        +construirCabecalho()
        +construirCorpo()
        +construirRodape()
        +getResultado(): CSV
    }
    class Relatorio {
        -partes: list
        +adicionar(parte)
    }
    GeradorDeRelatorios o-- RelatorioBuilder
    RelatorioBuilder &lt;|-- RelatorioPDFBuilder
    RelatorioBuilder &lt;|-- RelatorioCSVBuilder
    RelatorioPDFBuilder ..> Relatorio : cria
    RelatorioCSVBuilder ..> Relatorio : cria
</code></pre>
<p><strong>Por que foi usado?</strong> Permite a criação de diferentes representações de um mesmo objeto (relatório em PDF ou CSV) sem alterar o processo de construção. O código cliente (que solicita o relatório) fica mais limpo e a adição de novos formatos de relatório no futuro se torna trivial.</p>

<div class="markdown-heading">
<h4 class="heading-element">3. Processamento de Itens Reciclados (Padrão Visitor)</h4>
</div>
<p><strong>Descrição:</strong> O histórico de reciclagem de um usuário é composto por uma lista de diferentes tipos de itens (<code>Papel</code>, <code>Plastico</code>, <code>Vidro</code>, etc.). Precisamos executar diversas operações sobre essa lista, como calcular a pontuação total, gerar um relatório de impacto ambiental ou verificar elegibilidade para bônus. O padrão <strong>Visitor</strong> permite adicionar novas operações a essas classes de itens sem modificá-las.</p>
<p>Criamos uma interface <code>ItemVisitor</code> com métodos <code>visit(Papel)</code>, <code>visit(Plastico)</code>, etc. Operações concretas, como <code>CalculadoraPontosVisitor</code> ou <code>ImpactoAmbientalVisitor</code>, implementam essa interface. Cada classe de item (<code>Papel</code>, <code>Plastico</code>) tem um método <code>accept(visitor)</code>, que chama o método correspondente do visitor.</p>
<p><strong>Diagrama de Classes:</strong></p>
<pre><code class="language-mermaid">
classDiagram
    class ItemReciclavel {
        &lt;&lt;interface&gt;&gt;
        +accept(v: ItemVisitor)
    }
    class Papel {
        +accept(v: ItemVisitor)
    }
    class Vidro {
        +accept(v: ItemVisitor)
    }
    class ItemVisitor {
        &lt;&lt;interface&gt;&gt;
        +visitPapel(p: Papel)
        +visitVidro(v: Vidro)
    }
    class CalculadoraPontosVisitor {
        +pontos: int
        +visitPapel(p: Papel)
        +visitVidro(v: Vidro)
    }
    class ImpactoAmbientalVisitor {
        +co2_economizado: float
        +visitPapel(p: Papel)
        +visitVidro(v: Vidro)
    }
    ItemReciclavel &lt;|-- Papel
    ItemReciclavel &lt;|-- Vidro
    ItemVisitor &lt;|-- CalculadoraPontosVisitor
    ItemVisitor &lt;|-- ImpactoAmbientalVisitor
    ItemReciclavel o-- ItemVisitor
</code></pre>
<p><strong>Por que foi usado?</strong> Para adicionar uma nova operação (ex: "Calcular valor monetário para cooperativa"), basta criar um novo Visitor. Não é necessário alterar nenhuma das classes de itens, que podem ser consideradas estáveis. Isso mantém o código limpo, coeso e aderente ao Princípio Aberto/Fechado.</p>

<div class="markdown-heading">
<h4 class="heading-element">4. Estrutura de Categorias de Materiais (Padrão Composite)</h4>
</div>
<p><strong>Descrição:</strong> Os materiais recicláveis podem ser organizados em uma estrutura de árvore. Por exemplo, a categoria "Embalagens" pode conter "Plásticos" e "Metais". Por sua vez, "Plásticos" pode conter itens individuais como "Garrafa PET" e "Saco de Lixo". O padrão <strong>Composite</strong> é usado para tratar tanto objetos individuais (folhas, "Garrafa PET") quanto composições de objetos (nós, "Plásticos") de maneira uniforme.</p>
<p>Criamos uma interface comum <code>ComponenteMaterial</code> com operações como <code>calcularPontuacao()</code>. A classe <code>Material</code> (folha) implementa essa operação diretamente. A classe <code>Categoria</code> (nó) também implementa a operação, mas a delega para cada um de seus filhos, somando os resultados.</p>
<p><strong>Diagrama de Classes:</strong></p>
<pre><code class="language-mermaid">
classDiagram
    class ComponenteMaterial {
        &lt;&lt;interface&gt;&gt;
        +get_nome(): string
        +calcular_pontuacao(): int
    }
    class Material {
        -nome: string
        -pontos: int
        +get_nome(): string
        +calcular_pontuacao(): int
    }
    class Categoria {
        -nome: string
        -filhos: ComponenteMaterial[]
        +adicionar(c: ComponenteMaterial)
        +remover(c: ComponenteMaterial)
        +get_nome(): string
        +calcular_pontuacao(): int
    }
    ComponenteMaterial &lt;|-- Material
    ComponenteMaterial &lt;|-- Categoria
    Categoria "1" o-- "*" ComponenteMaterial
</code></pre>
<p><strong>Por que foi usado?</strong> Simplifica o código cliente, que não precisa se preocupar se está lidando com um item individual ou uma categoria inteira. Ele pode chamar <code>calcular_pontuacao()</code> em qualquer objeto do tipo <code>ComponenteMaterial</code>, e a estrutura hierárquica se encarrega do resto. Isso torna o sistema mais flexível para adicionar novos materiais e categorias.</p>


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
