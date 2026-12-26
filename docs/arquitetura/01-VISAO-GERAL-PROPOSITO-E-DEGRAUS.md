# 01 — Visão Geral, Propósito e Degraus de Evolução

> **Lote 1 · Fundação** · **Autoria:** Vinicius Losi e Lucas · Origem: Seção 1 do documento original (Perspectiva B) + norte de rotina e consistência (Perspectiva A) + `docs/estudo.md` §1–2 + Conflito 5 do `00-MAPA`.
> Navegação: [Índice](00-INDICE-GERAL.md) · Próximo: [02 — Pilares, Tríade e Entradas](02-PILARES-TRIADE-E-ENTRADAS-POR-OBJETIVO.md)

---

## 1. O que é o Vorticy

O **Vorticy** é uma **universidade pessoal adaptativa e portátil**: um sistema de estudo que organiza, retém e aprofunda conhecimento de forma ativa, e que ao mesmo tempo ajuda a **mudar a rotina** de quem estuda, sustentando consistência diária com qualidade real.

Ele junta três coisas que hoje vivem separadas em ferramentas diferentes:

1. **Um motor de rotina e consistência** (o que estudar hoje, por quanto tempo, como revisar sem acumular, como medir domínio de verdade).
2. **Um motor de síntese por lentes disciplinares** (cada área do conhecimento é explicada do jeito que a natureza dela exige: Direito não se estuda como Cálculo, que não se estuda como História).
3. **Um cérebro de conhecimento vivo e portátil** (pasta compatível com Obsidian, que pertence ao usuário, viaja num pendrive e nunca perde nota).

> **Nome e autoria:** o produto se chama **Vorticy** (repositório `vorticy-lab`). O documento original de 46 páginas usa o nome de trabalho **Votsy** ("ideia", faísca de aprendizado); onde ele aparece nas referências, leia como Vorticy. Concepção, arquitetura e desenvolvimento pertencem a **Vinicius Losi** e **Lucas** (`00-MAPA` §8).

---

## 2. Propósito em uma frase

> **Fazer o Lucas estudar melhor e com constância todos os dias, com domínio real (não ilusão de competência), a custo operacional ~R$ 0 e sem que a ferramenta vire um problema a mais para manter.**

Esse propósito tem duas metades, e as duas são obrigatórias:

| Metade | Vem de | O que significa na prática |
| :--- | :--- | :--- |
| **Mudança de rotina e consistência** | Perspectiva A | Destravar o começo da sessão, sobreviver a dias ruins, revisar sem bola de neve, separar esforço de domínio. |
| **Domínio profundo** | Perspectiva B | Síntese multimodal por lentes, fontes ancoradas e rastreáveis, grafo de conexões, autoquestionamento antes de gerar conteúdo. |

Uma ferramenta que só tivesse a primeira metade seria mais um app de hábitos. Uma que só tivesse a segunda seria mais uma IA que gera resumos bonitos que ninguém revisa. O Vorticy só cumpre o propósito quando as duas funcionam juntas.

---

## 3. As dores que ele resolve

Consolidado de `docs/estudo.md` §2 e da mineração científica (`referencias/mineracao-ciencia-livros-ferramentas.md`).

1. **Paralisia e estudo passivo.** Quem estuda sozinho trava no planejamento, consome horas de PDF e videoaula com baixa retenção (ilusão de fluência) e abandona a revisão espaçada quando o acúmulo de cards fica insuportável.
2. **Acervo espalhado e fora de ordem.** Anotações valiosas já existem no Notion e em PDFs soltos, mas sem ordem pedagógica (*o que vem antes, o que vem depois*) e sem detecção do que está faltando.
3. **IA genérica trata toda matéria igual.** Um chat comum entrega paredes de texto rasas para qualquer tema e, quando busca na web sem método, absorve narrativas enviesadas e estudos frágeis.
4. **Recompensa distante demais.** O circuito de recompensa do cérebro rejeita metas como "passar daqui a um ano". Sem encurtar o horizonte (vitória do dia, da semana), a constância não se sustenta.

---

## 4. Os três degraus de evolução

O produto completo está documentado desde já como norte, mas a **engenharia** sobe um degrau de cada vez. Só se sobe ao próximo quando o anterior provou valor no uso real.

```mermaid
flowchart LR
    D1["Degrau 1<br/>Uso Próprio<br/>(dogfooding)"] -->|"provou valor na rotina real"| D2["Degrau 2<br/>Círculo Próximo<br/>(amigos)"]
    D2 -->|"provou valor fora da máquina do Lucas"| D3["Degrau 3<br/>Comunidade Web<br/>(gratuita)"]
```

### Degrau 1 — Uso Próprio (Dogfooding)
- **Para quem:** o Lucas, na máquina dele (Windows, RTX 2050 4 GB VRAM).
- **O que precisa existir:** pasta portátil Obsidian + `.vorticy/`, boot de Bloco com busca científica, teletransporte do Notion, rotina diária com FSRS e captura rápida.
- **Infraestrutura:** nenhuma de servidor. Arquivos locais, SQLite embarcado, GPU local para embeddings, APIs gratuitas para síntese.
- **Critério de saída:** o Lucas usa o Vorticy em pelo menos **1 Bloco real de estudo** durante um período contínuo (o documento original fala em 1 a 2 semanas) e prefere ele ao fluxo antigo.

### Degrau 2 — Círculo Próximo (Amigos)
- **Para quem:** amigos e pessoas próximas que estudam.
- **O que muda:** exportar e importar **Blocos portáteis** (pacotes Markdown/JSON, trilhas, guias) sem exigir servidor. Cada amigo roda o próprio cérebro local.
- **Critério de saída:** alguém que não é o Lucas consegue instalar, abrir um Bloco compartilhado e estudar sem suporte constante.

### Degrau 3 — Comunidade Web (Gratuita)
- **Para quem:** qualquer pessoa, gratuitamente.
- **O que muda:** adaptador de persistência para **PostgreSQL + pgvector** (Seção 15 do original preservada), camada pública de trilhas e guias, mineração assíncrona ativada gradualmente conforme o uso justificar.
- **Restrição:** a camada gratuita precisa ser sustentável. Nada é ligado antes de haver uso real que pague o custo de manutenção.

---

## 5. Princípios inegociáveis

Herdados do `CLAUDE.md` e do `00-MAPA`. Todo documento seguinte desta suíte respeita estes princípios; quando houver tensão, eles vencem.

1. **Regra da Soma (zero exclusão).** Nenhuma ideia das duas perspectivas é descartada. Tensões são conciliadas, não resolvidas por corte.
2. **Rigor máximo para a IA, liberdade total para o humano.** Gates e lentes obrigam o *motor* a ter qualidade; o *estudante* nunca é bloqueado, só recebe recomendações de 1 clique.
3. **Resolver o nosso problema sem virar problema nosso.** Custo ~R$ 0 e manutenção leve no Degrau 1. Complexidade de escala fica documentada, não construída.
4. **Conhecimento antes da pasta.** Todo Bloco começa mapeando a estrutura real do tema por fontes confiáveis; a organização de arquivos é consequência dessa árvore.
5. **Memória consolidada primeiro (*Vault-First*).** O cérebro local (Obsidian + `.vorticy/`) é consultado antes de qualquer busca na web, e serve também como ativo para produzir material autoral (artigos, aulas, projetos).
6. **Os dados são do usuário.** Arquivos abertos (`.md`, YAML, `.canvas`), portáteis, sem lock-in, com backup automático antes de qualquer escrita.
7. **Respeito ao hardware real.** GPU local (4 GB VRAM) para embeddings, busca vetorial, `Whisper`, `Kokoro TTS` e triagem leve. Nada de treinar modelos pesados localmente. Síntese pesada vai para IAs gratuitas, alimentadas por scripts determinísticos.

---

## 6. O que o Vorticy **não** é

Para evitar deriva de escopo:

- **Não é um app de flashcards.** Revisão espaçada é um dos motores, não o produto.
- **Não é um gerador de resumos.** Toda síntese é ancorada em fontes, passa por autoquestionamento e alimenta extração ativa.
- **Não é um substituto do Obsidian, do Notion ou do NotebookLM.** O Obsidian continua sendo a vitrine de leitura e edição; o Notion é uma origem (teletransporte) e um destino opcional (sync da barra de captura); o NotebookLM é um destino opcional de exportação (pacote 1-clique), nunca dependência.
- **Não pensa no lugar do aluno nos níveis avançados.** Na Camada 3, quem escreve a síntese é o estudante; o motor só audita (Desafios de Investigação Ativa, ver [03](03-MOTOR-DE-ROTINA-ACTIVE-RECALL-ESTOCASTICO-E-DESAFIOS.md)).
- **Não é um SaaS no Degrau 1.** Nada de servidor, Docker ou mensalidade para o uso próprio.
- **Não impõe um método de estudo.** O sistema fornece a estrutura (grade, metas, controles); o método é do usuário.

---

## 7. Pontos em aberto (decisão do Lucas)

| # | Ponto | Proposta provisória |
| :--- | :--- | :--- |
| 1 | Critério de saída do Degrau 1 | Manter 1–2 semanas de uso contínuo em 1 Bloco real, revisável no PARE 2. |
| 2 | O que conta como "prefere ao fluxo antigo" | Critério simples: na semana de teste, a maioria das Sessões do Dia começou pelo Vorticy, não pelo Notion/PDF solto. |

> Grafia (`Vorticy`) e autoria (Vinicius Losi e Lucas) já estão resolvidas no `00-MAPA` §8 e não ficam mais em aberto.

---

## 8. Rastreabilidade

| Trecho deste arquivo | Fonte |
| :--- | :--- |
| §1, §2 | Original §1 (Visão Geral) · `00-MAPA` §1 Perspectiva A |
| §3 | `docs/estudo.md` §2 · `mineracao` §1.1 |
| §4 | `docs/estudo.md` §1 · `00-MAPA` Conflito 5 · Original §4 (Etapas 3 e 4) |
| §5 | `CLAUDE.md` §2 (5 Travas) · ADR-04 · ADR-06 · ADR-07 |
| §1 (autoria) | `00-MAPA` §8 · `CLAUDE.md` |
