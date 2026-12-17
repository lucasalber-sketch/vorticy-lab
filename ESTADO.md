# ESTADO.md — Handover & Plano Mestre de Execução (Vorticy Lab)

> **Documento Vivo de Continuidade:** Sincroniza o estado do projeto entre o planejamento inicial e a execução prática pelo **Claude Code**. Sempre leia ao abrir e atualize ao fechar cada etapa.

---

## 📌 Status Atual (17/12/2026)
- **Fase Atual:** Ambiente preparado e contexto 100% unificado em Markdown. Pronto para o Claude Code capturar o projeto e iniciar sob orientação do Lucas.
- **Repositório Git Remoto Mapeado:** `https://github.com/lucasalber-sketch/vorticy-lab.git`

---

## 🗂️ Inventário do que já está preparado nesta pasta

| Arquivo | Papel |
| :--- | :--- |
| `CLAUDE.md` | Instrução de boot e regras inegociáveis para o Claude Code. |
| `ESTADO.md` | Este arquivo: diagnóstico, mapa de limpeza das 46 páginas e plano passo a passo. |
| `00-MAPA-DE-PERSPECTIVAS-E-CONFLITOS.md` | União completa da **Perspectiva A** (conversa de rotina, consistência, captura fixa, Notion, busca científica e Obsidian) com a **Perspectiva B** (as 18 seções do documento de 46 páginas) + resolução dos 5 conflitos. |
| `docs/estudo.md` | Consolidação `Entra → Processa → Sai`, objetivos em 3 degraus (uso próprio → amigos → web) e restrições. |
| `docs/decisoes.md` | ADRs 01 a 04 (Obsidian Vitrine + Subterrâneo `.vorticy/`, divisão RTX 2050 4GB + IAs gratuitas, Teletransporte Notion e conciliação de perspectivas). |
| `referencias/votsy-planejamento-original.md` | Extração **100% integral em Markdown** das 46 páginas de `votsy-planejamento.md.docx` (694 linhas). |
| `referencias/mineracao-ciencia-livros-ferramentas.md` | Repertório minerado de neurociência, livros fundamentais e ferramentas de mercado. |
| `votsy-planejamento.md.docx` | Arquivo Word original preservado intacto como backup documental. |

---

## 🔍 Diagnóstico de Limpeza do Arquivo `referencias/votsy-planejamento-original.md`
*(Mapa para o Claude não tropeçar nas falhas de formatação deixadas pelo modelo anterior no Word)*

1. **4 Blocos Duplicados para Unificar (sem perder detalhes da versão mais completa):**
   - **Seção 5 (Ciências Humanas):** O final da seção repete uma versão resumida anterior; manter a versão expandida (que inclui análise expressiva/estética/histórica de Artes e estilística/retórica/semântica de Literatura).
   - **Seção 13 (Protocolo de Integração para Novas Disciplinas):** Aparece colada duas vezes idênticas seguidas.
   - **Protocolo de Acesso Rápido e Leitura Densa (numerado como `"8"` duas vezes após Computação):** Duas redações quase gêmeas; fundir em um único capítulo mantendo o recorte específico de Humanas + Exatas/Física + Fontes Primárias.
   - **Seção 17.5 (Fluxo Operacional End-to-End da Mineração):** Os subitens `5.1` a `5.4` aparecem duplicados no fim do arquivo (a segunda ocorrência traz o fluxograma Mermaid).
2. **2 Seções Inéditas com Numeração Trocada no Meio do Arquivo:**
   - Após a Seção 13 duplicada, aparecem **`## 6. Motor de Síntese Multimodal e Lentes Analíticas — Lente de Computação e Programação`** e **`## 8. Protocolo de Acesso Rápido e Compilação Contínua para Leitura Densa, Textos Teóricos e Fontes Primárias`**. Ambas são seções oficiais (totalizando as **18 seções** do Word) e devem receber numeração própria limpa.
3. **Pontos Pendentes de Decisão Rápida com o Lucas (quando tocar nos respectivos arquivos):**
   - Grafia oficial do produto nos textos finais (`Vorticy` vs. `Votsy` dentro do repositório `vorticy-lab`) e padronização da nota de autoria (há duas versões no texto original).

---

## 🗺️ Plano Mestre de Execução (Para Seguir com o Lucas)

### FASE 1 — Suíte Modular de Documentação Desenvolvida (`docs/arquitetura/`)
Transformar cada seção do documento de 46 páginas + os motores novos da Perspectiva A em arquivos Markdown individuais, limpos, aprofundados e interligados:

- `00-INDICE-GERAL.md` — Mapa mestre navegável de toda a especificação.
- `01-VISAO-GERAL-PROPOSITO-E-DEGRAUS.md` — Propósito (mudança de rotina + domínio profundo) e evolução (Uso Próprio → Amigos → Comunidade Web).
- `02-PILARES-TRÍADE-E-ARQUITETURA-DE-ENTRADAS.md` — Pilares, Tríade (*Registro, Visualização, Interação*) e arquitetura Macro (Interface Geral anti-dispersão) → Micro (Entradas/Blocos).
- `03-MOTOR-DE-ROTINA-CONSISTENCIA-E-QUALIDADE.md` — *(Novo — Perspectiva A)* Ciclo contínuo, Sessão do Dia, Modo 15 min, Estudo em 3 Camadas, FSRS com teto diário, Gatilho/Dica, Calibração de Confiança, Tag de Erro/Cansaço e Desafio Feynman.
- `04-CEREBRO-PORTATIL-OBSIDIAN-E-CAPTURA-ONIPRESENTE.md` — *(Novo + Seções 10 e 15)* Vitrine Obsidian (`.md`, `.canvas`, `[[Wikilinks]]`, `assets/`), Subterrâneo `.vorticy/` (`SQLite` + `sqlite-vec`/`LanceDB`), Modo Pendrive, Barra Fixa de Rodapé, Backups Anti-Perda e adaptador futuro `PostgreSQL + pgvector`.
- `05-PONTE-NOTION-TELETRANSPORTE-E-REESTRUTURACAO.md` — *(Novo — Perspectiva A)* Extração completa do Notion (texto, comentários, download físico de assets + manifesto) e reorganização curricular guiada pelo conhecimento (*o que aproveitar, o que vem antes/depois, lacunas*).
- `06-PROTOCOLO-CIENTIFICO-DE-BUSCA-E-MULTI-IA.md` — *(Novo + Seções 11 e 17)* Boot de abertura do Bloco, método científico/literário/psicológico anti-falácia, whitelist/STS, tradução *Dual-Term*, meia-vida e orquestração `RTX 2050 4GB + Scripts + IAs Gratuitas`.
- `07-ESTRUTURA-TECNICA-STACK-E-ROTEIRO.md` — *(Seções 3 e 4)* Stack pragmática (local-first → web), contratos e roadmap em etapas realistas.
- `08-LENTE-CIENCIAS-HUMANAS.md` — *(Seção 5)* História, Filosofia, Sociologia, Artes e Literatura + mídias documentais reais.
- `09-LENTE-CIENCIAS-EXATAS-E-SANDBOX.md` — *(Seção 6)* Matemática, Física e Química em micro-módulos + Sandbox interativo declarativo.
- `10-LENTE-BIOLOGIA-SISTEMICA.md` — *(Seção 7)* Multinível (molecular ao ecossistema) + triangulação visual.
- `11-LENTE-GEOGRAFIA-INTEGRADORA.md` — *(Seção 8)* Fundação física/abiótica e síntese multidirecional.
- `12-LENTE-COMPUTACAO-E-PROGRAMACAO.md` — *(Seção "6-extra")* Formalismo Big-O, visualização de estruturas de dados/estado e bibliografia canônica.
- `13-LENTE-CONCURSOS-PUBLICOS-E-DIREITO-BIPARTIDO.md` — *(Seção 9)* Métricas Pareto/Toxicidade, Resumos Camaleônicos, Direito Bipartido (Lei Seca vs. Doutrina/Juris), Português, RLM, Adm, TI e Dossiê Geopolítico.
- `14-LEITURA-DENSA-FONTES-PRIMARIAS-E-DOMINIO-DE-LIVROS.md` — *(Seção "8-extra" + Mortimer Adler)* Compilação contínua, leitura paralela de fontes primárias e método Analítico/Sintópico para virar especialista em livros.
- `15-GRAFO-VIVO-E-PROTOCOLO-NOVAS-DISCIPLINAS.md` — *(Seções 10 e 13)* Nós, arestas tipadas, pontes *Human-in-the-Loop* e protocolo em 4 fases para novas áreas.
- `16-DIAGNOSTICO-DE-INTERACAO-E-TELEMETRIA-PEDAGOGICA.md` — *(Seção 14)* Sinais de dúvida/latência, rastreamento de pré-requisitos frágeis e ajuste não-bloqueante do SRS.
- `17-MOTOR-DE-AUTOQUESTIONAMENTO-PRE-SINTESE.md` — *(Seção 16)* Contrato interno e gates epistemológicos por disciplina antes da geração.

> 🛑 **PARE 1:** Confirmar com o Lucas se ele quer gerar essa suíte modular `docs/arquitetura/` primeiro (em lotes revisáveis) ou se prefere ir direto para um protótipo prático em paralelo.

---

### FASE 2 — Núcleo Operacional do Cérebro & Scripts do Bloco (Primeiro Entregável Prático)
Construir o motor subterrâneo enxuto que já resolve a dor real de estudo no PC do Lucas:
1. **Inicializador de Vault Portátil (`Obsidian + .vorticy/`):** Cria a estrutura limpa do cérebro com `.obsidian/app.json` ignorando `.vorticy/`, banco `SQLite` local e rotina de backup automático anti-perda antes de qualquer escrita.
2. **Script de Boot do Bloco & Busca Científica:** Coleta fontes confiáveis (OpenAlex, SciELO, Planalto, Wikipedia/Wikimedia, transcrições via `mcp-app-diversas`), indexa embeddings locais na `RTX 2050` e aplica o protocolo científico/literário via API gratuita.
3. **Script de Teletransporte do Notion:** Puxa uma página/pasta real do Notion do Lucas (texto, comentários, assets físicos + manifesto), cruza com o Hub do Bloco e gera o diagnóstico *"O que já tem / Ordem certa (antes → depois) / Lacunas"* + notas `.md` e mapa `.canvas` no Obsidian.

> 🛑 **PARE 2:** Testar em **1 Bloco real de estudo do Lucas** (dogfooding) antes de construir interface pesada.

---

### FASE 3 — Mesa de Estudo Ativo (Interface Vorticy sobre a Pasta Portátil)
1. **Interface Geral & Interface Interna do Bloco** + **Barra Fixa de Rodapé** (captura instantânea ancorada ao trecho + sync opcional Notion).
2. **Motor de Rotina Diária:** Botão *"Iniciar Sessão de Hoje"*, *Modo 15 min*, fila **FSRS** com teto diário, calibração de confiança, botão de gatilho/dica e *Desafio Feynman* (texto/voz).
3. **Renderizadores Declarativos das Lentes:** Quadros comparativos, Trilho Bipartido de Lei Seca, diagramas `Mermaid`, grafo `React Flow` (compatível com `.canvas`) e *Sandbox Matemático* com sliders.

---

### FASE 4 — Compartilhamento Leve (Amigos) & Escala Web (`PostgreSQL + pgvector`)
1. Empacotamento/importação de Blocos portáteis para amigos testarem sem custo de servidor.
2. Adaptador `PostgreSQL + pgvector` e camada gratuita comunitária na web quando validado.
