Abra o `mysite/settings.py`. Ele é um módulo normal do Python com variáveis de módulo representando as configurações do Django.
Por padrão, a configuração DATABASES usa SQLite. A usuraremos nesse tutorial. Isso evita a instalação de dependências adicionais.
Enquanto estiver editando `mysite/settings.py`, mude `TIME_ZONE` para `"America/Sao_Paulo"`.
Para usar bancos de dados no nosso sistema, precisaremos criar as tabelas antes de usá-las.

    ...\> py manage.py migrate

O comando `migrate` analisa a configuração `INSTALLED_APPS` e cria todas as tabelas de banco de dados necessárias de acordo com as configurações definidas em `mysite/settings.py` e as migrações de banco de dados fornecidas com a aplicação.
Você verá uma mensagem para cada migração aplicada.

# Criando modelos
Agora vamos definir seus modelos – essencialmente, o layout do banco de dados, com metadados adicionais.
Em nossa aplicação de enquete, nós iremos criar dois modelos: Question e Choice. Uma Question tem uma pergunta e uma data de publicação. Uma Choice tem dois campos: o texto da escolha e um totalizador de votos. Cada Choice é associada a uma Question.
Esses conceitos são representados por simples classes Python. Edite o arquivo `polls/models.py` de modo que fique assim:

<pre><code>from django.db import models

class Question(models.Model):
    question_text = models.CharField(max_length=200)
    pub_date = models.DateTimeField("date published")

class Choice(models.Model):
    question = models.ForeignKey(Question, on_delete=models.CASCADE)
    choice_text = models.CharField(max_length=200)
    votes = models.IntegerField(default=0)</code></pre>

Aqui, cada modelo é representado por uma classe derivada da classe `django.db.models.Model`. Cada modelo possui alguns atributos de classe, as quais por sua vez representa um campo do banco de dados no modelo.

Cada campo é representado por uma instância de uma classe Field – por exemplo, CharField para campos do tipo caractere e DateTimeField para data/hora. Isto diz ao Django qual tipo de dado cada campo contém.

O nome de cada instância Field (por exemplo `question_text` ou `pub_date`) é o nome do campo, em formato amigável para a máquina. Você irá usar este valor no seu código Python, e seu banco de dados irá usá-lo como nome de coluna.

Você pode usar um argumento opcional na primeira posição de um Field para designar um nome legível para seres humanos o qual será usado em uma série de partes introspectivas do Django, e também servirá como documentação. Se esse argumento não for fornecido, o Django utilizará o nome legível para máquina. Neste exemplo nós definimos um nome legível para humanos apenas para `Question.pub_date`. Para todos os outros campos neste modelo, o nome legível para máquina será utilizado como nome legível para humanos.

Algumas classes de Field possuem elementos obrigatórios. O CharField, por exemplo, requer que você informe a ele um `max_length` que é usado não apenas no esquema do banco de dados, mas na validação, como nós veremos em breve.

Um Field pode ter vários argumentos opcionais; neste caso, definimos o valor default de votes para 0.

Finalmente, note que uma relação foi criada, usando ForeignKey. Isso diz ao Django que cada Choice está relacionada a uma única Question. O Django oferece suporte para todos os relacionamentos comuns de um banco de dados: muitos-para-um, muitos-para-muitos e um-para-um.

Ativando modelos
Essa parte do modelo fornece ao Django muita informação. Com ela o Django é capaz de:
* Criar um esquema de banco de dados (instruções CREATE TABLE) para a aplicação.
* Criar uma API de acesso a banco de dados para acessar objetos Question e Choice.

Mas primeiro nós precisamos dizer ao nosso projeto que a aplicação polls está instalada.
Para incluir a aplicação no nosso projeto, precisamos adicionar a referência à classe de configuração da aplicação na configuração `INSTALLED_APPS`. A classe `PollsConfig` está no arquivo `polls/apps.py`, então seu caminho pontuado é `'polls.apps.PollsConfig'`. Edite o arquivo `mysite/settings.py` e adicione aquele caminho com notação de ponto a configuração `INSTALLED_APPS`. Ficará parecido como aqui:

<pre><code>INSTALLED_APPS = [
    "polls.apps.PollsConfig",
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
]</code></pre>

Agora o Django sabe que deve incluir a aplicação `polls`. Vamos rodar outro comando:

   ...\> py manage.py makemigrations polls

Você deverá ver algo similar ao seguinte:

<pre><code>
Migrations for 'polls':
  polls/migrations/0001_initial.py
    + Create model Question
    + Create model Choice</code></pre>


Ao executar `makemigrations`, você está dizendo ao Django que você fez algumas mudanças em seus modelos (neste caso, você fez novas modificações) e que você gostaria que as alterações sejam armazenadas como uma migração.
As migrações são como o Django armazena as alterações nos seus modelos (e, portanto, seu esquema de banco de dados) - eles são apenas arquivos no disco. Você pode ler a migração para seu novo modelo, se quiser; é o arquivo `polls/migrations/0001_initial.py`. Não se preocupe, você não precisa lê-los cada vez que o Django cria um, mas eles são projetados para serem editados no caso de você precisar ajustar manualmente como Django muda as coisas.
Existe um comando que vai rodar as migrações para você e gerenciar o esquema do banco de dados automaticamente - que é chamado `migrate`, e nós vamos chegar a ele em um momento - mas primeiro vamos ver qual SQL está migração vai rodar. O comando `sqlmigrate` recebe o nome da migração e o seu SQL.

    ...\> py manage.py sqlmigrate polls 0001

Agora rode o migrate novamente para criar essas tabelas dos modelos no seu banco de dados:

<pre><code>...\> py manage.py migrate

Operations to perform:
  Apply all migrations: admin, auth, contenttypes, polls, sessions
Running migrations:
  Rendering model states... DONE
  Applying polls.0001_initial... OK</code></pre>

O comando `migrate` pega todas as migrações que ainda não foram aplicadas (Django rastreia quais foram aplicadas usando uma tabela especial em seu banco de dados chamada `django_migrations`) e aplica elas no seu banco de dados - essencialmente, sincronizando as alterações feitas aos seus modelos com o esquema no banco de dados.
Migrações são muito poderosas e permitem que você altere seus modelos ao longo do tempo, à medida que desenvolve o seu projeto, sem a necessidade de remover o seu banco de dados ou tabelas e criar de novo - ele é especializado em atualizar seu banco de dados ao vivo, sem perda de dados. O seguinte guia serve para fazer alterações nos modelos:
* Mude seus modelos (em models.py).
* Rode python manage.py makemigrations para criar migrações para suas modificações
* Rode python manage.py migrate para aplicar suas modificações no banco de dados.