# 00 — Índice Geral da Suíte de Arquitetura (Vorticy)

> **Autoria:** Vinicius Losi e Lucas.
>
> Mapa mestre da especificação modular do Vorticy. Cada arquivo desenvolve uma parte do documento original de 46 páginas (`referencias/votsy-planejamento-original.md`, Perspectiva B) somada aos motores novos da conversa de rotina (Perspectiva A) e aos upgrades filtrados dos 6 Google Docs (`docs/novos-motores-e-diretrizes-gdocs.md`), sem excluir nada (Regra da Soma).
>
> **Esta suíte é especificação, não código.** Nenhum arquivo aqui define implementação final; esquemas de banco, scripts e interface são construídos a partir das Fases 2 e 3 do `ESTADO.md`.

---

## Como ler

1. Comece por **01 → 02 → 03 → 04** (fundação: por que, o quê, como a rotina funciona, onde o conhecimento mora).
2. Depois **05 → 06 → 07** (como o conhecimento entra, como é buscado, stack e voz).
3. **08 a 14** são as lentes: leia só as das matérias que você vai estudar.
4. **15 a 17** são a infraestrutura cognitiva que atravessa todas as lentes.

Todos os arquivos seguem o mesmo esqueleto: cabeçalho com autoria e origem, conteúdo, **Pontos em aberto** (decisões pendentes, com proposta provisória) e **Rastreabilidade** (de onde veio cada trecho).

---

## Mapa da suíte

| # | Arquivo | Conteúdo | Origem | Lote | Status |
| :-: | :--- | :--- | :--- | :-: | :--- |
| 00 | [00-INDICE-GERAL](00-INDICE-GERAL.md) | Este mapa | — | 1 | ✅ Para revisão |
| 01 | [01-VISAO-GERAL-PROPOSITO-E-DEGRAUS](01-VISAO-GERAL-PROPOSITO-E-DEGRAUS.md) | Propósito, autoria, dores, 3 degraus, princípios, o que não é | Orig. §1, §4 · Persp. A | 1 | ✅ Para revisão |
| 02 | [02-PILARES-TRIADE-E-ENTRADAS-POR-OBJETIVO](02-PILARES-TRIADE-E-ENTRADAS-POR-OBJETIVO.md) | 5 pilares, Tríade, Macro → Micro, Modo e Escopo do Bloco, jornada | Orig. §2, §3 · Persp. A | 1 | ✅ Para revisão |
| 03 | [03-MOTOR-DE-ROTINA-ACTIVE-RECALL-ESTOCASTICO-E-DESAFIOS](03-MOTOR-DE-ROTINA-ACTIVE-RECALL-ESTOCASTICO-E-DESAFIOS.md) | Esforço ≠ Domínio, 3 Camadas, Active Recall Estocástico + JSON, confiança, dica, tag de erro, Sessão do Dia, 15 min, Feynman, Desafios de Camada 3 | Persp. A · GDocs §1–2 · Orig. §14 · ADR-05 | 1 | ✅ Para revisão |
| 04 | [04-CEREBRO-OBSIDIAN-CAPTURA-SLIDES-E-NOTEBOOKLM](04-CEREBRO-OBSIDIAN-CAPTURA-SLIDES-E-NOTEBOOKLM.md) | Vitrine Obsidian, subterrâneo `.vorticy/`, Modo Pendrive, Vault-First e Travas de Admissão, anti-perda, Barra Fixa, Slides, NotebookLM, adaptador PostgreSQL | Persp. A · Orig. §10, §15 · GDocs §3–4 · ADR-01, 03, 07 | 1 | ✅ Para revisão |
| 05 | 05-PONTE-NOTION-TELETRANSPORTE-E-REESTRUTURACAO | Extração do Notion com assets e manifesto, diagnóstico curricular | Persp. A · ADR-03 | 2 | ⏳ Pendente |
| 06 | 06-CURADORIA-VAULT-FIRST-BUSCA-CIENTIFICA-E-MINERACAO | Vault-First, livros-base, método anti-falácia, travas de admissão, tiers STS, *Dual-Term*, meia-vida, RTX 2050 + APIs gratuitas | Persp. A · Orig. §11, §17 · GDocs §3 · ADR-02, 07 | 2 | ⏳ Pendente |
| 07 | 07-ESTRUTURA-TECNICA-VOZ-KOKORO-E-ROTEIRO | Stack pragmática, voz local (`Whisper` + `Kokoro TTS`), roadmap | Orig. §3, §4, §12 · GDocs §5 · ADR-06 | 2 | ⏳ Pendente |
| 08 | 08-LENTE-CIENCIAS-HUMANAS | História, Filosofia, Sociologia, Artes, Literatura | Orig. §5 (versão expandida) | 3 | ⏳ Pendente |
| 09 | 09-LENTE-CIENCIAS-EXATAS-E-SANDBOX | Matemática, Física, Química, micro-módulos, Sandbox | Orig. §6 | 3 | ⏳ Pendente |
| 10 | 10-LENTE-BIOLOGIA-SISTEMICA | Multinível, triangulação visual | Orig. §7 | 3 | ⏳ Pendente |
| 11 | 11-LENTE-GEOGRAFIA-INTEGRADORA | Fundação abiótica, síntese multidirecional | Orig. §8 | 3 | ⏳ Pendente |
| 12 | 12-LENTE-COMPUTACAO-E-PROGRAMACAO | Big-O, visualização de estado, bibliografia canônica | Orig. "§6-extra" | 4 | ⏳ Pendente |
| 13 | 13-LENTE-CONCURSOS-PUBLICOS-E-DIREITO-BIPARTIDO | Pareto, Toxicidade, Resumos Camaleônicos, Direito Bipartido, Dossiê Geopolítico | Orig. §9 | 4 | ⏳ Pendente |
| 14 | 14-LEITURA-DENSA-FONTES-PRIMARIAS-E-DOMINIO-DE-LIVROS | Compilação contínua, fontes primárias, método Adler | Orig. "§8-extra" (fundido) · Persp. A | 4 | ⏳ Pendente |
| 15 | 15-GRAFO-VIVO-E-INTEGRACAO-DE-NOVAS-DISCIPLINAS | Nós, arestas tipadas, pontes HITL, centralidade, protocolo em 4 fases | Orig. §10, §13 (deduplicado) | 4 | ⏳ Pendente |
| 16 | 16-DIAGNOSTICO-DE-INTERACAO-E-TELEMETRIA-PEDAGOGICA | Sinais de dúvida/latência, pré-requisitos frágeis, ajuste do SRS | Orig. §14 | 4 | ⏳ Pendente |
| 17 | 17-MOTOR-DE-AUTOQUESTIONAMENTO-PRE-SINTESE | Contrato interno e gates por disciplina (Trava 3) | Orig. §16 | 4 | ⏳ Pendente |

> Os links dos arquivos pendentes são ativados quando cada lote for escrito.

---

## Plano de lotes (conforme `ESTADO.md`)

| Lote | Arquivos | Tema | PARE |
| :-: | :--- | :--- | :--- |
| **1** | 00, 01, 02, 03, 04 | Fundação, rotina e cérebro portátil | 🛑 Revisão |
| **2** | 05, 06, 07 | Ingestão, curadoria unificada, voz e stack | 🛑 Revisão |
| **3** | 08, 09, 10, 11 | Lentes das ciências (Humanas, Exatas, Biologia, Geografia) | 🛑 Revisão |
| **4** | 12 a 17 | Lentes aplicadas e motores cognitivos (grafo, telemetria, autoquestionamento) | 🛑 Revisão |

---

## Mapa de cobertura das 18 seções do original

Garante que nada do documento de 46 páginas fica de fora.

| Seção do original | Vai para |
| :--- | :--- |
| §1 Visão Geral e Propósito | 01 |
| §2 Pilares de Produto | 02 |
| §3 Estrutura Técnica e Arquitetura Inicial | 02 (jornada, diretrizes de UI) · 07 (stack) |
| §4 Roteiro de Implementação | 01 (degraus) · 07 (roadmap) |
| §5 Ciências Humanas (versão expandida; duplicata resumida descartada) | 08 |
| §6 Ciências Exatas | 09 |
| §7 Biologia | 10 |
| §8 Geografia | 11 |
| §9 Concursos Públicos | 13 |
| §10 Grafo Vivo e Busca Semântica | 15 · 04 (camadas de armazenamento, busca vetorial) |
| §11 Pipeline de Ingestão e Fontes | 06 |
| §12 Mapa de Documentação e Referências | 07 · este índice |
| §13 Protocolo para Novas Disciplinas (duplicata unificada) | 15 |
| "§6-extra" Computação e Programação | 12 |
| "§8-extra" Leitura Densa e Fontes Primárias (duas redações fundidas) | 14 |
| §14 Diagnóstico de Interação | 16 · 03 (ponte com a rotina) |
| §15 Persistência PostgreSQL + pgvector e Exportação Obsidian | 04 §10 (reinterpretado pela ADR-01) · 07 |
| §16 Autoquestionamento Pré-Síntese | 17 |
| §17 Motor de Mineração de Conteúdo (incl. 17.5 deduplicado) | 06 |

## Mapa de cobertura da Perspectiva A e dos 6 Google Docs

| Ideia | Vai para |
| :--- | :--- |
| Mudança de rotina, degraus, "não virar problema nosso" | 01 |
| Tríade, Interface Geral, Entradas/Blocos isolados, Modos e Escopo | 02 |
| 5 Mecanismos de Qualidade, ciência da mente | 03 |
| Active Recall Estocástico + contrato JSON (GDocs §2, ADR-05) | 03 §4.3–4.4 |
| Desafios de Investigação Ativa + Trava de Maturidade (GDocs §1, ADR-05) | 03 §8 |
| Captura onipresente, Modo Pendrive, Obsidian + `.vorticy/`, anti-perda | 04 |
| Vault-First, livros-base, Travas de Admissão (GDocs §3, ADR-07) | 04 §6 (armazenamento) · 06 (protocolo) |
| Modo Slides + Pacote NotebookLM (GDocs §4, ADR-07) | 04 §9 |
| Teletransporte do Notion e reestruturação | 05 |
| Busca científica, conhecimento antes da pasta, multi-IA | 06 |
| Voz local `Whisper` + `Kokoro TTS` (GDocs §5, ADR-06) | 07 · citada em 03 e 04 |
| Dominar um livro (Adler) | 14 |
| Governança do agente (5 Travas, ADR-08) | `docs/protocolo-controle-claude.md` (fora da suíte) |

---

## Documentos relacionados fora desta pasta

- [`../../ESTADO.md`](../../ESTADO.md) — estado do projeto e plano em fases.
- [`../../00-MAPA-DE-PERSPECTIVAS-E-CONFLITOS.md`](../../00-MAPA-DE-PERSPECTIVAS-E-CONFLITOS.md) — as duas perspectivas e os 5 conflitos.
- [`../decisoes.md`](../decisoes.md) — ADRs 01 a 08.
- [`../novos-motores-e-diretrizes-gdocs.md`](../novos-motores-e-diretrizes-gdocs.md) — triagem dos 6 Google Docs.
- [`../protocolo-controle-claude.md`](../protocolo-controle-claude.md) — 5 Travas e gabarito de prompts.
- [`../estudo.md`](../estudo.md) — estrutura Entra → Processa → Sai.
