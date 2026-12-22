# Estudo do Projeto — Vorticy Lab

> Documento estruturado conforme o fluxo `estudar → estruturar → escolher ferramentas` (`../mcp-app-diversas/knowledge/INICIAR-PROJETO.md`), consolidando as duas perspectivas do projeto sem excluir nenhuma ideia.

---

## 1. Objetivo e Propósito
- **O que existe no fim que não existe hoje:** Uma **"universidade pessoal" adaptativa e portátil** que une **mudança de rotina e consistência diária** com um **motor de síntese multimodal por lentes disciplinares** e um **cérebro de conhecimento vivo compatível com Obsidian**.
- **Para quem (em 3 degraus):**
  1. **Uso Próprio Primeiro (Dogfooding):** Resolver a própria rotina de estudos, teletransportar e organizar pastas existentes do Notion, montar blocos profundos de conhecimento a custo operacional R$ 0 e sem criar peso de manutenção.
  2. **Círculo Próximo / Amizade:** Compartilhar a ferramenta ou pacotes/trilhas portáteis com amigos e pessoas próximas de forma simples.
  3. **Comunidade Aberta (Web Gratuita):** Disponibilizar trilhas, guias e o motor de estudo de forma gratuita e sustentável na web.

---

## 2. Por Que Agora (Evidências & Dores Reais)
- **Dor 1 — Estudo passivo e falta de estrutura:** Quem estuda sozinho trava ao planejar, consome horas de PDF/aula com baixa retenção (ilusão de competência) ou abandona revisões espaçadas quando o Anki acumula centenas de cards.
- **Dor 2 — Acervo espalhado e fora de ordem:** Anotações valiosas já existem no **Notion** ou em PDFs soltos, mas sem ordem pedagógica (*o que vem antes / o que vem depois*) e sem detecção de lacunas.
- **Dor 3 — IAs genéricas tratam toda matéria igual:** Um chat comum entrega paredes de texto rasas tanto para Cálculo quanto para Direito Constitucional ou História, além de cair em narrativas enviesadas quando busca na web sem método científico.
- **Evidência de viabilidade na máquina atual:** Testes reais já validados no ecossistema local (`mcp-app-diversas` e `banco-de-imagens`) confirmam que scripts determinísticos + `SQLite`/`sqlite-vec` + embeddings locais na **RTX 2050 (4 GB VRAM)** combinados com IAs gratuitas via API entregam alta qualidade a custo zero.

---

## 3. Estrutura do Sistema (Entra → Processa → Sai)

### 3.1. Arquitetura Macro → Micro
- **Interface Geral (Hub Macro):** Gerencia os diferentes objetivos do usuário (**Entradas / Blocos**) com proteção anti-dispersão e visão de consistência.
- **Interface Interna do Bloco (Micro):** Ambiente focado exclusivamente naquele objetivo (ex.: *Concurso X*, *Economia*, *Cálculo*, *Dominar um Livro*, *Habilidade Prática*).

### 3.2. As 6 Grandes Partes do Motor (Fluxo Entra → Sai)

1. **Ponte de Teletransporte & Abertura de Bloco (`Entra: Notion / PDFs / Vídeos / Tema` → `Sai: Árvore do Conhecimento + Pasta Portátil`)**
   - Roda a **Rotina Padrão de Abertura de Bloco**: scripts coletam referências sólidas/oficiais para formar o **Hub Subterrâneo do Bloco**.
   - Se houver pasta do **Notion**, puxa textos, subpáginas, tabelas, comentários, baixa fisicamente os assets (evitando expiração de links) com manifesto de descrição/origem, cruza com o mapa real do tema e reorganiza **o conhecimento primeiro** (*o que aproveitar, o que vem antes, o que vem depois, o que falta*).
2. **Escudo de Busca Quase-Científica (`Entra: Dúvida ou Tópico` → `Sai: Fontes Curadas Tier 1–3 + Citações Ancoradas`)**
   - Barra estilo Google/Chat apoiada por scripts em bases oficiais/acadêmicas (OpenAlex, SciELO, Planalto, IBGE, BCB, documentação oficial) e filtrada por método científico, literário e psicológico (separando fato empírico de narrativa/corrente teórica, bloqueando falácias e estudos frágeis).
3. **Motor de Síntese por Lentes & Autoquestionamento (`Entra: Fontes do Hub` → `Sai: Módulo Multimodal em 3 Camadas`)**
   - Antes de gerar, aplica o *Gate de Autoquestionamento* (Contexto, Formalismo, Multimodalidade) e renderiza pela lente da matéria:
     - *Humanas* (contexto + mídias documentais reais),
     - *Exatas* (micro-módulos `Intuição → Demonstração → Prática` + Sandbox visual com sliders),
     - *Biologia* (multinível + esquemas/motion/imagens),
     - *Geografia* (lente integradora máxima),
     - *Computação* (Big-O + visualização de estruturas/estado),
     - *Concursos* (**Direito Bipartido**: Lei Seca vs. Doutrina/Jurisprudência + Resumos Camaleônicos + Pareto 80/20 + Pegadinhas),
     - *Leitura Densa & Domínio de Livros* (Mortimer Adler + fontes primárias).
4. **Cérebro Portátil em Duas Camadas (`Entra: Conhecimento Validado` → `Sai: Vault Obsidian Limpo + Índice `.vorticy/`)**
   - **Vitrine (Obsidian):** `.md` limpos, YAML, `[[Wikilinks]]`, quadros `.canvas` e `assets/` relativos (100% portátil em pendrive/nuvem).
   - **Subterrâneo (`.vorticy/`):** Estoque massivo de textos minerados, embeddings vetoriais, progresso e backups automáticos (oculto no Obsidian para não poluir o grafo).
5. **Barra Fixa de Registro Onipresente (`Entra: Nota rápida em qualquer ponto` → `Sai: Arquivo local + Sync opcional Notion`)**
   - Rodapé fixo na sessão permitindo capturar insights ancorados ao trecho exato de leitura e enviá-los para a pasta escolhida (local e/ou Notion), sempre salvando local primeiro com backup anti-perda.
6. **Motor de Rotina, Extração Ativa & Telemetria (`Entra: Sessão Diária` → `Sai: Domínio Real & Ajuste de Rota`)**
   - Ciclo de estudos contínuo, botão *"Iniciar Sessão de Hoje"*, *Modo Dia Ruim (15 min)*, **Active Recall Estocástico** (FSRS com teto diário + peso de centralidade estrutural no Grafo Vivo + contrato JSON portável), botão de *Gatilho/Dica* (meio-acerto), *Calibração de Confiança* (`Chutei / Dúvida / Certeza`), tag de erro em 1 clique (incluindo `[Cansaço]`), *Desafio Feynman*, **Desafios Manuais de Investigação Ativa na Camada 3** (*Pesquisa Cruzada, Refutação Teórica/Falseabilidade e Tradução Conceitual*, protegidos por Trava de Maturidade e avaliados pelo Motor Auditor) e telemetria silenciosa de dúvidas/latência.
7. **Saídas de Retenção Visual, Voz Local & Produção Autoral (`Entra: Bloco Consolidado` → `Sai: Slides, Áudio Kokoro, Pacote NotebookLM e Conteúdo Autoral`)**
   - Consulta *Vault-First* (usando o cérebro Obsidian como primeira fonte e ativo para criar artigos, aulas e projetos), geração de **Slides de Estudo Escaneáveis** (zero parede de texto), **Exportador 1-Clique para NotebookLM** e voz local gratuita via **`Kokoro TTS`** + `Whisper` (ver `docs/novos-motores-e-diretrizes-gdocs.md`).

---

## 4. Restrições Inegociáveis
1. **Não virar um problema para nós mesmos:** Custo operacional ~R$ 0 no uso próprio e manutenção simples.
2. **Respeito à GPU local (RTX 2050 — 4 GB VRAM):** Usar a GPU local para embeddings, busca vetorial, Whisper e tarefas leves determinísticas; delegar síntese e raciocínio pesado a APIs gratuitas plugadas sobre o material já mastigado pelos scripts.
3. **Zero perda de notas e zero lock-in:** Tudo o que o usuário anota é salvo atomicamente em arquivos reais portáteis com backup automático.
4. **Nada das duas perspectivas é descartado:** A documentação modular desenvolve as 18 seções originais do planejamento somadas aos motores comportamentais, de captura, Notion e Obsidian.
