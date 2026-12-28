# Curso INSS · Central de estudos

Material da preparação integrada para INSS, Banco Central e Receita Federal: catálogo de aulas, conteúdo, testes e plano de estudos.

- `index.html`: carregador. Busca o `app.html` mais recente deste repositório a cada abertura, então mudanças aparecem sem esperar a republicação do GitHub Pages.
- `app.html`: a Central de estudos (início, aulas e testes).
- `data/catalogo.json`: disciplinas e aulas, agrupadas por núcleo (comum, INSS, específicas).
- `data/plano.json`: fases do plano por data (cada uma com a sua semana), dias especiais, prazos de inscrição, revisões de 30 dias e situação dos concursos. `fase` e `semana` repetem a fase atual para versões antigas do `app.html`.
- `data/prontas.json`: aulas já criadas.
- `data/aulas/*.json`: conteúdo e teste de cada aula.

A página local (`index.html` em `Documents/inss`) também busca `app.html` e `data/` deste repositório a cada abertura.

