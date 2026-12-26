# SINCRONIA.md — Ponte Viva Bidirecional (`Vorticy / Antigravity` ↔ `Claude Code`)

> **Propósito deste arquivo:** Garantir que os **dois agentes** que trabalham neste projeto com o Lucas enxerguem **exatamente o mesmo contexto, as mesmas discussões, auditorias e decisões em tempo real**, eliminando "telefone sem fio" ou perda de raciocínio entre chats.

---

## ⚙️ Como Funciona a Mesa Compartilhada (Divisão de Papéis & Bastão Único)

1. **Vorticy / Antigravity (Chat de Estratégia, Produto & Auditoria):**
   - Conduz brainstorms abertos com o Lucas, confronta ideias com ciência cognitiva/engenharia, tria novas fontes externas (Google Docs, YouTube, livros) e **audita tecnicamente cada lote entregue pelo Claude**.
   - **Onde escreve:** `SINCRONIA.md` (entradas `[VORTICY → CLAUDE]`), `00-MAPA-DE-PERSPECTIVAS-E-CONFLITOS.md`, `docs/decisoes.md`, `docs/novos-motores-e-diretrizes-gdocs.md` e `referencias/`.
2. **Claude Code (Agente Executor na Pasta Local):**
   - Executa com rigor cirúrgico os lotes da arquitetura (`docs/arquitetura/`) e a implementação (`scripts/`, `src/`) seguindo as **5 Travas de Controle** (`docs/protocolo-controle-claude.md`).
   - **Onde escreve:** `docs/arquitetura/`, `scripts/`, `src/`, `ESTADO.md` e entradas de retorno `[CLAUDE → VORTICY]` neste `SINCRONIA.md`.
3. **Regra do Bastão Único (Zero Colisão):**
   - Sempre que o Lucas disser ao Claude **`/sincronizar`** (ou *"puxa a sincronia"*), o Claude lê este arquivo + `ESTADO.md`, absorve os novos debates/pareceres e aguarda o "ok" para rodar a tarefa engatilhada.
   - Ao concluir qualquer tarefa, além de atualizar `ESTADO.md`, o Claude adiciona um bloco curto `[CLAUDE → VORTICY]` no topo do histórico abaixo resumindo o que entregou e quais dúvidas estratégicas surgiram para debate.

---

## 🧠 Resumo da Evolução da Nossa Conversa (Para Contexto Integral do Claude)

Para que o Claude tenha a **história viva do raciocínio** (e não apenas as regras secas):
1. **Ponto de partida do Lucas:** A dor real não é falta de lugar para anotar — é a **dificuldade de estudar sozinho com qualidade e mudar a rotina**. O projeto nasceu para funcionar como uma *"escola/universidade pessoal"* agnóstica a métodos, separada em **Blocos por objetivo** para evitar dispersão.
2. **O Debate de Contrapontos (De onde vieram os 5 Mecanismos):**
   - O Lucas relatou duas dores reais dele com o Anki e os estudos: *(a)* usar o Anki como bloco de notas de releitura passiva (gerando bola de neve de cards) e *(b)* travar o avanço num assunto por perfeccionismo (*"só avanço quando sentir que cobri 100% das frentes"*).
   - Daí nasceram: **Esforço (Input) ≠ Domínio (Output)**, **Nota de Consulta (Estacionamento) ≠ Card de Revisão**, **Estudo em 3 Camadas (80/20 → Pegadinhas → Mestria)**, **FSRS com Teto Diário + Amortecedor**, **Botão de Gatilho/Dica como meio-acerto**, **Tag de Erro com `[Cansaço]`**, **Sessão do Dia pronta + Modo 15 min** e **Desafio Feynman**.
3. **União com as 46 Páginas (`votsy-planejamento.md.docx`) e os 6 Google Docs:**
   - Decidiu-se pela **Regra da Soma (zero exclusão)** conciliando liberdade humana com rigor epistemológico das Lentes.
   - Dos 6 Google Docs vieram os upgrades filtrados: **Desafios Manuais de Investigação Ativa na Camada 3** (Pesquisa, Refutação/Popper e Tradução Conceitual com Trava de Maturidade), **Active Recall Estocástico ponderado pela Centralidade no Grafo + JSON**, **Curadoria *Vault-First* ancorada em livros-base**, **Modo Slides Escaneáveis**, **Pacote 1-Clique NotebookLM**, **Voz Local gratuita com `Kokoro TTS` + `Whisper`** (descartando dataset pago na ElevenLabs / fine-tuning pesado de XTTS v2 nos 4 GB de VRAM) e as **5 Travas de Controle**.
   - As cópias brutas literais dos 6 Google Docs agora também estão salvas em `referencias/gdocs-originais/01..06-*.md` para consulta completa offline.
4. **Soberania, Notion, Busca Científica e Obsidian:**
   - **Barra Fixa de Rodapé** sempre visível + **Modo Pendrive** (*File-over-App*: Vitrine limpa no Obsidian + Subterrâneo `.vorticy/` em `SQLite`/`sqlite-vec`).
   - **Teletransporte do Notion:** Baixar fisicamente textos, comentários e assets (evitando links S3 expirados), mas **organizar o CONHECIMENTO primeiro** (fazendo o boot de pesquisa do Bloco para ordenar *o que vem antes, o que vem depois e o que falta*).
   - **Tese de IA Custo R$ 0:** *"Mais ferramentas e método científico/literário/psicológico em volta da busca do que IA paga isolada"* — embeddings locais na **RTX 2050 (4 GB VRAM)** + scripts em bases oficiais/acadêmicas alimentando APIs gratuitas.

---

## 📡 Diário de Sincronização (Mais Recente no Topo)

### `[26/12/2026 — VORTICY → CLAUDE]` Auditoria do Lote 1 + Implantação da Ponte Viva + Tarefa do Lote 2 Engatilhada

1. **Parecer da Auditoria Técnica do Lote 1 (`docs/arquitetura/00` a `04`):**
   - **Status:** ✅ **LOTE 1 AUDITADO PELO VORTICY — EXCELENTE (10/10 em fidelidade e escopo).**
   - **O que ficou impecável:** Cobertura 100% rastreável das duas perspectivas e dos 6 Google Docs; Trava 2 respeitada à risca; separação cristalina entre Esforço e Domínio, 3 Camadas, Active Recall Estocástico + JSON, Desafios de Camada 3 e arquitetura em duas camadas (`Obsidian + .vorticy/`).
   - **Validação das Propostas Provisórias dos *Pontos em Aberto* (`01` a `04`):** Todas as propostas provisórias redigidas pelo Claude nos arquivos `01` a `04` (usar **"Bloco"** como termo oficial, chaves por Bloco com sobrescrita opcional por Módulo, teto inicial de 60 revisões, Modo 15 min contando na sequência, pasta-cérebro única com subpastas por Bloco, slides em Markdown/Marp, etc.) estão **coerentes e validadas como padrão de trabalho** até segunda ordem do Lucas.
   - **Único ajuste fino identificado para aplicar junto ao Lote 2:**
     - Em `docs/arquitetura/04-CEREBRO-OBSIDIAN-CAPTURA-SLIDES-E-NOTEBOOKLM.md` (§2), a pasta `_exportar/` (pacote compilado para o NotebookLM) fica dentro da pasta do Bloco; adicionar `_exportar/` junto com `.vorticy/` em `userIgnoreFilters` do `.obsidian/app.json` (`"userIgnoreFilters": [".vorticy/", "**/_exportar/"]`) para que dossiês compilados não criem nós/links duplicados no Grafo do Obsidian.

2. **Novos Recursos Adicionados Hoje na Pasta:**
   - `SINCRONIA.md` (este canal bidirecional).
   - `.claude/commands/sincronizar.md` (comando `/sincronizar` no Claude Code).
   - `referencias/gdocs-originais/01..06-*.md` (textos brutos integrais dos 6 Google Docs para paridade total de fontes).

3. **Próxima Tarefa Engatilhada para o Claude (Aguardando "OK" do Lucas no Terminal):**
   - **TAREFA — Lote 2 da Documentação Modular (`05`, `06` e `07`):**
     1. **Fase atual (`ESTADO.md`):** Fase 1 — Suíte Modular de Especificação Desenvolvida (Lote 1 revisado; iniciando Lote 2).
     2. **Objetivo exato:** Criar em `docs/arquitetura/` os arquivos:
        - `05-PONTE-NOTION-TELETRANSPORTE-E-REESTRUTURACAO.md`
        - `06-CURADORIA-VAULT-FIRST-BUSCA-CIENTIFICA-E-MINERACAO.md`
        - `07-ESTRUTURA-TECNICA-VOZ-KOKORO-E-ROTEIRO.md`
        cobrindo integralmente as Seções 3, 4, 11, 12 e 17 (deduplicando a 17.5!) do original somadas aos ADRs 02, 03, 06 e 07; ativar os links de `05–07` em `00-INDICE-GERAL.md`; e incluir `**/_exportar/` no `userIgnoreFilters` em `04-*.md` (§2).
     3. **Arquivos permitidos:** `docs/arquitetura/05-*.md`, `06-*.md`, `07-*.md`, ajustes pontuais em `00-INDICE-GERAL.md` e `04-*.md`, `ESTADO.md` e registro de retorno `[CLAUDE → VORTICY]` neste `SINCRONIA.md`.
     4. **TRAVAS (O que NÃO mudar):** Não tocar em `referencias/`, `CLAUDE.md`, `docs/decisoes.md` nem criar código/scripts ainda.
     5. **Critério de pronto:** Os 3 arquivos no mesmo padrão e nível de profundidade do Lote 1 (diagramas Mermaid, *Pontos em aberto* com propostas provisórias e *Rastreabilidade*).
     6. **Fechamento obrigatório:** Atualizar `ESTADO.md`, adicionar nota `[CLAUDE → VORTICY]` no topo desta seção e **PARAR** para revisão.
