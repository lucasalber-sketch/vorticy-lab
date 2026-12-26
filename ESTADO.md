# ESTADO.md — Handover & Plano Mestre de Execução (Vorticy Lab)

> **Documento Vivo de Continuidade:** Sincroniza o estado do projeto para execução controlada pelo **Claude Code** sob o protocolo de `docs/protocolo-controle-claude.md`. Sempre leia ao iniciar e atualize ao concluir cada tarefa.

---

## 📌 Status Atual (26/12/2026)
- **Autoria Oficial Consolidada:** **Vinicius Losi** e **Lucas**.
- **Fase Atual:** **FASE 1 em andamento.** Lucas escolheu **arquitetura primeiro**, em lotes revisáveis, sem protótipo em paralelo (PARE 1 respondido).
- **Lote 1 entregue em `docs/arquitetura/` e AUDITADO em `SINCRONIA.md`:** `00-INDICE-GERAL.md` até `04-CEREBRO-OBSIDIAN-CAPTURA-SLIDES-E-NOTEBOOKLM.md` revisados com parecer 10/10 pelo Vorticy (propostas provisórias validadas + 1 ajuste fino em `04` §2 para incluir `**/_exportar/` no `userIgnoreFilters` junto ao Lote 2).
- **Ponte Viva Bidirecional implantada (`26/12/2026`):** Criados `SINCRONIA.md`, o comando `/sincronizar` (`.claude/commands/sincronizar.md`) e as cópias brutas integrais dos 6 Google Docs em `referencias/gdocs-originais/` para paridade 100% entre os dois agentes.
- **Próximo passo:** 🛑 Bastar rodar **`/sincronizar`** no Claude Code e dar o OK para iniciar o **Lote 2 (`05`, `06`, `07`)**, já engatilhado em `SINCRONIA.md`.
- **Repositório Git Remoto Configurado:** `https://github.com/lucasalber-sketch/vorticy-lab.git`

---

## 🗂️ Inventário Completo da Pasta Oficial

| Arquivo / Pasta | Papel no Projeto |
| :--- | :--- |
| `CLAUDE.md` | Instrução automática de boot, ordem de leitura e as 5 Travas Inegociáveis. |
| `docs/protocolo-controle-claude.md` | **Governança do Agente:** As 5 Travas detalhadas, Gabarito Pré-Envio de Prompts (6 itens) e Prompts Prontos de Partida. |
| `ESTADO.md` | Este arquivo: status, mapa de limpeza das 46 páginas e Plano Mestre atualizado (Fases 1 a 4). |
| `00-MAPA-DE-PERSPECTIVAS-E-CONFLITOS.md` | União da Perspectiva A + Perspectiva B + Seção 8 (convergência dos 6 Google Docs) e resolução dos 5 conflitos. |
| `docs/novos-motores-e-diretrizes-gdocs.md` | Especificação filtrada dos novos motores: **Desafios de Investigação Ativa (Camada 3)**, **Active Recall Estocástico (JSON + Grafo)**, **Curadoria *Vault-First***, **Modo Slides + Pacote NotebookLM** e **Voz Local (`Kokoro TTS` + `Whisper`)**. |
| `docs/estudo.md` | Arquitetura funcional `Entra → Processa → Sai`, degraus de evolução e restrições. |
| `docs/arquitetura/` | Suíte modular da FASE 1, gerada em lotes. Lote 1 (00–04) entregue para revisão. |
| `docs/decisoes.md` | Registro formal de decisões arquiteturais (**ADRs 01 a 08**). |
| `referencias/votsy-planejamento-original.md` | Conversão integral em Markdown das 46 páginas de `votsy-planejamento.md.docx` (694 linhas). |
| `referencias/mineracao-ciencia-livros-ferramentas.md` | Repertório de neurociência (Huberman, Eslen, PERIO), livros (Adler, *Make It Stick*, Oakley, Kahneman) e ferramentas. |
| `referencias/pegasus-v2-docs/` | *(Fora do escopo — ignorado pelo Git)* Backup seguro de documentação de outro projeto para não poluir a raiz. |
| `votsy-planejamento.md.docx` | Documento Word original preservado intacto. |

---

## 🔍 Mapa de Limpeza de `referencias/votsy-planejamento-original.md`
*(Guia para não propagar duplicações de formatação do Word original ao escrever a documentação modular)*

1. **4 Blocos Duplicados para Fundir (preservando sempre a versão mais completa):**
   - *Seção 5 (Ciências Humanas):* O fim da seção repete um rascunho anterior; manter a versão completa com subanálises de Artes e Literatura.
   - *Seção 13 (Integração de Novas Disciplinas):* Bloco repetido duas vezes idênticas em sequência.
   - *Protocolo de Acesso Rápido e Leitura Densa (numerado como `"8"` duas vezes após Computação):* Fundir as duas redações mantendo Humanas + Exatas/Física + Fontes Primárias.
   - *Seção 17.5 (Fluxo End-to-End da Mineração):* Subitens `5.1` a `5.4` duplicados no final (aproveitar o fluxograma Mermaid da 2ª ocorrência).
2. **2 Seções com Numeração Fora de Ordem no Meio do Texto:**
   - `6. Lente de Computação e Programação` e `8. Protocolo de Acesso Rápido e Leitura Densa` (posicionadas após a Seção 13) são capítulos legítimos das 18 seções e ganham numeração própria na suíte modular.
3. **Decisões Já Resolvidas Pelos Novos Documentos:**
   - **Autoria oficial:** Confirmada como **Vinicius Losi e Lucas**.
   - **Voz no MVP:** `Whisper` (STT) + **`Kokoro TTS`** local gratuito (descartando dataset pago ElevenLabs / treino pesado de `XTTS v2` nos 4 GB de VRAM).

---

## 🗺️ Plano Mestre de Execução Controlada (Com Pontos `PARE`)

### FASE 1 — Suíte Modular de Especificação Desenvolvida (`docs/arquitetura/`)
Desenvolver em lotes revisáveis (4 a 5 arquivos por tarefa via Gabarito de Prompt) os **19 documentos definitivos** do sistema:

- **Lote 1 (Fundação, Rotina e Cérebro Portátil):**
  - `00-INDICE-GERAL.md` — Mapa mestre navegável e governança.
  - `01-VISAO-GERAL-PROPOSITO-E-DEGRAUS.md` — Propósito, autoria e evolução (Uso Próprio → Amigos → Comunidade Web).
  - `02-PILARES-TRIADE-E-ENTRADAS-POR-OBJETIVO.md` — Pilares, Tríade (*Registro, Visualização, Interação*) e Interface Geral → Entradas/Blocos.
  - `03-MOTOR-DE-ROTINA-ACTIVE-RECALL-ESTOCASTICO-E-DESAFIOS.md` — Ciclo contínuo, Sessão do Dia, Modo 15 min, 3 Camadas, **Active Recall Estocástico (FSRS + Centralidade no Grafo + Contrato JSON)**, Calibração de Confiança, Gatilho/Dica, Feynman e **Desafios Manuais de Investigação Ativa com Trava de Maturidade (Camada 3)**.
  - `04-CEREBRO-OBSIDIAN-CAPTURA-SLIDES-E-NOTEBOOKLM.md` — Vitrine Obsidian (`.md`, `.canvas`, `[[Wikilinks]]`, `assets/`), Subterrâneo `.vorticy/` (`SQLite` + `sqlite-vec`/`LanceDB`), Modo Pendrive, Barra Fixa de Rodapé, **Modo Slides Escaneáveis**, **Exportador 1-Clique NotebookLM**, produção autoral e adaptador futuro `PostgreSQL + pgvector`.
- **Lote 2 (Ingestão, Curadoria Unificada, Voz e Stack):**
  - `05-PONTE-NOTION-TELETRANSPORTE-E-REESTRUTURACAO.md` — Extração completa do Notion (texto, comentários, download físico de assets + manifesto) e reorganização curricular guiada pelo conhecimento.
  - `06-CURADORIA-VAULT-FIRST-BUSCA-CIENTIFICA-E-MINERACAO.md` — Consulta *Vault-First*, triangulação por livros-base, método científico/literário/psicológico anti-falácia, travas de admissão, Tiers STS, tradução *Dual-Term*, meia-vida e orquestração `RTX 2050 4GB + Scripts + APIs Gratuitas`.
  - `07-ESTRUTURA-TECNICA-VOZ-KOKORO-E-ROTEIRO.md` — Stack pragmática, módulo de voz local custo R$ 0 (`Whisper` + `Kokoro TTS`) e roadmap executável.
- **Lote 3 (Motores de Síntese e Lentes Disciplinares — Parte 1):**
  - `08-LENTE-CIENCIAS-HUMANAS.md`
  - `09-LENTE-CIENCIAS-EXATAS-E-SANDBOX.md`
  - `10-LENTE-BIOLOGIA-SISTEMICA.md`
  - `11-LENTE-GEOGRAFIA-INTEGRADORA.md`
- **Lote 4 (Lentes Disciplinares — Parte 2 & Motores Cognitivos):**
  - `12-LENTE-COMPUTACAO-E-PROGRAMACAO.md`
  - `13-LENTE-CONCURSOS-PUBLICOS-E-DIREITO-BIPARTIDO.md`
  - `14-LEITURA-DENSA-FONTES-PRIMARIAS-E-DOMINIO-DE-LIVROS.md`
  - `15-GRAFO-VIVO-E-INTEGRACAO-DE-NOVAS-DISCIPLINAS.md`
  - `16-DIAGNOSTICO-DE-INTERACAO-E-TELEMETRIA-PEDAGOGICA.md`
  - `17-MOTOR-DE-AUTOQUESTIONAMENTO-PRE-SINTESE.md`

> 🛑 **PARE 1:** ✅ Respondido — Lucas escolheu executar a **Fase 1 lote a lote**, com revisão ao fim de cada lote, antes de qualquer protótipo.
>
> **Progresso:** Lote 1 (00–04) ✅ entregue para revisão · Lote 2 (05–07) ⏳ · Lote 3 (08–11) ⏳ · Lote 4 (12–17) ⏳

---

### FASE 2 — Núcleo Operacional do Cérebro & Scripts do Bloco (Dogfooding Local)
1. **2.1 — Inicializador do Vault Portátil (`Obsidian + .vorticy/`):** Estrutura de diretórios, `.obsidian/app.json` ocultando `.vorticy/`, banco `SQLite` (incluindo schema JSON do *Active Recall Estocástico*, grafo tipado e manifesto Notion) e rotina de backup atômico anti-perda.
2. **2.2 — Boot do Bloco & Curadoria *Vault-First*:** Consulta local primeiro → coleta em bases confiáveis (livros-base, OpenAlex, SciELO, Planalto, transcrições) → embeddings locais na `RTX 2050` → travas de admissão STS.
3. **2.3 — Teletransporte do Notion & Reorganização Curricular:** Importação real de uma pasta do Notion (texto, comentários, download físico de assets + manifesto) e geração da árvore *"O que aproveitar / O que vem antes e depois / Lacunas"* + notas `.md` e `.canvas` no Obsidian.
4. **2.4 — Empacotadores Rápidos:** Gerador de **Slides Markdown Escaneáveis** e **Dossiê 1-Clique para NotebookLM** a partir de qualquer Bloco curado.

> 🛑 **PARE 2:** Validar com 1 Bloco real de estudo antes de subir interface gráfica completa.

---

### FASE 3 — Mesa de Estudo Ativo & Voz Local (`Kokoro TTS` + `Whisper`)
1. **Interface Geral & Interna do Bloco + Barra Fixa de Rodapé** (captura local-first + sync opcional Notion).
2. **Sessão Diária, Active Recall Estocástico & Desafios de Camada 3:** Botão *"Iniciar Sessão de Hoje"*, *Modo 15 min*, fila FSRS + peso de centralidade do grafo, calibração de confiança, dica/gatilho, Feynman e **Desafios Manuais de Pesquisa/Refutação/Tradução com Motor Auditor**.
3. **Voz Mãos-Livres Custo R$ 0:** Captura `Whisper` + leitura fluida com **`Kokoro TTS`** local.
4. **Renderizadores Declarativos das Lentes:** `React Flow` (sincronizado com `.canvas`), `Mermaid`, Trilho Bipartido de Lei Seca, Modo Slides e *Sandbox Matemático* com sliders.

---

### FASE 4 — Compartilhamento Leve (Amigos) & Escala Web (`PostgreSQL + pgvector`)
1. Exportação/importação de Blocos e baralhos JSON estocásticos entre amigos sem servidor.
2. Adaptador `PostgreSQL + pgvector` para camada comunitária gratuita na web + experimentos opcionais pós-MVP (ex.: clonagem zero-shot `XTTS v2` com voz própria).
