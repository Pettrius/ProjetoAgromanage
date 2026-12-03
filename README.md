# AgroManage

MVP web para gestão de pequenos agricultores: cadastro de lavouras, funcionários, estoque e finanças, com um painel de indicadores. Projeto integrador multidisciplinar.

Este repositório contém apenas o **front-end**. Não há back-end: os dados são salvos no navegador com `localStorage`, então cada usuário vê só o que cadastrou na própria máquina.

## Funcionalidades

- Landing page com apresentação do produto e planos
- Cadastro e login (simulados no navegador)
- Painel com gráficos de receita e produtividade
- CRUD de lavouras, funcionários e finanças
- Controle de estoque e página de configurações

## Tecnologias

- React 19 + Vite
- React Router
- Bootstrap 5, React-Bootstrap e Bootstrap Icons
- Recharts (gráficos do painel)
- `localStorage` para persistência

## Como rodar

Pré-requisito: Node.js 18 ou superior.

```bash
git clone https://github.com/Pettrius/ProjetoAgromanage.git
cd ProjetoAgromanage/agromanage-frontend
npm install
npm run dev
```

A aplicação abre em `http://localhost:5173`.

## Minha atuação

Implementei as funcionalidades do front-end, a persistência com `localStorage` e fiz a ponte entre os requisitos do plano de negócios e o desenvolvimento do produto.

## Próximos passos

- Back-end com API REST e banco de dados para substituir o `localStorage`
- Autenticação real
