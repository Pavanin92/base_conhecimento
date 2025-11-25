# 📖 Base de Conhecimento de Tecnologias

Este é um projeto de uma página web que funciona como uma base de conhecimento para diversas tecnologias de programação, frameworks e ferramentas. Ele exibe as informações em formato de cartões e permite que o usuário realize buscas para filtrar o conteúdo.

## ✨ Funcionalidades

- **Listagem Dinâmica:** Exibe uma lista de tecnologias a partir de uma fonte de dados (`data.json`).
- **Visualização em Cartões:** Cada tecnologia é apresentada em um cartão contendo:
  - Nome
  - Ano de criação
  - Descrição
  - Link para a documentação oficial ou página de referência.
- **Busca Inteligente:** Permite ao usuário buscar por termos específicos. A busca filtra os cartões com base no nome, descrição ou tags associadas a cada tecnologia.

## ⚙️ Modo de Operação

O projeto é construído com tecnologias web fundamentais:

1.  **`index.html`**: Estrutura principal da página. Contém o cabeçalho com o campo de busca e o contêiner onde os cartões de tecnologia serão inseridos.
2.  **`style.css`**: (Não fornecido, mas referenciado) Arquivo responsável pela estilização visual da página, incluindo o layout dos cartões, cores, fontes e responsividade.
3.  **`data.json`**: Arquivo que atua como um banco de dados simples. Ele armazena um array de objetos, onde cada objeto representa uma tecnologia com seus respectivos dados (nome, descrição, data de criação, link e tags).
4.  **`script.js`**: (Não fornecido, mas referenciado) O cérebro da aplicação. Este script é responsável por:
    - Ler os dados do arquivo `data.json` usando a API `fetch`.
    - Gerar dinamicamente o HTML para cada cartão de tecnologia e inseri-lo no DOM.
    - Implementar a lógica da funcionalidade de busca, que é acionada pelo clique no botão "Buscar" ou pela digitação no campo de busca.

Ao carregar a página, o `script.js` busca os dados, monta os cartões e os exibe. Ao realizar uma busca, o mesmo script filtra os dados com base na entrada do usuário e atualiza a exibição para mostrar apenas os resultados correspondentes.

## 🛠️ Tecnologias Utilizadas

- **HTML5**
- **CSS3**
- **JavaScript (ES6+)**
- **JSON**

## 🚀 Como Executar

Por se tratar de um projeto frontend estático, você pode simplesmente abrir o arquivo `index.html` em seu navegador de preferência.

> **Nota:** Dependendo do navegador, a requisição `fetch()` para um arquivo local (`data.json`) pode ser bloqueada por políticas de segurança (CORS). A maneira mais recomendada de executar o projeto é utilizando um servidor web local. Uma forma simples de fazer isso é usando a extensão **Live Server** no Visual Studio Code. Com a extensão instalada, basta clicar com o botão direito no arquivo `index.html` e selecionar "Open with Live Server".

