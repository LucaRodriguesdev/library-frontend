# 🖥️ LibraryAPI — Front-end
 
Interface web para gerenciamento da [LibraryAPI](https://github.com/seu-usuario/libraryapi), desenvolvida do zero por mim de forma independente.
 
---
 
## 🚀 Deploy
 
- **Front-end:** [GitHub Pages](https://seu-usuario.github.io/libraryapi-frontend)
- **API:** `https://libraryapi-production-d42e.up.railway.app`
 
---
 
## 🛠️ Tecnologias
 
| Tecnologia | Uso |
|---|---|
| HTML5 | Estrutura da página |
| CSS3 | Estilização com variáveis CSS e dark theme |
| JavaScript (vanilla) | Lógica, requisições e interatividade |
| Google Fonts | Tipografia (Cormorant Garamond + DM Sans) |
| GitHub Pages | Hospedagem estática |
 
Sem frameworks. Sem dependências. HTML, CSS e JS puro.
 
---
 
## ✨ Funcionalidades
 
- Autenticação OAuth2 com a API (client credentials)
- Listagem paginada de autores e livros
- Cadastro, edição e exclusão de autores e livros
- Busca com filtros (nome, nacionalidade, título, ISBN, gênero, ano)
- Feedback visual com toasts de sucesso e erro
- Autocomplete de autor no formulário de livro
- Interface totalmente responsiva
- Tema escuro
 
---
 
## 🔐 Autenticação
 
O front-end obtém um token JWT via OAuth2 (`client_credentials`) direto na API:
 
```
POST /oauth2/token
Authorization: Basic <base64(client:secret)>
grant_type=client_credentials
```
 
O token é salvo no `localStorage` e enviado em todas as requisições no header `Authorization: Bearer <token>`.
 
---
 
## 📁 Estrutura
 
```
/
└── index.html   → aplicação completa em arquivo único
```
 
---
 
## ⚙️ Como rodar localmente
 
Basta abrir o `index.html` no navegador, ou servir com qualquer servidor estático:
 
```bash
# Com Python
python -m http.server 3000
 
# Com Node.js (npx)
npx serve .
```
 
Acesse `http://localhost:3000`.
 
> Por padrão a URL da API já vem configurada. Você pode alterá-la clicando em **⚙ Configurações** na interface.
 
---
 
## 📸 Preview
 
> Interface com tema escuro, tabelas paginadas e modais para cadastro/edição de autores e livros.
 
---
 
## 🔗 Repositório da API
 
O back-end está em: [github.com/seu-usuario/libraryapi](https://github.com/seu-usuario/libraryapi)
 
---
 
## 📄 Licença
 
Projeto pessoal de estudo. Livre para uso e referência
