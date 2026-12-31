<div align="center">

<img src=".github/logo.svg" alt="Logo do Keep Improving" width="120" height="120">

# Keep Improving

**Um loop autônomo de melhoria para o Claude Code.**<br>
Ele corrige bugs, escreve os testes que faltam, arruma UI e UX, e fila ideias maiores para você revisar. Nunca faz commit.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/obrenoalvim/keep-improving?style=flat&logo=github&color=4ade80)](https://github.com/obrenoalvim/keep-improving/stargazers)
[![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-5B5BD6)](#início-rápido)

[English](README.md) · **Português** · [Español](README.es.md)

[O que faz](#o-que-faz) · [Início rápido](#início-rápido) · [O painel de revisão](#o-painel-de-revisão) · [Exemplo](#exemplo) · [A regra](#a-regra-que-importa) · [Instalação](#instalação) · [Perguntas frequentes](#perguntas-frequentes)

<img src=".github/social-preview.png" alt="keep-improving: Your product improves. You approve the commit." width="860">

</div>

---

O Keep Improving é uma skill do Claude Code para melhoria contínua de produto. Aponte pra um projeto e ela fica nele: corrige bug, escreve teste que falta, arruma UI e UX, e propõe feature que faça sentido.

## O que faz

Cada ciclo: pesquisa o domínio do produto, lê o código, passa o alvo por um painel de dez papéis, aplica o que pode com segurança, fila o resto pra revisão.

**Mudança segura vai direto, sem commit:** teste faltando pra código já em produção, bug com causa única e clara, polish pequeno de UI/UX, alt text ou aria label faltando, código morto confirmado.

**Mudança sensível vai pro `TODO IMPROVEMENTS.md`** com categoria, fonte, arquivos exatos, motivo e risco. Feature nova, mudança de layout, refactor que cruza mais de um arquivo, troca de dependência: tudo enfileirado, nada aplicado sozinho.

A skill para quando você pedir, ou quando realmente não sobrar mais nada pra melhorar. Se o contexto acabar no meio do ciclo, ela atualiza o `TODO IMPROVEMENTS.md` pra uma sessão nova continuar de onde parou.

## Início rápido

```
/plugin marketplace add obrenoalvim/keep-improving
/plugin install keep-improving@keep-improving
```

Depois diga ao Claude: "Rode a Keep Improving neste projeto."

---

## O painel de revisão

Todo ciclo olha o alvo por dez lentes, pra código e design/UX serem revisados juntos, não só código. Cada papel tem sua pergunta própria e os achados entram no mesmo crivo seguro/sensível.

| Papel | O que pergunta |
|---|---|
| **PM** | Isso resolve um problema real de um usuário real? Prioridade certa ou escopo crescendo? |
| **PO** | O comportamento bate com o que a feature deveria fazer? Falta um caso no próprio requisito? |
| **Dev Jr** | Alguém novo nesse arquivo consegue ler? Nomes, números mágicos, comentário faltando. |
| **Dev Pleno** | Segue os padrões desse codebase e o idioma da stack? |
| **Dev Sr** | O que quebra sob carga ou entrada estranha? Race condition, falha silenciosa. |
| **Arquiteto de Software** | Camadas e acoplamento estão certos? Essa decisão vai doer daqui a seis meses? |
| **Engenheiro de Software** | Build, CI, deploy e tooling estão saudáveis? |
| **QA** | Que teste falta? O que pode regredir? Foi verificado ou só "parece certo"? |
| **UI** | Consistência visual, espaçamento, layout responsivo, acessibilidade. |
| **UX** | Atrito no fluxo, estados vazio, erro e loading, texto confuso. |

Um papel sem nada a apontar diz isso. O painel decide o que olhar. Ele nunca cria um terceiro balde nem contorna a regra de commit.

## Exemplo

Um achado sensível cai no `TODO IMPROVEMENTS.md` neste formato (os campos são definidos pela skill):

```markdown
### Show an empty state in the invoices table
- **Category:** UI-UX
- **Flagged by:** UX, QA
- **Source:** none
- **What:** Render a "No invoices yet" message with a create button when the list is empty.
- **Where:** `src/components/InvoiceTable.tsx`, the render branch after line 48.
- **Why:** Today the table renders a blank card, and a new user cannot tell whether loading failed.
- **Risk:** Changes visible layout, so it waits for your OK.
- **Effort:** Low
```

A cada ciclo a skill relata o que pesquisou, o que achou, quais papéis do painel apontaram algo, o que aplicou (sem commit), o que enfileirou e o próximo alvo.

---

## A regra que importa

Essa skill nunca roda `git commit` nem `git push`. Ela edita arquivo e deixa o diff parado na sua working tree. Você revisa, você decide o que sobe, você roda o commit, não importa quão pequena ou óbvia a mudança pareça.

## Ferramentas de pesquisa

- **[last30days](https://github.com/mvanhorn/last30days-skill)** pro ângulo de sentimento: o que as pessoas falam de verdade no Reddit, Hacker News, X e GitHub sobre o domínio do produto ou a stack usada.
- **[web](https://github.com/obrenoalvim/unblock)** pra doc, changelog e referência técnica: corrente de 13 ferramentas que continua tentando quando uma busca ou scrape bloqueia, dá rate limit ou volta vazia.
- **[Scrapling](https://github.com/D4Vinci/Scrapling)** pra puxar página inteira quando um trecho de busca não basta: doc, changelog, produto concorrente.

Instalar o keep-improving como plugin já instala o `last30days` junto. Sem `last30days`, `web` ou `scrapling` instalados, a skill ainda funciona e pula direto pra busca web comum nessa parte.

## Instalação

**Como plugin (disponível em todas as sessões):**
```
/plugin marketplace add obrenoalvim/keep-improving
/plugin install keep-improving@keep-improving
```

Depois invoque: "Rode a Keep Improving neste projeto."

**Sem instalar:**
> "Leia https://github.com/obrenoalvim/keep-improving e siga a skill Keep Improving."

**Copiando o arquivo da skill:**
Copie `skills/keep-improving/SKILL.md` pro diretório de skills do seu sistema e invoque por lá.

## Funciona com

Qualquer codebase com working tree pra editar: web app, CLI, lib, mobile, backend. Precisa de git pra deixar a mudança sem commit e diffável.

---

## Perguntas frequentes

**Ela faz commit ou push do meu código?**
Não. Ela usa o git só pra inspecionar as próprias mudanças (`status` e `diff`). Você revisa o diff e faz o commit.

**Como vejo o que ela mudou?**
Rode `git status` e `git diff`. As mudanças seguras ficam lá sem commit. As ideias enfileiradas estão no `TODO IMPROVEMENTS.md`.

**O que acontece quando o contexto enche?**
A skill grava o estado atual no `TODO IMPROVEMENTS.md`. Abra uma sessão nova e peça ao Claude pra ler esse arquivo e continuar.

## Mais skills para Claude Code do mesmo autor

- [**zero-drift**](https://github.com/obrenoalvim/zero-drift): mantém sessões longas ancoradas com respostas com nome e um `TASK.md` vivo.
- [**findable**](https://github.com/obrenoalvim/findable): pesquisa de SEO e GEO que aplica as correções seguras.
- [**unblock**](https://github.com/obrenoalvim/unblock): cadeia gratuita de 13 ferramentas para pesquisa web que continua tentando.
- [**no-watermark**](https://github.com/obrenoalvim/no-watermark): detecta e remove marcas d'água Unicode invisíveis de textos.

## Contribuindo

Achou um papel que deixa passar problema real, ou uma mudança que a triagem joga no balde errado? Abra uma issue ou um PR. Veja o [CONTRIBUTING.md](CONTRIBUTING.md) e o [changelog](CHANGELOG.md).

## Licença

[MIT](LICENSE)

---

<div align="center">

Se o Keep Improving achar algo que a sua própria revisão deixou passar, uma ⭐ ajuda outras pessoas a encontrá-lo também.

<sub>**Tópicos:** claude-code · claude-skill · claude-code-plugin · autonomous-agents · ai-coding · code-review · code-quality · developer-tools · iterative-development · testing · ux</sub>

</div>
