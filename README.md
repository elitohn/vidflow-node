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