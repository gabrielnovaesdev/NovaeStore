<div align="center">

<img src=".github/readme/banner.svg" alt="NovaeStore: seu próximo nível começa aqui" width="100%">

<br>

<p>Loja de jogos e produtos digitais com <b>checkout via Pix</b>, pagamento acompanhado em tempo real e back-end serverless no Supabase.</p>

<a href="https://gabrielnovaesdev.github.io/NovaeStore/"><img src="https://img.shields.io/badge/ver_ao_vivo-gabrielnovaesdev.github.io/NovaeStore-7c5cff?style=for-the-badge&labelColor=0b0b0c" alt="Ver o site ao vivo"></a>

<img src="https://img.shields.io/badge/React-1a1a1c?style=for-the-badge&logo=react&logoColor=7c5cff" alt="React">
<img src="https://img.shields.io/badge/TypeScript-1a1a1c?style=for-the-badge&logo=typescript&logoColor=7c5cff" alt="TypeScript">
<img src="https://img.shields.io/badge/Vite-1a1a1c?style=for-the-badge&logo=vite&logoColor=7c5cff" alt="Vite">
<img src="https://img.shields.io/badge/Supabase-1a1a1c?style=for-the-badge&logo=supabase&logoColor=7c5cff" alt="Supabase">
<img src="https://img.shields.io/badge/Pix-PushinPay-1a1a1c?style=for-the-badge&labelColor=0b0b0c&logo=pix&logoColor=7c5cff" alt="Pix PushinPay">

<br>

<sub>

**[Sobre o Projeto](#-sobre-o-projeto)** &nbsp;·&nbsp; **[Funcionalidades](#-funcionalidades)** &nbsp;·&nbsp; **[Tecnologias Utilizadas](#-tecnologias-utilizadas)** &nbsp;·&nbsp; **[Como Rodar Localmente](#-como-rodar-localmente)** &nbsp;·&nbsp; **[Estrutura do Projeto](#-estrutura-do-projeto)** &nbsp;·&nbsp; **[Contribuindo](#-contribuindo)**

</sub>

</div>

<br>

<a href="https://gabrielnovaesdev.github.io/NovaeStore/"><img src=".github/readme/preview.webp" alt="Página inicial da NovaeStore: Seu próximo nível começa aqui" width="100%"></a>

<br>

## ◆ Sobre o Projeto

O **NovaeStore** é uma loja virtual (landing page + checkout) construída em **React + TypeScript**, com backend serverless em **Supabase**. O fluxo de compra inclui geração de pagamento via **Pix** (PushinPay), acompanhamento do status do pagamento em tempo real e consulta de entrega.

## ◆ Funcionalidades

- Landing page completa (Hero, Benefícios, Como Funciona, Depoimentos, FAQ)
- Vitrine de produtos com grid, cards e carrinho lateral (Cart Drawer)
- Notificações de carrinho (Cart Toast) e botão flutuante de carrinho
- Alternância de tema claro/escuro (Theme Toggle)
- Animações e efeitos visuais (fundo com partículas, spotlight, marquee de tecnologias)
- Skeleton loading para melhor percepção de carregamento
- Checkout com geração de pagamento Pix (PushinPay) integrado ao backend
- Polling automático de status do pagamento
- Consulta de status de entrega
- Webhook para confirmação de pagamento em tempo real protegido contra fraudes (Timing-Safe Authentication)
- Banco de dados com migrations (produtos, pedidos, eventos de pagamento) e RLS restritivo

## ◆ Tecnologias Utilizadas

| Camada | Tecnologia |
|---|---|
| Frontend | React + TypeScript + JavaScript + CSS3 + Vite |
| Backend | Supabase (Edge Functions + Postgres) |
| Banco de Dados | SQL (migrations no Supabase) |
| Pagamentos | PushinPay (Pix) |
| Build | npm / Bun |

## ◆ Ferramentas de Desenvolvimento

- **VS Code** — desenvolvimento e edição do projeto
- **Supabase** — backend, banco de dados e Edge Functions
- **Git & GitHub** — versionamento e hospedagem do código

## ◆ Como Rodar Localmente

### Pré-requisitos

- [Node.js](https://nodejs.org/) instalado (versão LTS recomendada)
- [Supabase CLI](https://supabase.com/docs/guides/cli) instalado e logado na sua conta

### Passo a passo

**1. Clone o repositório**
```bash
git clone https://github.com/gabrielnovaesdev/NovaeStore.git
cd NovaeStore
```

**2. Instale as dependências do Frontend**
```bash
npm install
```

**3. Configure o Backend (Supabase)**
Vincule o projeto ao seu Supabase e aplique as migrations de banco de dados:
```bash
npx supabase link --project-ref seu-project-id
npx supabase db push
```

**4. Suba as Edge Functions para o seu Supabase**
```bash
npx supabase functions deploy
```
*Não esqueça de configurar as variáveis (Secrets) do Supabase: `PUSHINPAY_TOKEN`, `PUSHINPAY_WEBHOOK_HEADER_NAME`, e `PUSHINPAY_WEBHOOK_SECRET` no painel da nuvem.*

**5. Configure as variáveis de ambiente do Frontend**
Copie o arquivo de exemplo e preencha com as chaves públicas (Anon Key e URL) do seu projeto Supabase:
```bash
cp .env.example .env.local
```

**6. Rode a aplicação Frontend**
```bash
npm run dev
```

A aplicação estará disponível em `http://localhost:5173`.

### Build de produção

```bash
npm run build
```

Os arquivos otimizados serão gerados na pasta `dist/`.

## ◆ Estrutura do Projeto

```
NovaeStore/
├── public/               # Arquivos estáticos públicos
├── src/
│   ├── assets/           # Imagens e arquivos usados no código
│   ├── components/       # Componentes da interface
│   │   ├── skeletons/        # Estados de carregamento (skeleton loading)
│   │   ├── Hero.tsx
│   │   ├── Navbar.tsx
│   │   ├── CartDrawer.tsx    # Carrinho lateral
│   │   ├── CartToast.tsx     # Notificação de item no carrinho
│   │   ├── FloatingCartButton.tsx
│   │   ├── ThemeToggle.tsx   # Alternância claro/escuro
│   │   ├── ParticleWaveCanvas.tsx  # Efeito visual de fundo
│   │   ├── TechMarquee.tsx   # Marquee de tecnologias
│   │   └── ...
│   ├── context/          # Contextos globais (ex: carrinho, tema)
│   ├── data/             # Dados estáticos (produtos)
│   ├── hooks/            # Hooks customizados (polling de pagamento, spotlight)
│   ├── services/         # Integração com API/backend
│   ├── types/            # Tipagens TypeScript
│   ├── App.tsx
│   └── main.tsx
├── supabase/
│   ├── functions/        # Edge Functions
│   │   ├── _shared/          # Código compartilhado (cors, validação, clients)
│   │   ├── create-payment/   # Geração do pagamento Pix
│   │   ├── get-delivery/     # Consulta de status de entrega
│   │   ├── payment-status/   # Consulta de status do pagamento
│   │   └── pushinpay-webhook/# Webhook de confirmação de pagamento
│   ├── migrations/       # Migrations do banco (produtos, pedidos, RLS)
│   └── config.toml
├── .env.example
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## ◆ Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para abrir uma *issue* ou enviar um *pull request*.

1. Faça um fork do projeto
2. Crie sua branch (`git checkout -b feature/nova-feature`)
3. Faça commit das suas mudanças (`git commit -m 'Adiciona nova feature'`)
4. Envie para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request

## ◆ Licença

Este projeto está sob a licença MIT - veja o arquivo [LICENSE](LICENSE) para mais detalhes.

<div align="center">

Feito por [Gabriel Novaes](https://github.com/gabrielnovaesdev)

</div>

<br>

---

<div align="center">

<sub>Feito por <a href="https://github.com/gabrielnovaesdev"><b>Gabriel Novaes</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/gabrielnovaesdev">LinkedIn</a> &nbsp;·&nbsp; <a href="https://www.instagram.com/gb__novaes/">Instagram</a> &nbsp;·&nbsp; <a href="https://gabrielnovaesdev.github.io/portfolio/">Portfólio</a></sub>

</div>
