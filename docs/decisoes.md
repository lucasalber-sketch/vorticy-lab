# Registro de Decisões Arquiteturais — Vorticy Lab

> Cada escolha tecnológica e estrutural registrada com contexto, alternativa considerada e justificativa prática.

---

## ADR-01 — Cérebro de Conhecimento: Vitrine Obsidian + Subterrâneo `.vorticy/`
- **Parte:** Armazenamento de conhecimento, grafo, busca vetorial e portabilidade ("Modo Pendrive").
- **Escolha:** Pasta portátil única compatível com **Obsidian** (`.md` + YAML + `[[Wikilinks]]` + `.canvas` + `assets/`) para o conhecimento curado, combinada com subpasta oculta **`.vorticy/`** contendo banco embarcado (**`SQLite` + `sqlite-vec` / `LanceDB`**) para o estoque bruto de fontes mineradas, vetores, FSRS, telemetria e backups.
- **Alternativa mantida para Fase 4 (Web):** **`PostgreSQL + pgvector`** (especificado na Seção 15 do documento original) permanece documentado como camada de servidor para a abertura Web/Comunidade, conectado via adaptador de persistência.
- **Porquê:**
  1. Permite carregar o cérebro inteiro num pendrive ou nuvem pessoal sem exigir Docker/PostgreSQL instalado em cada máquina.
  2. Impede que centenas de fontes brutas coletadas no boot do Bloco poluam o Grafo do Obsidian ("bola de pelos").
  3. Garante soberania total dos dados e zero custo de servidor no uso próprio.

---

## ADR-02 — Divisão de Trabalho de IA na Máquina Local (RTX 2050 4 GB VRAM + APIs Gratuitas)
- **Parte:** Motor de busca científica, curadoria, embeddings e síntese pelas Lentes.
- **Escolha:** Arquitetura híbrida **"Scripts & Ferramentas Fortes em Volta da Busca"**:
  - **Local (CPU + RTX 2050 4 GB):** Coletores determinísticos (APIs acadêmicas/oficiais), extração/transcrição (`youtube-transcript-api` + Whisper local reaproveitável do `mcp-app-diversas`) e **Embeddings/Reranking locais** (~0,6–1,2 GB VRAM). *(Nota empírica da máquina em 17/12/2026: modelos locais `3B` no Ollama cabem na VRAM, mas tendem a copiar exemplos do prompt em tarefas complexas de catalogação — portanto não devem carregar sozinhos a síntese pedagógica pesada).*
  - **APIs Gratuitas Plugadas (Groq, Gemini Free, NVIDIA NIM, etc.):** Recebem os trechos já filtrados, verificados e ancorados pelos scripts locais para realizar o cruzamento curricular, autoquestionamento pré-síntese e avaliação Feynman.
- **Porquê:** Entrega qualidade igual ou superior a IAs pagas sem mensalidade e sem travar os 4 GB de VRAM da placa de vídeo.

---

## ADR-03 — Ponte com o Notion: Teletransporte Físico + Reorganização pelo Conhecimento
- **Parte:** Migração de estudos prévios do Notion e barra fixa de captura rápida.
- **Escolha:**
  1. **Na importação (Teletransporte):** Baixar textos, hierarquia, comentários e **baixar fisicamente todos os assets** para `assets/` local com manifesto de origem/descrição (pois URLs S3 da API do Notion expiram em ~1 hora), preservando o original em `_importado-notion/` e reorganizando a grade pela árvore real do conhecimento após o boot de pesquisa do Bloco.
  2. **Na captura rápida (Barra de Rodapé):** Regra *Local-First + Sync Assíncrono* — grava instantaneamente no arquivo local antes de espelhar para o Notion.
- **Porquê:** Elimina risco de links quebrados ou perda de notas por falha de rede/API, ao mesmo tempo que transforma anotações antigas desorganizadas em trilha estruturada.

---

## ADR-04 — Conciliação das Duas Perspectivas (Rigor para a IA, Liberdade para o Humano)
- **Parte:** Convivência entre os Gates/Lentes rígidos (Perspectiva B — Word) e a rotina flexível agnóstica a métodos (Perspectiva A — Conversa).
- **Escolha:**
  - *Gates de Autoquestionamento* são obrigatórios para a geração da IA, mas alertas de pré-requisitos frágeis atuam como **recomendação de 1 clique**, nunca bloqueando o estudante.
  - *Visibilidade do Grafo Interdisciplinar* adapta-se ao modo do Bloco (*recolhido em 2º plano no Modo Prova; expandido no Modo Imersão*).
  - *Escopo de Fontes* selecionável por Bloco: `[Fechado na Minha Base]` vs. `[Enriquecido por Mineração Científica]`.
  - *Densidade Progressiva:* 1º contato enxuto na Camada 1 (80/20) para destravar o avanço; densidade máxima nas Camadas 2 e 3.

---

## ADR-05 — Active Recall Estocástico Ponderado pelo Grafo + Desafios Manuais na Camada 3
- **Parte:** Retenção ativa de longo prazo e validação de mestria profunda.
- **Escolha:**
  1. Unificar o agendador **FSRS (com teto diário anti-bola de neve)** ao modelo de **Active Recall Estocástico**, ponderando a fila por *(a) erro/hesitação/confiança*, *(b) intervalo FSRS* e *(c) centralidade do nó no Grafo Vivo* (protegendo pré-requisitos), serializado em contrato JSON estrito portável entre UI e Obsidian.
  2. Reservar a **Camada 3 (Mestria)** — protegida por **Trava de Maturidade** — para os **Desafios de Investigação Ativa** (*Pesquisa Cruzada*, *Refutação Teórica/Falseabilidade* e *Tradução Conceitual*), nos quais o estudante redige a síntese manualmente e o motor atua como Auditor Crítico.
- **Porquê:** Impede que a IA pense no lugar do aluno nos níveis avançados, evita memorização mecânica da ordem de flashcards e blinda os conceitos-alicerce do grafo.

---

## ADR-06 — Estratégia Pragmática de Voz Local (`Kokoro TTS` + `Whisper`, sem Treino Sintético ElevenLabs)
- **Parte:** Síntese e captura de voz no sistema de estudos.
- **Escolha:** Utilizar **`Whisper`** (STT local ou Groq gratuito) + **`Kokoro TTS`** (~82M parâmetros, open-source Apache 2.0, baixíssimo consumo de VRAM/CPU) + fallback Web Speech Neural `pt-BR`. Rejeitar no MVP o pipeline de geração paga de dataset sintético via ElevenLabs para fine-tuning local de `XTTS v2` (mantendo inferência zero-shot `XTTS v2` com voz própria apenas como experimento opcional de Fase 4+).
- **Porquê:** Evita violação de Termos de Serviço da ElevenLabs, mantém custo R$ 0, roda em tempo real na **RTX 2050 (4 GB VRAM)** e impede que o projeto desvie semanas treinando modelos de áudio antes de consolidar o motor de estudos.

---

## ADR-07 — Curadoria *Vault-First*, Modo Slides Escaneáveis e Ponte de Exportação NotebookLM
- **Parte:** Eficiência de busca, formatos visuais de revisão e interoperabilidade.
- **Escolha:**
  1. **Consulta *Vault-First* + Livros-Base:** Consultar primeiro o cérebro consolidado no Obsidian/`.vorticy/` antes de ir à web; ancorar novos blocos prioritariamente em livros/obras canônicas triangulados com papers e filtrados por travas automáticas de admissão.
  2. **Modo Slides & Pacote NotebookLM:** Gerar slides visuais escaneáveis (sem paredes de texto) a partir de módulos curados e oferecer exportação 1-clique de dossiê formatado para uso complementar no Google NotebookLM (ex.: *Audio Overviews* gratuitos).
- **Porquê:** Reduz ruído e chamadas desnecessárias na web, acelera revisão visual e soma forças gratuitas externas sem aprisionar dados.

---

## ADR-08 — Governança de Execução de Agentes (Gabarito de Prompts + 5 Travas)
- **Parte:** Controle de desenvolvimento com o Claude Code.
- **Escolha:** Instituir o protocolo obrigatório em `docs/protocolo-controle-claude.md` (Gabarito Pré-Envio de 6 itens + 5 Travas de Execução + atualização obrigatória de `ESTADO.md` com paradas `PARE`).
- **Porquê:** Garante previsibilidade total, escopo estrito por tarefa e preservação da autoria e arquitetura originais (**Vinicius Losi e Lucas**).
