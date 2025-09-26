<h3>Tutorial: Testando uma API Django com Postman</h3>

<h4>Pré-requisito: Servidor Django Ativo</h4>
<p>Este tutorial assume que seu servidor de desenvolvimento Django já está rodando. Para iniciá-lo, execute o seguinte comando no terminal do seu projeto (com o ambiente virtual ativado):</p>
<pre><code>python manage.py runserver</code></pre>
<p>Deixe este terminal aberto durante todo o processo.</p>

<hr>

<h4>1. Testando a Conexão (Requisição GET)</h4>
<p>Este passo serve para garantir que o Postman consegue "conversar" com a sua aplicação Django.</p>

<h5>Passo 1: Criar a Requisição</h5>
<ul>
    <li>Abra o aplicativo <strong>Postman</strong>.</li>
    <li>Clique no ícone de <strong>+</strong> para criar uma nova requisição.</li>
</ul>

<h5>Passo 2: Configurar e Enviar</h5>
<ul>
    <li>No menu dropdown de método, garanta que <strong>GET</strong> esteja selecionado.</li>
    <li>No campo de URL, digite o endereço da página de administração do seu projeto:</li>
</ul>
<pre><code>http://127.0.0.1:8000/admin/</code></pre>
<ul>
    <li>Clique no botão azul <strong>Send</strong>.</li>
</ul>

<h5>Passo 3: Analisar a Resposta</h5>
<p>Você deve ver no canto direito o status <strong>"200 OK"</strong>. No painel de resposta, na aba <strong>Body</strong>, o código HTML da página de login do admin será exibido. Isso confirma que a conexão foi um sucesso.</p>

<hr>

<h4>2. Enviando Dados para a API (Requisição POST)</h4>
<p>Agora, vamos testar o endpoint que criamos para registrar um ponto de coleta, enviando dados no formato JSON.</p>

<h5>Passo 1: Criar a Requisição</h5>
<ul>
    <li>No Postman, crie uma nova requisição clicando no <strong>+</strong>.</li>
</ul>

<h5>Passo 2: Configurar a Requisição</h5>
<ul>
    <li>No menu dropdown de método, mude para <strong>POST</strong>.</li>
    <li>No campo de URL, digite o endereço do endpoint que criamos:</li>
</ul>
<pre><code>http://127.0.0.1:8000/coleta/registrar/</code></pre>

<h5>Passo 3: Montar o Corpo (Body) da Requisição</h5>
<ol>
    <li>Abaixo da barra de URL, clique na aba <strong>Body</strong>.</li>
    <li>Selecione a opção <strong>raw</strong>.</li>
    <li>Na mesma linha, à direita, clique no menu dropdown que provavelmente diz "Text" e mude para <strong>JSON</strong>.</li>
    <li>Na caixa de texto principal, cole os dados em formato JSON:</li>
</ol>
<pre><code>{
    "nome_local": "UFPI - Centro de Tecnologia",
    "material_aceito": "Papel e Papelão"
}</code></pre>

<h5>Passo 4: Enviar a Requisição</h5>
<ul>
    <li>Clique no botão azul <strong>Send</strong>.</li>
</ul>

<h5>Passo 5: Analisar os Resultados</h5>
<ul>
    <li><strong>No Postman:</strong> A resposta do servidor aparecerá no painel de baixo com o status <strong>"201 Created"</strong> e o corpo JSON de sucesso que programamos na <code>view</code>.</li>
    <li><strong>No terminal do Django:</strong> A mensagem <code>DADOS RECEBIDOS DO POSTMAN: ...</code> aparecerá, provando que o servidor recebeu e processou a informação.</li>
</ul>

<hr>

<h4>3. Conclusão</h4>
<p>Com estes testes, confirmamos que nossa API Django não apenas está online, mas também é capaz de receber e processar dados enviados por um cliente externo como o Postman. Esta é uma etapa fundamental no desenvolvimento de qualquer aplicação, permitindo que o backend seja testado de forma independente do frontend.</p>