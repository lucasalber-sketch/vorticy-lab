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
