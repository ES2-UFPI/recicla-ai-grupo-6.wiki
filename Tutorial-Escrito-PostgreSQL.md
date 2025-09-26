## Introdução

Para nossa aplicação, utilizamos **PostgreSQL**, um sistema de banco de dados relacional robusto, confiável e amplamente adotado no mercado. 

Como a aplicação trabalha extensivamente com mapas, é fundamental o suporte a dados geográficos. Para isso, implementamos o projeto com **PostGIS**, uma extensão do PostgreSQL que adiciona suporte completo a dados espaciais. Com ele, podemos:
- Armazenar coordenadas, pontos, linhas e polígonos
- Realizar consultas espaciais diretamente no banco
- Calcular distâncias entre pontos
- Verificar quais pontos estão dentro de áreas específicas
- Executar análises geográficas complexas

## Objetivos do Tutorial

- **Instalação** do PostgreSQL e habilitação do PostGIS
- **Exemplo prático**, incluindo:
  - **Criação e configuração** do banco de dados e da tabela
  - **Inserção de dados** via SQL e Python
  - **Consultas básicas e espaciais** para análise de dados geográficos

---

## 1. Instalação do PostgreSQL e PostGIS

### Passo a Passo

1. **Baixar PostgreSQL**: Acesse [postgresql.org/download](https://www.postgresql.org/download/)
2. **Configurar usuário**: Durante a instalação, defina usuário e senha (ex.: `postgres` / `root`)
3. **Instalar PostGIS**:
   - Abra o **Application Stack Builder** (instalado junto com PostgreSQL)
   - Selecione a versão instalada do PostgreSQL
   - Navegue até **Spatial Extensions**
   - Marque **PostGIS** e prossiga com a instalação

### ⚠️ Importante
Após a instalação, é necessário ativar a extensão PostGIS no banco de dados antes do uso:

```sql
CREATE EXTENSION postgis;
```

---

## 2. Criação do Banco de Dados e Tabela

### Criar Banco de Dados

No vídeo, o banco de dados foi criado usando a interface visual do pgAdmin 4:
1. No painel Databases, clique com o botão direito e então em Create Database
2. Defina o nome do banco (por exemplo, geografia)
3. Clique em Save

### Estrutura da Tabela

```sql
CREATE TABLE capitais (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    geom GEOMETRY(Point, 4326) 
);
```

### Explicação dos Campos

- **`id SERIAL PRIMARY KEY`**: Identificador único automático
- **`nome VARCHAR(100)`**: Nome da cidade (até 100 caracteres)
- **`geom GEOMETRY(Point, 4326)`**: Coluna para pontos geográficos

### O que é SRID 4326?

O **4326** é o identificador do sistema de referência espacial **WGS84** (World Geodetic System 1984), o padrão mundial para coordenadas geográficas usado pelo GPS e pela maioria dos sistemas de mapeamento.

---

## 3. Inserção de Dados via SQL

### Inserindo Capitais do Nordeste
Neste exemplo, inicialmente vamos inserir todas as capitais exceto Natal, que vai ser inserida com o script Python.

```sql
INSERT INTO capitais (nome, geom) VALUES
('São Luís', ST_SetSRID(ST_MakePoint(-44.2969, -2.5307), 4326)),
('Teresina', ST_SetSRID(ST_MakePoint(-42.8016, -5.0892), 4326)),
('Fortaleza', ST_SetSRID(ST_MakePoint(-38.5267, -3.7172), 4326)),
('João Pessoa', ST_SetSRID(ST_MakePoint(-34.8550, -7.1153), 4326)),
('Recife', ST_SetSRID(ST_MakePoint(-34.8813, -8.0539), 4326)),
('Maceió', ST_SetSRID(ST_MakePoint(-35.7350, -9.6658), 4326)),
('Aracaju', ST_SetSRID(ST_MakePoint(-37.0731, -10.9472), 4326)),
('Salvador', ST_SetSRID(ST_MakePoint(-38.5016, -12.9777), 4326));
```

### Funções PostGIS Utilizadas

- **`ST_MakePoint(longitude, latitude)`**: Cria um ponto geográfico
- **`ST_SetSRID(geometry, srid)`**: Define o sistema de referência espacial

---

## 4. Integração com Python

### Configuração de Conexão

```python
import psycopg2

DB_NAME = "capitais"
DB_USER = "postgres"
DB_PASS = "root"
DB_HOST = "localhost"
DB_PORT = "5432"
}
```

### Script Principal

```python
def inserir_cidade(cur, nome, longitude, latitude):
    cur.execute(
        "INSERT INTO cidades (nome, geom) VALUES (%s, ST_SetSRID(ST_MakePoint(%s, %s), 4326));",
        (nome, longitude, latitude)
    )
    print(f"Cidade {nome} inserida com sucesso!")

def recuperar_cidades(cur):
    print("\n--- Todas as cidades ---")
    cur.execute("SELECT nome, ST_AsText(geom) FROM cidades;")
    for row in cur.fetchall():
        print(f"Cidade: {row[0]}, Coordenadas: {row[1]}")

def main():
    conn = None
    try:
        # Conectar ao banco de dados
        conn = psycopg2.connect(
            dbname=DB_NAME,
            user=DB_USER,
            password=DB_PASS,
            host=DB_HOST,
            port=DB_PORT
        )
        print("Conexão com o PostgreSQL bem-sucedida!")

        cur = conn.cursor()

        # Inserir cidade
        inserir_cidade(cur, "Natal", -35.2083, -5.7945)
        conn.commit()

        # Recuperar cidades
        recuperar_cidades(cur)

        cur.close()

    except Exception as e:
        print(f"Ocorreu um erro: {e}")
    finally:
        if conn is not None:
            conn.close()
            print("\nConexão com o PostgreSQL fechada.")

if __name__ == "__main__":
    main()
```

> **Nota**: Este é um script de exemplo. No projeto final, a integração será feita através do Django ORM com suporte ao PostGIS.

---

## 5. Consultas e Visualização

### Consulta Simples - Formato GeoJSON

```sql
SELECT nome, ST_AsGeoJSON(geom) as coordenadas_json 
FROM capitais;
```

**Retorno**: Dados em formato JSON, ideais para integração com mapas web como Leaflet ou Google Maps.

### Consulta Espacial - Cálculo de Distâncias

```sql
SELECT 
    nome, 
    ROUND(
        ST_Distance(
            geom::geography, 
            (SELECT geom FROM capitais WHERE nome = 'Teresina')::geography
        )
    ) AS geom
FROM capitais
WHERE nome <> 'Teresina'
ORDER BY geom ASC;
```

**Retorno**: Retorna as cidades em ordem crescente de distância à Teresina, da mais próxima às mais distantes.

---

## Recursos Adicionais

- [Documentação PostGIS](https://postgis.net/documentation/)
- [Tutorial Django GIS](https://docs.djangoproject.com/en/stable/ref/contrib/gis/)
- [Documentation Leaflet.js](https://leafletjs.com/reference.html)