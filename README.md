<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=175&color=0:0F172A,55:164E63,100:0891B2&text=VidFlow&fontColor=FFFFFF&fontSize=34&fontAlignY=38&desc=V%C3%ADdeos%2C%20Vite%20e%20Axios&descAlignY=61&descSize=15" alt="Capa do projeto VidFlow" width="100%" />

![Tecnologia](https://img.shields.io/badge/JavaScript-0F172A?style=flat-square) ![Idioma](https://img.shields.io/badge/documentação-pt--BR-0891B2?style=flat-square) ![Tipo](https://img.shields.io/badge/projeto-de%20estudo-334155?style=flat-square)

</div>

# VidFlow

Catálogo de vídeos com interface web, busca textual e filtros por categoria. Desenvolvido com **JavaScript, Vite, Axios e JSON Server**.

## Funcionalidades
- Carregamento assíncrono de vídeos via requisição HTTP
- Exibição dinâmica de cards com vídeos incorporados
- Busca pelo título
- Filtro por categoria
- Tratamento de falhas no carregamento

Em desenvolvimento, os dados são servidos por `http://localhost:3000/videos`; no build de produção, o código consulta uma fonte JSON externa.

## Tecnologias
HTML5, CSS3, JavaScript ES Modules, Vite, Axios, JSON Server e ESLint.

## Como executar

Requer Node.js e npm.

```bash
git clone https://github.com/elitohn/vidflow-node.git
cd vidflow-node
npm install
```

Em um terminal, inicie a API local:

```bash
npm run api-local
```

Em outro terminal, execute o frontend:

```bash
npm run dev
```

Abra o endereço informado pelo Vite.

## Scripts disponíveis
- `npm run dev`: servidor de desenvolvimento
- `npm run api-local`: JSON Server com `backend/videos.json`
- `npm run build`: build de produção
- `npm run preview`: visualização do build
- `npm run lint`: análise estática

## Organização
- `script.js`: busca, renderização e filtros
- `backend/videos.json`: dados locais
- `css/`: estilos
- `img/`: recursos visuais

## Observação técnica
Há uma possível falha na interpolação do atributo `src` da imagem do canal em `script.js`; vale corrigir e validar a renderização. O projeto é educacional e não possui backend persistente próprio.

Desenvolvido por **Wellyton Huan**.