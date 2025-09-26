# Tutorial Frontend: Desenvolvendo com React e TypeScript

## Introdução

O objetivo deste documento é fornecer o conhecimento básico e necessário para que você possa preparar seu ambiente de trabalho e começar a desenvolver as interfaces da nossa aplicação.

Nossa interface é responsável pela interação direta com os usuários (cidadãos, catadores e cooperativas) e é construída utilizando as seguintes tecnologias principais:

* **Linguagem:** [**TypeScript**](https://www.typescriptlang.org/) (um superset do JavaScript que adiciona tipagem estática)
* **Biblioteca de UI:** [**React.js**](https://react.dev/) (para construir interfaces de usuário baseadas em componentes)
* **Comunicação:** Chamadas para a API REST do backend via HTTPS.

Este guia foi feito para ser seguido passo a passo. Vamos começar!

---

## 1. Preparação do Ambiente de Trabalho


### 1.1. Node.js e NPM

O `Node.js` é o ambiente que nos permite executar JavaScript/TypeScript fora do navegador, e o `NPM` é o gerenciador de pacotes que usamos para instalar bibliotecas como o React.

1.  **Instalação:** Baixe e instale a versão **LTS (Long-Term Support)** do site oficial: [https://nodejs.org/](https://nodejs.org/).
2.  **Verificação:** Após a instalação, abra seu terminal (Prompt de Comando/PowerShell/Terminal) e verifique as versões com os seguintes comandos:
    ```bash
    node -v
    npm -v
    ```
    Se ambos mostrarem um número de versão, a instalação foi um sucesso.

### 1.2. Visual Studio Code (VS Code)

Recomendamos o VS Code como editor de código padrão para o projeto.

1.  **Instalação:** Baixe e instale em: [https://code.visualstudio.com/](https://code.visualstudio.com/).
2.  **Extensões Essenciais:** Dentro do VS Code, vá para a aba de Extensões e instale as seguintes:
    * `ESLint`: Para encontrar e corrigir problemas no código.
    * `Prettier - Code formatter`: Para manter o código sempre bem formatado e padronizado.
    * `Material Icon Theme`: Para melhorar a visualização dos tipos de arquivo.

### 1.3. Criando o Projeto React

Com as ferramentas instaladas, vamos criar a estrutura base do nosso projeto.

1.  **Navegue até sua pasta de projetos** no terminal. Se não tiver uma, pode criar:
    ```bash
    cd Documents
    mkdir Projetos
    cd Projetos
    ```
2.  **Execute o comando de criação do projeto:**
    ```bash
    npx create-react-app nome-do-projeto --template typescript
    ```
    *Isso pode demorar alguns minutos.*
3.  **Entre na pasta do projeto e inicie:**
    ```bash
    cd nome-do-projeto
    npm start
    ```
    Seu navegador deve abrir em `http://localhost:3000` com a página padrão do React. Se isso aconteceu, seu ambiente está pronto!

---

## 2. Exemplos Práticos (How-To)

Agora que o ambiente está configurado, vamos aprender os conceitos básicos do React construindo três exemplos, passo a passo.

### 2.1. Exemplo 1: Conceitos Fundamentais (O Contador)

Nosso primeiro exemplo ensina o conceito mais importante do React: o **Estado (`useState`)**, que é a memória de um componente.

* **Objetivo:** Criar um botão que, ao ser clicado, incrementa um número na tela.
* **Crie o arquivo:** `src/components/Contador.tsx`.

* **Código Completo (`Contador.tsx`):**
    ```tsx
    import React, { useState } from 'react';

    const Contador = () => {
      const [contagem, setContagem] = useState(0);

      const incrementar = () => {
        setContagem(contagem + 1);
      };

      return (
        <div>
          <h2>Contador Funcional</h2>
          <p>Valor atual: {contagem}</p>
          <button onClick={incrementar}>Incrementar +</button>
        </div>
      );
    };

    export default Contador;
    ```

* **Explicação:**
    * `useState(0)`: Cria uma "variável de estado" chamada `contagem` com o valor inicial `0`. Ele também nos dá a função `setContagem` para atualizar esse valor.
    * `{contagem}`: No JSX, usamos chaves para exibir o valor de uma variável JavaScript.
    * `onClick={incrementar}`: Conectamos o evento de clique do botão à nossa função `incrementar`, que chama `setContagem` para atualizar o estado e fazer o React redesenhar a tela.

* **Como Usar (em `App.tsx`):**
    ```tsx
    import React from 'react';
    import './App.css';
    import Contador from './components/Contador';

    function App() {
      return (
        <div className="App">
          <header className="App-header">
            <Contador />
          </header>
        </div>
      );
    }

    export default App;
    ```

### 2.2. Exemplo 2: Comunicação com Servidor (A Lista de Nomes)

Este exemplo cobre como buscar dados de uma API externa, um requisito essencial.

* **Objetivo:** Buscar uma lista de usuários de uma API de testes e exibi-la na tela, mostrando uma mensagem de "Carregando..." enquanto os dados não chegam.
* **Crie o arquivo:** `src/components/ListaDeNomes.tsx`.

* **Código Completo (`ListaDeNomes.tsx`):**
    ```tsx
    import React, { useEffect, useState } from 'react';

    interface User {
      id: number;
      name: string;
    }

    const ListaDeNomes = () => {
      const [users, setUsers] = useState<User[]>([]);
      const [loading, setLoading] = useState<boolean>(true);

      useEffect(() => {
        const fetchUsers = async () => {
          try {
            const response = await fetch('[https://jsonplaceholder.typicode.com/users](https://jsonplaceholder.typicode.com/users)');
            const data = await response.json();
            setUsers(data);
          } catch (error) {
            console.error("Erro ao buscar dados:", error);
          } finally {
            setLoading(false);
          }
        };

        fetchUsers();
      }, []);

      if (loading) {
        return <p>Carregando...</p>;
      }

      return (
        <div>
          <h2>Lista de Usuários da API</h2>
          <ul>
            {users.map(user => (
              <li key={user.id}>{user.name}</li>
            ))}
          </ul>
        </div>
      );
    };

    export default ListaDeNomes;
    ```
* **Explicação:**
    * `useEffect(() => { ... }, [])`: Este Hook executa o código dentro dele apenas uma vez, quando o componente é montado. É o local ideal para chamadas de API.
    * `useState<boolean>(true)`: Criamos um estado `loading` para controlar a exibição da mensagem "Carregando...". Ele começa como `true` e se torna `false` quando a busca de dados termina.
    * `fetch(...)`: É a função do navegador que usamos para fazer a requisição à API.
    * `if (loading)`: No JSX, fazemos uma renderização condicional para exibir a mensagem de carregamento.
    * **Persistência de Servidor:** Este exemplo demonstra a persistência de servidor. Os dados estão persistidos no servidor do JSONPlaceholder, e nós apenas os "resgatamos".

### 2.3. Exemplo 3: Tecnologia Específica (O Mapa Simples)

Este exemplo mostra como integrar uma biblioteca de terceiros para uma funcionalidade chave do nosso projeto: mapas.

* **Objetivo:** Renderizar um mapa interativo com marcadores (pinos) em posições fixas.
* **Instalação (no terminal):**
    ```bash
    npm install react-leaflet leaflet
    npm install -D @types/leaflet
    ```
* **Crie o arquivo:** `src/components/MapaSimples.tsx`.

* **Código Completo (`MapaSimples.tsx`):**
    ```tsx
    import React from 'react';
    import { MapContainer, TileLayer, Marker, Popup } from 'react-leaflet';
    import { LatLngExpression } from 'leaflet';

    const MapaSimples = () => {
      const posicaoInicial: LatLngExpression = [-5.08921, -42.8016]; // Teresina, PI

      const pontosFixos = [
        { id: 1, nome: "Ponto A (Ponte Estaiada)", pos: [-5.055, -42.801] as LatLngExpression },
        { id: 2, nome: "Ponto B (Parque da Cidadania)", pos: [-5.093, -42.810] as LatLngExpression },
      ];

      return (
        <MapContainer center={posicaoInicial} zoom={13} style={{ height: '500px', width: '800px' }}>
          <TileLayer
            url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
            attribution='&copy; <a href="[https://www.openstreetmap.org/copyright](https://www.openstreetmap.org/copyright)">OpenStreetMap</a>'
          />
          {pontosFixos.map(ponto => (
            <Marker key={ponto.id} position={ponto.pos}>
              <Popup>{ponto.nome}</Popup>
            </Marker>
          ))}
        </MapContainer>
      );
    };

    export default MapaSimples;
    ```

* **Como Usar (em `App.tsx`):** Não se esqueça de importar o CSS!
    ```tsx
    import React from 'react';
    import './App.css';
    import 'leaflet/dist/leaflet.css'; // Importação do CSS do Mapa
    import MapaSimples from './components/MapaSimples';

    function App() {
      return (
        <div className="App">
          <MapaSimples />
        </div>
      );
    }

    export default App;
    ```

### 2.4. Exemplo 4: Persistência Local (`localStorage`)

A persistência local serve para guardar pequenas informações no navegador do próprio usuário.

* **Objetivo:** Entender como salvar e ler dados do `localStorage`.
* **Como funciona:** O `localStorage` guarda pares de chave-valor. Os dados ficam salvos mesmo que o usuário feche e abra o navegador.
* **Código de Exemplo:**
    ```javascript
    // Para salvar um item
    localStorage.setItem('nomeUsuario', 'Bernardo');

    // Para ler o item de volta
    const usuarioSalvo = localStorage.getItem('nomeUsuario');
    console.log(usuarioSalvo); // Irá imprimir "Bernardo"

    // Para remover o item
    localStorage.removeItem('nomeUsuario');
    ```
* **Caso de Uso no Projeto:** Podemos usar isso para salvar um token de autenticação após o login ou para lembrar de uma preferência do usuário, como o tema (claro/escuro).

---

* **Documentação do React:** [https://react.dev/](https://react.dev/)
* **Documentação do TypeScript:** [https://www.typescriptlang.org/](https://www.typescriptlang.org/)
* **Documentação do React-Leaflet:** [https://react-leaflet.js.org/](https://react-leaflet.js.org/)

