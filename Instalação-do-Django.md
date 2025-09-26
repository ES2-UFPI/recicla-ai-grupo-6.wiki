Assumindo que python já está instalado na máquina. 
Instale o modulo pip. Mais informações em https://pip.pypa.io/en/stable/
E recomendado usar um ambiente virtual. Nesse tutorial usar-se-a o modulo venv para instanciar ambientes virtuais. Mais informacoes em https://docs.python.org/3/tutorial/venv.html
Depois que o ambiente virtual foi criado e ativado, acione o comando
`python -m pip install Django`
para instalar Django. Para verificar se o processo foi um sucesso, inicie o interpretador de python e teste o comando
<pre><code>>>> import django
>>> print(django.get_version())</code></pre>
Se algum número for impresso, o processo foi um sucesso.