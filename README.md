# 🛡️ Missão Escudo Digital — Programa Libertar · PCRS

Simulador interativo de proteção digital para crianças e adolescentes.

---

## 🚀 Como publicar (passo a passo)

### Pré-requisitos
- Conta gratuita no [GitHub](https://github.com)
- Conta gratuita no [Vercel](https://vercel.com)
- Conta gratuita no [Supabase](https://supabase.com)

---

### 1. Criar as tabelas no Supabase

1. Acesse seu projeto no Supabase
2. Menu lateral → **SQL Editor** → **New Query**
3. Cole o conteúdo do arquivo `supabase_setup.sql`
4. Clique em **Run**

---

### 2. Subir o projeto no GitHub

**Opção A — Pelo site (mais fácil):**
1. Acesse [github.com/new](https://github.com/new)
2. Nome do repositório: `escudo-digital`
3. Clique em **Create repository**
4. Clique em **uploading an existing file**
5. Arraste todos os arquivos desta pasta e clique em **Commit changes**

**Opção B — Pelo terminal:**
```bash
cd escudo-digital
git init
git add .
git commit -m "Missão Escudo Digital v2"
git remote add origin https://github.com/SEU_USUARIO/escudo-digital.git
git push -u origin main
```

---

### 3. Publicar no Vercel

1. Acesse [vercel.com](https://vercel.com) e faça login com GitHub
2. Clique em **Add New Project**
3. Selecione o repositório `escudo-digital`
4. Clique em **Deploy**
5. Aguarde ~1 minuto — seu app estará em `https://escudo-digital.vercel.app`

> **Nota:** O Vercel detecta automaticamente que é um projeto Vite e configura tudo sozinho.

---

### 4. Testar

- Acesse a URL gerada pelo Vercel no celular
- Faça uma missão completa
- Abra o **Painel do Instrutor** (PIN: 1818)
- Verifique se aparece **● Supabase** em verde — dados sincronizando!

---

## 📁 Estrutura do projeto

```
escudo-digital/
├── index.html          ← entrada do app
├── vite.config.js      ← configuração do Vite
├── package.json        ← dependências
├── vercel.json         ← configuração do deploy
├── public/
│   └── favicon.svg     ← ícone do app
└── src/
    ├── main.jsx        ← ponto de entrada React
    ├── index.css       ← estilos globais
    └── App.jsx         ← app completo
```

---

## 🔧 Rodar localmente (opcional)

```bash
cd escudo-digital
npm install
npm run dev
```

Acesse: `http://localhost:5173`

---

## 📞 Suporte

Desenvolvido pela Polícia Civil do RS — Inspetor Rafael Terra  
Denúncias: **181**
