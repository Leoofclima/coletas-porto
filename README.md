# Coletas no porto

App de campo para registrar coletas de sludge, garbage e slop em navios nos portos de São Luís, com controle de faturamento e caixa interno.

Site: https://leoofclima.github.io/coletas-porto/

## Como funciona

- **Site estático** hospedado no GitHub Pages (`index.html`), feito para celular. Pode ser instalado na tela inicial e abre mesmo sem internet (`sw.js`).
- **Banco de dados** no Supabase (projeto "Leoofclima's Project"), com as tabelas:
  - `equipe`: e-mails autorizados a entrar. `admin = true` vê o Caixa e gerencia a equipe.
  - `coletas`, `cadastros`: visíveis e editáveis por toda a equipe autorizada.
  - `caixa`: só administradores.
- O acesso é controlado por Row Level Security no Supabase. A chave que está no `index.html` é a chave publicável, feita para ficar no navegador.

## Incluir alguém na equipe

1. Entre como administrador e abra **Cadastros → Equipe com acesso**.
2. Adicione o e-mail da pessoa.
3. A pessoa abre o site e toca em **Primeiro acesso: criar minha senha**.

## Arquivos

- `index.html`: o app inteiro
- `supabase.min.js`: biblioteca do Supabase (v2.119.2)
- `sw.js`, `manifest.json`, `icon-*.png`: instalação no celular e uso sem internet
