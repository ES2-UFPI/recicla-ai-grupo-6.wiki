![recicla_ai](https://github.com/user-attachments/assets/0709fd0f-4a7a-4e39-99e9-790428c04e2d)

O ReciclaAi é um aplicativo que busca melhorar o meio ambiente ao aproximar diferentes atores sociais para facilitar o processo de reciclagem. Através de uma interface limpa e de recompensas diversas, os três principais pilares da reciclagem, produtores, coletores e cooperativas de reciclagem conseguem achar nesse aplicativo um sistema que atende a suas necessidades.
# Equipe
[Rafael Vaz](https://github.com/rafaelvzr)

[Bernardo Cavalcante](https://github.com/Bernardoc14)

[Alex Nunes](https://github.com/AlexSoaresNunes98)

[Francisco Rafael](https://github.com/rafaell-mns)

# Tutorial de instalação

## Bibliotecas python
Uma versão online do projeto está disponível em https://front-end-itsk.onrender.com/. Se você optar por rodar localmente, o que involve instalação de bibliotecas adicionais, siga o tutorial abaixo.

Você deve primeiramente iniciar um ambiente virtual em python. Em seguida, baixe as bibliotecas

<pre><code>asgiref==3.10.0
certifi==2025.11.12
charset-normalizer==3.4.4
Django==5.2.7
django-cors-headers==4.9.0
djangorestframework==3.16.1
djangorestframework_simplejwt==5.5.1
idna==3.11
psycopg==3.2.10
psycopg-binary==3.2.10
PyJWT==2.10.1
requests==2.32.5
sqlparse==0.5.3
tzdata==2025.2
urllib3==2.5.0</code></pre>

no ambiente virtual.

## Instalação e configuração do banco de dados
Logo em seguida, você precisará baixar um servidor local do banco de dados [PostgreeSQL](https://www.postgresql.org/). Configure o banco de dados, selecionando o servidor como host local, escolha uma porta, um nome de usuário e a senha para este usuário.

## Instalação das bibliotecas de geolocalização

### Instalar as bibliotecas nativas
Opção A — OSGeo4W (recomendado)

Baixe o instalador OSGeo4W 64-bit (Advanced Install).

Selecione os pacotes:

<pre><code>gdal
geos
proj</code></pre>

Confirme o diretório de instalação, geralmente:

    C:\OSGeo4W

Opção B — QGIS (alternativa prática)

Instale o QGIS 64-bit.
As bibliotecas ficam em algo como:

    C:\Program Files\QGIS <versão>\bin

### Configurar as variáveis de ambiente
Via GUI (painel do Windows)

Adicionar:

PATH:

    C:\OSGeo4W\bin


GDAL_DATA:

    C:\OSGeo4W\share\gdal


PROJ_LIB:

    C:\OSGeo4W\share\proj



### Ajustar settings.py

Primeiro, abra a pasta:

    C:\OSGeo4W\bin


Procure arquivos como:

<pre><code>gdal308.dll
gdal309.dll
gdal310.dll
geos_c.dll</pre></code>


Então, configure:

<pre><code>import os

GDAL_LIBRARY_PATH = r"C:\OSGeo4W\bin\gdal309.dll"  # coloque o nome exato da DLL
GEOS_LIBRARY_PATH = r"C:\OSGeo4W\bin\geos_c.dll"

INSTALLED_APPS = [
    "django.contrib.gis",
    # ...
]

DATABASES = {
    "default": {
        "ENGINE": "django.contrib.gis.db.backends.postgis",
        "NAME": "seubanco",
        "USER": "postgres",
        "PASSWORD": "sua_senha",
        "HOST": "localhost",
        "PORT": "5432",
    }
}</pre></code>

Você deverá escrever suas credenciais escolhidas quando configurou o banco de dados nessa última parte.

## Criando a tabela no BD
Abra o terminal psql e rode o comando 

    CREATE DATABASE recicla_ai;

para criar a tabela no banco de dados.


## Frontend
Instale o [Node.js](https://nodejs.org). Rode os comandos

<pre><code>npm install
npm run build</pre></code>

para produzir os arquivos do react a serem usados pelo backend do django.


## Executando o projeto
Em seu ambiente virtual, vá até a pasta `backend/src` (aonde o arquivo manage.py reside) e rode os comandos:
<pre><code>python manage.py migrate
python manage.py runmigrations
python manage.py runserver</pre></code>

Agora abra o host local no seu navegador web e aplicação deve estar rodando corretamente.


