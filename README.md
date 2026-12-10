# Coletas no porto

App de campo para registrar coletas de sludge, garbage e slop em navios nos portos de São Luís, com controle de faturamento e caixa interno.

Site: https://leoofclima.github.io/coletas-porto/

## Como funciona

- **Site estático** hospedado no GitHub Pages (`index.html`), feito para celular. Pode ser instalado na tela inicial e abre mesmo sem internet (`sw.js`).
- **Banco de dados** no Supabase (projeto "Leoofclima's Project"), com as tabelas:
  - `equipe`: pedidos de acesso e permissões (`status` pendente/ativo/bloqueado, `caixa`, `admin`).
  - `coletas`, `cadastros`: visíveis e editáveis por quem está com status ativo.
  - `caixa`: só quem tem permissão de Caixa ou é Admin.
  - `col_log`: registro automático de quem fez cada ação nas coletas (gatilho no banco).
  - `col_push`: celulares inscritos para receber notificações.
- Número da OS: sequência `col_os_seq`, atribuída pelo banco ao salvar a coleta.
- Notificações: Edge Function `coletas-push` (Web Push). O banco chama a função quando surge tarefa de faturamento e, todo dia às 9h (pg_cron), para lembrar os pagamentos a checar.
- O acesso é controlado por Row Level Security no Supabase. A chave que está no `index.html` é a chave publicável, feita para ficar no navegador.

## Liberar alguém na equipe

1. A pessoa abre o site, toca em **Primeira vez? Criar conta** e preenche nome, e-mail e senha.
2. O pedido aparece para o administrador em **Cadastros → Pedidos de acesso**.
3. O administrador toca em **Liberar** e, se for o caso, marca **Caixa** ou **Admin**.

## Arquivos

- `index.html`: o app inteiro
- `supabase.min.js`: biblioteca do Supabase (v2.119.2)
- `xlsx.mini.min.js`: SheetJS 0.18.5, usado para gerar o relatório em Excel
- `sw.js`, `manifest.json`, `icon-*.png`: instalação no celular e uso sem internet
