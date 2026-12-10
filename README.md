# Coletas no porto

App de campo para registrar coletas de sludge, garbage e slop em navios nos portos de São Luís, com controle de faturamento e caixa interno.

Site: https://leoofclima.github.io/coletas-porto/

## Como funciona

- **Site estático** hospedado no GitHub Pages (`index.html`), feito para celular. Pode ser instalado na tela inicial e abre mesmo sem internet (`sw.js`).
- **Banco de dados** no Supabase (projeto "Leoofclima's Project"), com as tabelas:
  - `equipe`: pedidos de acesso e permissões (`status` pendente/ativo/bloqueado, `caixa`, `admin`).
  - `coletas`, `cadastros`: visíveis e editáveis por quem está com status ativo.
  - `caixa`: só quem tem permissão de Caixa ou é Admin.
- O acesso é controlado por Row Level Security no Supabase. A chave que está no `index.html` é a chave publicável, feita para ficar no navegador.

## Liberar alguém na equipe

1. A pessoa abre o site, toca em **Primeira vez? Criar conta** e preenche nome, e-mail e senha.
2. O pedido aparece para o administrador em **Cadastros → Pedidos de acesso**.
3. O administrador toca em **Liberar** e, se for o caso, marca **Caixa** ou **Admin**.

## Arquivos

- `index.html`: o app inteiro
- `supabase.min.js`: biblioteca do Supabase (v2.119.2)
- `sw.js`, `manifest.json`, `icon-*.png`: instalação no celular e uso sem internet
