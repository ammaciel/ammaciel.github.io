# Adeline Marinho Maciel — Página pessoal

Página pessoal e acadêmica de **Adeline Marinho Maciel**, Professora Adjunta na Universidade Federal Rural do Semi-Árido (UFERSA, Campus Caraúbas) e Doutora em Computação Aplicada pelo INPE.

🔗 **Site publicado:** https://ammaciel.github.io/

## Estrutura

Site estático, sem etapa de build, hospedado no GitHub Pages:

- `index.html` — HTML, CSS e JavaScript da página (menu lateral fixo; no celular vira um botão "Menu").
- `foto.jpg` — foto de perfil (320×320). Para trocar, substitua o arquivo mantendo o nome.

Abre sempre no modo claro; há um botão de modo escuro e um botão para recolher o menu lateral (as duas escolhas ficam salvas no navegador do visitante). Paleta: fundo `#f5fbff`, texto e topo `#0b1026`, azul `#0b5fff`, ciano `#00c2ff` e `#a7f3ff` (variáveis `:root` no início do `<style>`). Fontes: Source Serif 4 (títulos) e Source Sans 3 (texto).

## Atualizando o conteúdo

No `<script>` ao final do `index.html`:

- **Publicações**: array `pubs` (separadas automaticamente em periódicos e eventos: entra em "eventos" o trabalho cujo veículo `v` contém Anais, Proceedings, Simpósio, Symposium ou Congresso) (manter apenas os 15 trabalhos mais recentes).
- **Projetos**: array `projs`.
- **Linhas de pesquisa**: array `lines`.
- **Jogos LogicQuest** (subseção de Ensino): array `games`.
- **Orientações**: array `orientacoes` (campos `aluno`, `titulo`, `nivel`, `ano`, `situacao` = `'andamento'` ou `'concluida'`, e `link` para o GitHub ou repositório da biblioteca; com `link: ''` o botão não aparece; com `breve: true` aparece "Em breve").

As demais seções (Sobre, Formação, Ensino, Contato) são texto direto no HTML.

Fontes dos dados: [Currículo Lattes](http://lattes.cnpq.br/9198589807862587) e [ORCID](https://orcid.org/0000-0002-1467-6488).

## Licença

Ver [LICENSE](./LICENSE).
