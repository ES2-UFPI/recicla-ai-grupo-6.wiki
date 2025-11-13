# 1. Criando um projeto
Vamos configurar algumas configurações iniciais. Isto é, precisaremos gerar um código para iniciar um projeto Django – uma coleção de configurações para uma instância do Django, incluindo configuração do banco de dados, opções específicas do Django e configurações específicas da aplicação.

Pela linha de comando, cd para dentro de um diretório onde você gostaria de armazenar seu código e crie um novo diretório chamado `djangotutorial`. (Esse nome de diretório não importa para o Django; você pode renomeá-lo para qualquer coisa que quiser.)

    ...\> mkdir djangotutorial

Em seguida, execute o seguinte comando para inicializar um novo projeto Django:

    ...\> django-admin startproject mysite djangotutorial

Isso criará um projeto chamado `mysite` dentro do diretório `djangotutorial`.

Veja a estrutura de diretório criada com o comando `startproject`:

<pre><code>djangotutorial/
    manage.py
    mysite/
        __init__.py
        settings.py
        urls.py
        asgi.py
        wsgi.py</code></pre>

Vamos verificar se o seu projeto Django funciona. Entre no diretório `djangotutorial`, caso ainda não tenha feito isso, e execute os seguintes comandos:

    ...\> py manage.py runserver

Você verá a seguinte saída na sua linha de comando:
<pre><code>Performing system checks...

System check identified no issues (0 silenced).

You have unapplied migrations; your app may not work properly until they are applied.
Run 'python manage.py migrate' to apply them.

setembro 24, 2025 - 15:50:53
Django version 5.2, using settings 'mysite.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.


WARNING: This is a development server. Do not use it in a production setting. Use a production WSGI or ASGI server instead.
For more information on production servers see: https://docs.djangoproject.com/en/5.2/howto/deployment/</code></pre>

Agora que o servidor está funcionando, visite `http://127.0.0.1:8000/` no seu navegador web. Você verá uma página de “Congratulations!”, com um foguete decolando.

Você iniciou o servidor de desenvolvimento do Django, um servidor web leve escrito exclusivamente em Python.

# 2. Criando a aplicação de enquetes: Polls
Agora que seu ambiente – um “projeto” – está configurado, você está pronto para começar o trabalho. 

Cada aplicação que você escreve no Django consiste de um pacote Python que segue uma certa convenção. O Django vem com um utilitário que gera automaticamente a estrutura básica de diretório de uma aplicação, então você pode se concentrar apenas em escrever código em vez de ficar criando diretórios.
Para criar sua aplicação, certifique-se de que esteja no mesmo diretório que `manage.py` e digite o seguinte comando:

    ...\> py manage.py startapp polls

Isto criará um diretório `polls`, com a seguinte estrutura:
<pre><code>polls/
    __init__.py
    admin.py
    apps.py
    migrations/
        __init__.py
    models.py
    tests.py
    views.py
</code></pre>

Esta estrutura de diretório irá abrigar a aplicação de enquete.

## 2.1 Escreva sua primeira view
Hora de criar a primeira view. Abra o arquivo `polls/views.py` e ponha o seguinte código em Python dentro dele:

<pre><code>from django.http import HttpResponse

def index(request):
    return HttpResponse("Hello, world. You're at the polls index.")</code></pre>

Esta é a visão mais básica possível no Django. Para acessá-la em um navegador, precisamos mapeá-la para uma URL – e, para isso, precisamos definir uma configuração de URL, ou “URLconf” para abreviar. Essas configurações de URL são definidas dentro de cada aplicação do Django e são arquivos Python chamados `urls.py`.
Para definir um URLconf para a aplicação `polls`, crie um arquivo `polls/urls.py` com o seguinte conteúdo:

<pre><code>from django.urls import path

from . import views

urlpatterns = [
    path("", views.index, name="index"),
]</code></pre>

O próximo passo é configurar o URLconf raiz no projeto mysite para incluir o URLconf definido em `polls.urls`.
Para fazer isso, adicione um `import para django.urls.include` em `mysite/urls.py` e insira um `include()` na lista `urlpatterns`, de modo que você tenha:

<pre><code>from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("polls/", include("polls.urls")),
    path("admin/", admin.site.urls),
]</code></pre>

A função `path()` espera pelo menos dois argumentos: `route` e `view`.
A função `include()` permite referenciar outros URLconfs. Sempre que o Django encontra um `include()`, ele remove a parte da URL que correspondeu até aquele ponto e envia a string restante para o URLconf incluído para processamento adicional.
A ideia por trás do `include()` é facilitar plugar URLs. Uma vez que `polls` está em sua própria URLconf (`polls/urls.py`), ele pode ser colocado depois de “/polls/”, ou depois de “/fun_polls/”, u depois de “/content/polls/”, ou qualquer outro início de caminho, e a aplicação ainda irá funcionar
Inicie o servidor. Em seguida, acesse `http://localhost:8000/polls/` no seu navegador, e deverá ver o texto “Hello, world. You’re at the polls index.”, o qual foi definido na view “index”.