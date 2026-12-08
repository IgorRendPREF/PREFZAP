# Atende Mafra — Plataforma de Atendimento Digital

Plataforma de atendimento ao cidadão via WhatsApp da Prefeitura Municipal de Mafra.
Desenvolvida e mantida pelo setor de Tecnologia da Informação de Mafra.

## Como rodar em uma nova máquina

### 1. Clonar o repositório
```bash
git clone https://github.com/IgorRendPREF/PREFZAP.git
cd PREFZAP
```

### 1.1. Baixar o zapo-js na pasta `ZAPO/`
A pasta `ZAPO/` **não está neste repositório**: é o projeto
[vinikjkkj/zapo](https://github.com/vinikjkkj/zapo), usado pelo backend via
`file:../ZAPO`. Baixe-o na raiz e compile antes de instalar o backend:
```bash
git clone https://github.com/vinikjkkj/zapo.git ZAPO
```
(ou rode `node scripts/zapo-autoupdate.mjs`, que baixa a última release.)

### 2. Instalar dependências (frontend e backend)
O repositório contém os *lockfiles* (`package-lock.json`), garantindo uma árvore de
dependências idêntica.
```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 3. Banco de dados e variáveis de ambiente
O banco (`dev.db`), as sessões do WhatsApp e os arquivos `.env` **não são versionados**.
- Copie `backend/.env.example` para `backend/.env` e defina os segredos.
- Crie o banco com `npx prisma migrate deploy` e `npx prisma db seed` (em `backend/`).

### 4. Iniciar os servidores
Abra dois terminais na raiz:
```bash
# Terminal 1 (Backend)
cd backend
npm run dev

# Terminal 2 (Frontend)
cd frontend
npm run dev
```

## Backup / sincronização

O script `sync.ps1` (raiz do projeto) faz `add` + `commit` (mensagem com data/hora)
+ `push` da branch atual, para salvar o progresso no GitHub.

```powershell
.\sync.ps1                     # commit "backup: <data hora>"
.\sync.ps1 "minha mensagem"    # commit com mensagem personalizada
```
*(Se apontar erro de execução, rode antes: `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`)*
