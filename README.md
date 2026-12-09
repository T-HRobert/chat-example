# chat-example

Repositório com dois projetos independentes na raiz:

```
chat-example/
├── app/       # frontend (React + TypeScript + Vite)
└── server/    # backend (a ser criado)
```

Cada projeto tem seu próprio `package.json`, `package-lock.json`, `node_modules` e porta de execução. Por isso, rodar o app e o server ao mesmo tempo não interfere um no outro.

## App (frontend)

```powershell
cd app
npm install
npm run dev
```

- Dev server: `http://localhost:5173`
- Build: `npm run build`
- Preview do build: `npm run preview`
- Lint: `npm run lint`

## Server (backend)

Ainda não existe código de servidor neste repositório. Quando for criado, ele deve ficar em `server/` com seu próprio `package.json` e rodar em uma porta diferente da usada pelo app (por exemplo, `3000`). Não compartilhe `node_modules` nem variáveis de ambiente entre `app/` e `server/`.

## Estrutura do app

```
app/
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
└── vite.config.ts
```
