# 00 — Mapa das Duas Perspectivas, Encaixes e Análise de Conflitos

> **Princípio Diretor:** Nada é excluído. As duas perspectivas concebidas em momentos diferentes são preservadas integralmente, somadas e organizadas. O foco prático inicial é **resolver o nosso próprio processo de estudo primeiro, garantindo que a ferramenta não se torne um problema técnico/operacional para nós mesmos** — validando sua utilidade real antes de compartilhá-la com amigos/próximos ou abri-la na web.

---

## 1. As Duas Perspectivas Preservadas

### Perspectiva A — Mudança de Rotina, Universidade Pessoal & Qualidade Comportamental *(Conversa Atual)*
- **Norte:** O objetivo maior não é apenas organizar conteúdo, mas **mudar a rotina** e sustentar **consistência** com qualidade real de estudo.
- **Estrutura Macro → Micro:** **Interface Geral** (visão e priorização de objetivos) → **Entradas Isoladas por Objetivo** (Concurso, ENEM/Militar, Dominar um Livro específico, Finanças/Macro, Habilidades Práticas), protegendo contra dispersão.
- **Agnóstico a Métodos:** O sistema viabiliza a estrutura ("escola/universidade pessoal" com grade, metas e controles) sem engessar o usuário em um método único.
- **Tríade Fundamental:** Todo recurso é pensado em **Registro → Visualização → Interação**.
- **Os 5 Mecanismos de Qualidade + Complementos:**
  1. Separar **Esforço/Constância (Input)** de **Domínio (Output via Extração)**.
  2. **Estudo em 3 Camadas (Passes)** (Tronco 80/20 → Pegadinhas/Firmeza → Lapidação) + Revisão Espaçada (**FSRS**) com **teto diário / amortecedor de atraso** (sem efeito bola de neve) e separação entre *Nota de Consulta (Estacionamento)* e *Card de Revisão*.
  3. **Botão de Gatilho/Dica** (memória assistida = meio-acerto) + **Calibração de Confiança pré-resposta** (`Chutei / Na dúvida / Certeza`) + **Diagnóstico do Erro em 1 clique** (`Falta de Base`, `Pegadinha`, `Conta/Interpretação`, `Cansaço`).
  4. **Fim da Paralisia (Planejador vs. Executor):** Ciclo de estudos contínuo, botão **"Iniciar Sessão de Hoje"**, **Modo Dia Ruim / Energia Baixa (15 min)**, **Intervalo Limpo** (anti-dopamina barata) e **Conselho de Classe Semanal**.
  5. **Domínio Profundo de Livros (Mortimer Adler):** Raio-X da tese, dicionário do autor, argumentos, crítica autônoma e debate socrático/Feynman.

### Perspectiva B — Motores Epistemológicos, Lentes Disciplinares & Grafo Vivo *(Documento `votsy-planejamento.md.docx` — 18 Seções)*
- **Norte:** Profundidade e rigor de síntese multimodal adaptada à natureza de cada área do conhecimento, evitando aprendizado superficial ou em silos.
- **Motores de Síntese & Lentes Analíticas:**
  - *Humanas* (História, Filosofia, Sociologia, Artes, Literatura — mídias documentais reais obrigatórias + leitura modulada pela lente).
  - *Exatas* (Matemática, Física, Química — micro-módulos cumulativos, `Intuição → Demonstração → Prática`, motion e sandbox interativo).
  - *Biologia* (projeto complexo multinível: molecular ao ecossistema + triangulação motion/esquemas/imagens reais).
  - *Geografia como Lente Integradora Máxima* (fundação abiótica/física prévia à Biologia e convergência entre natureza, história, economia e geopolítica).
  - *Computação e Programação* (formalismo Big-O/invariantes + visualização de estruturas de dados e call stack + bibliografia canônica).
  - *Concursos Públicos* (**Direito Bipartido**: Trilho A Lei Seca literal vs. Trilho B Doutrina/Jurisprudência; **Resumos Camaleônicos** em 3 níveis; métricas Pareto 80/20, Toxicidade e *Novatio Legis*; Dossiê Geopolítico).
- **Motores de Infraestrutura Cognitiva:**
  - *Protocolo de Acesso Rápido e Compilação Contínua* para leitura densa e fontes primárias.
  - *Grafo Vivo de Conhecimento* com arestas semânticas tipadas + sugestões inter/transdisciplinares *Human-in-the-Loop*.
  - *Pipeline Interno de Fontes Ancoradas* (alternativa nativa ao NotebookLM com marcadores de citação no fluxo).
  - *Telemetria Pedagógica Silenciosa* (cliques em tooltips, profundidade de dúvidas Nível 1–3, latência e rastreamento retroativo de pré-requisitos frágeis).
  - *Motor de Autoquestionamento Pré-Síntese* (gate epistemológico de Contexto, Formalismo e Multimodalidade).
  - *Banco Híbrido `PostgreSQL + pgvector`* + *Serviço de Exportação Markdown/Obsidian* (zero lock-in).
  - *Motor de Mineração de Conteúdo* (Whitelist/Tiers STS, busca multilíngue, tradução técnica com *Dual-Term Tagging*, `jurisdiction_tag` e meia-vida temporal).

---

## 2. Onde as Duas Perspectivas se Sobrepõem (Fusão Direta)

| Tema | Como aparece na Perspectiva A | Como aparece na Perspectiva B | Resultado da União |
| :--- | :--- | :--- | :--- |
| **Estudo Ativo** | Checkpoints de Extração + Desafio Feynman | Técnica Feynman + estados de domínio no Grafo | Um único motor de validação real de domínio |
| **Exatas** | Matemática visual para cálculos básicos e complexos | Micro-módulos + Sandbox interativo + 3 camadas | Lente de Exatas unificada com Sandbox |
| **Concursos & Erros** | Banca, pegadinha no card, botão de dica, tag de erro e cansaço | Direito Bipartido, Resumos Camaleônicos, Pareto 80/20, Caderno de Erros Vivo | Motor completo de prova (estatística + conteúdo + psicologia do erro) |
| **Base de Conhecimento** | Upload multi-fonte do usuário + transcrição (`mcp-app-diversas`) | Pipeline de 6 estágios ancorado com citações (estilo NotebookLM) | Ingestão única rastreável de PDFs, livros, editais e vídeos |
| **Domínio de Livros** | Virar especialista em um livro (Adler) | Protocolo de Leitura Densa e Fontes Primárias | Módulo completo de Leitura Analítica, Sintópica e Fontes Primárias |

---

## 3. Análise de Conflitos e Implicabilidade (Onde Pode Dar Atrito e Como Resolver Sem Excluir Nada)

### Conflito 1 — "Agnóstico a Métodos / Liberdade do Usuário" (A) vs. "Gates Rígidos e Ritmo Controlado pelo Motor" (B)
- **Onde bate de frente:** A Perspectiva A defende que o sistema nunca engessa o estudante — ele adapta à rotina dele. Já a Perspectiva B (Seções 14 e 16) fala em *Gates* obrigatórios e em *"desacelerar a liberação de módulos e inserir blocos de nivelamento"* quando detectar lacunas.
- **Implicação prática:** Se a ferramenta bloquear o avanço do usuário ou forçar um ritual pesado quando ele só tem 25 minutos para estudar do jeito dele, **gera frustração e quebra a rotina**.
- **Como conciliar sem excluir:** **Rigor máximo para a IA, liberdade total para o humano.** Os *Gates* da Seção 16 obrigam **o motor** a entregar sínteses de alta qualidade; já o nivelamento da Seção 14 atua como **recomendação inteligente ("Detectamos lacuna em X — quer revisar em 5 min?")**, nunca como cadeado que trava o usuário.

### Conflito 2 — "Entradas Isoladas Anti-Dispersão" (A) vs. "Grafo Vivo Hiperconectado" (B)
- **Onde bate de frente:** A Perspectiva A isola cada objetivo numa Interface Interna fechada justamente para o estudante não dispersar. A Perspectiva B cruza tudo o tempo todo (História ↔ Filosofia ↔ Literatura ↔ Geografia ↔ Física ↔ Biologia).
- **Implicação prática:** Em estudo de **imersão/repertório**, abrir conexões é maravilhoso. Mas para quem está a 30 dias de um **concurso**, ver conexões filosóficas e artísticas no meio do estudo de Lei Seca vira uma **"toca do coelho" de distração**.
- **Como conciliar sem excluir:** O **Modo da Entrada** controla a visibilidade do Grafo:
  - *Modo Prova / Reta Final:* Conexões interdisciplinares ficam silenciosas em 2º plano (acessíveis só por clique em *Ponte de Contexto*, como previsto na Seção 9.4).
  - *Modo Imersão / Repertório:* O Grafo Vivo e as pontes abrem em destaque.

### Conflito 3 — "Base Fechada do Próprio Usuário" (A) vs. "Mineração Autônoma Global na Web" (B)
- **Onde bate de frente:** Às vezes a pessoa quer estudar **estritamente** o PDF do cursinho dela, o edital dela ou **um livro específico** sem misturar outras visões. Já o Motor de Mineração (Seção 17) busca fontes internacionais em 5 idiomas para fundir nós e "corrigir vieses locais".
- **Implicação prática:** (1) Em concursos brasileiros ou no estudo de um autor específico, injetar literatura externa automaticamente pode **distorcer o gabarito da banca** ou a tese do autor; (2) manter crawlers agendados rodando sozinhos cria custo e manutenção desnecessários logo no início.
- **Como conciliar sem excluir:** Criar o seletor de escopo por Entrada/Módulo: **`[100% Fiel à Minha Base]`** vs. **`[Expandir com Mineração Confiável (STS)]`**, operando a mineração **sob demanda** no início.

### Conflito 4 — "Avançar Rápido pelo Tronco 80/20 (Sem Perfeccionismo)" (A) vs. "Densidade Máxima Multimodal Logo na Saída" (B)
- **Onde bate de frente:** Na Perspectiva A identificamos que tentar esgotar 100% das frentes de um tópico no primeiro contato paralisa o estudante (por isso criamos as **3 Camadas de Avanço**). Já várias seções da Perspectiva B pedem saídas de *"altíssima densidade informacional"* com múltiplas análises simultâneas.
- **Implicação prática:** Entregar toda a densidade de uma vez esmaga a memória de trabalho (viola o *Priming/Encoding* da neurociência).
- **Como conciliar sem excluir:** Alinhar os **Resumos Camaleônicos (Seção 9)** com as **3 Camadas (Perspectiva A)**:
  - *Camada 1 (1º passe):* Saída enxuta, intuitiva e visual (destrava o avanço).
  - *Camada 2 e 3 (passes seguintes):* Desbloqueiam progressivamente a análise profunda, correntes divergentes, conexões transdisciplinares e *overlearning*.

### Conflito 5 — "Resolver o Nosso Problema Sem Virar um Problema Nosso" vs. "Complexidade Operacional de Escala Pública Precoce"
- **Onde bate de frente:** Construir de largada toda a infraestrutura pesada de SaaS público (filas distribuídas de recrawl temporal, motores de animação *motion* sob medida para cada ciência, cluster multi-tenant) transformaria o projeto em um peso de manutenção e custo **antes mesmo de você usar para estudar**.
- **Implicação prática:** Se der dor de cabeça para rodar, manter ou pagar, nós mesmos deixamos de usar.
- **Como conciliar sem excluir:** Manter **toda a arquitetura completa documentada** como norte do produto, mas estruturar a engenharia em **Módulos Desacoplados (Local/Pessoal Primeiro → Compartilhável com Amigos → Aberto na Web)**:
  1. **Núcleo Pessoal Enxuto:** Roda fácil, custo operacional mínimo/zero, resolve 100% da sua rotina, ingestão, lentes, grafo e revisão.
  2. **Compartilhamento Leve (Entre Amigos):** Exportação/importação de trilhas, guias e pacotes Markdown/JSON (ou acesso simples) sem exigir infraestrutura cara.
  3. **Escala Web/Comunidade:** Ativação gradual dos workers assíncronos de mineração global e camada pública conforme o uso real provar valor.

---

## 4. Novo Pilar Mapeado: Registro Onipresente, Notas Portáteis ("Modo Pendrive") e Segurança Total

Ideia adicionada em 17/12/2026 — amplia a camada de **Registro** da Tríade:

1. **Captura em Qualquer Ponto + Rodapé Fixo de Sessão (*Quick-Capture Dock*):**
   - Qualquer trecho/parte de um documento ou sessão permite registrar uma nota vinculada àquele ponto exato.
   - Uma barra fixa (ex.: no rodapé da sessão) acompanha o estudante o tempo todo para capturar ideias na hora sem sair do fluxo, permitindo escolher para qual segmento/pasta a nota vai.
2. **Roteamento Flexível de Destino (Interno + Notion / Externos):**
   - O usuário pode direcionar o registro tanto para pastas vinculadas dentro do próprio Vorticy quanto para estruturas externas já mapeadas (como pastas/páginas/databases do **Notion**).
3. **Portabilidade Física Real (*File-over-App* / "Plugou no Pendrive, Abriu"):**
   - As notas pertencem ao usuário em pastas reais no disco (formato aberto a definir, ex.: Markdown + YAML + subpasta relativa de mídias para imagens/áudios/vídeos).
   - Se o usuário levar a pasta num pendrive ou nuvem pessoal e conectar em outro computador, o Vorticy lê a estrutura da pasta e renderiza toda a Entrada e as visualizações imediatamente.
4. **Segurança Anti-Perda ("Tranquilidade nível Notion"):**
   - Perder anotações de estudo é inaceitável. O sistema precisa combinar **controle local portátil** com **garantia de segurança/backup automático** (autosave atômico, histórico de versões contra exclusão acidental e backup em nuvem/espelho).
   - *Nota de impacto arquitetural:* Evolui a Seção 15 do documento Word (onde arquivos locais eram apenas exportação passiva), tornando a pasta portátil uma fonte viva bidirecional capaz de reconstruir o índice/grafo em qualquer máquina.

---

## 5. Ponte Profunda Notion (e Outras Fontes) → "Teletransporte" & Reestruturação Inteligente

Ideia adicionada em 17/12/2026 — transforma acervos prévios do usuário (especialmente **Notion**, mas extensível a qualquer origem) em insumo vivo estruturado:

1. **Teletransporte Fiel de Páginas/Pastas Selecionadas:**
   - Importação completa de uma árvore selecionada no Notion (ou outra fonte): **blocos de texto, hierarquia de subpáginas/databases, comentários da página/blocos, assets vinculados (imagens, PDFs, áudios, anexos) e metadados/descrições dos links de origem** de cada asset.
   - *Blindagem técnica obrigatória:* Como URLs temporárias de arquivos internos do Notion expiram rápido (S3 assinado), o motor baixa fisicamente os assets para a pasta portátil local do usuário e grava um manifesto rastreável (`origem`, `caption/descrição`, `bloco-pai`, `url_original`, `comentários`) permitindo reconstrução 100% fiel dentro do Vorticy.
2. **Diagnóstico Curricular & Reorganização Pedagógica ("Motor Mais Inteligente que a Pasta Bruta"):**
   - Ao receber notas antigas ou estudos espalhados do Notion, o motor não apenas copia — ele **diagnostica e propõe direção**:
     - **Inventário & Aproveitamento:** O que já existe ali que é aproveitável (evitando reestudar do zero o que o usuário já construiu).
     - **Sequenciamento Lógico (*O que vem antes / O que vem depois*):** Reordena páginas soltas em uma grade de pré-requisitos coerente.
     - **Auditoria de Lacunas Estruturais:** Aponta quais elos conceituais estão faltando entre as anotações existentes para que o conhecimento fique completo para o objetivo definido.
   - **Preservação Autoral:** As notas originais do usuário permanecem preservadas; a reestruturação cria a camada curricular organizada apontando para cada trecho/asset original.

---

## 6. Protocolo Científico de Busca, Reabastecimento Multi-IA (Gratuita + Local GPU) e Ciclo Vivo do Bloco

Ideia adicionada em 17/12/2026 — define **como o conhecimento é organizado antes da pasta** e como qualquer IA (gratuita ou local) atinge nível de excelência por meio de ferramentas e método:

1. **Conhecimento Antes da Pasta (Rotina Padrão de Abertura de Bloco):**
   - Toda vez que um novo **Bloco** começa, roda uma rotina padronizada de **colheita e mapeamento profundo** antes de organizar arquivos.
   - Se o usuário trouxe páginas do Notion (ex.: sobre *Economia*), o motor primeiro abastece o Bloco com o **mapa estrutural real e fontes confiáveis daquele campo**, cruza com as notas humanas e só então reorganiza: *"Para esse objetivo, esta vem primeiro e aquela vem depois"* — organizando a árvore do conhecimento (e a pasta física como consequência natural).
2. **Método Quase-Científico, Literário e Psicológico de Curadoria Anti-Falácia:**
   - A ferramenta de busca interna tem simplicidade de uso (estilo barra Google/Chat), mas por trás opera um **documento-guia de método científico, crítica literária e leitura psicológica de vieses**:
     - Prioriza dados reais, bases oficiais, estatísticas primárias e obras/artigos sólidos.
     - Filtra ativamente **estudos mal desenhados, falácias lógicas, afirmações fora de escopo e narrativas deturpadas** (crítico em Ciências Humanas, História, Geopolítica e Economia, separando dado empírico de interpretação/corrente ideológica).
     - Permite atualizar nós caso novas evidências mudem uma perspectiva no futuro.
3. **Tese de Engenharia de IA: "Mais Ferramentas em Volta da Busca do que IA Cara Isolada":**
   - Em vez de depender de assinaturas caras de IA para ter qualidade, construímos **scripts e ferramentas determinísticas de busca, filtragem e verificação ao redor da IA**.
   - Combinamos **múltiplas IAs gratuitas** (APIs free tier) + **modelos locais compatíveis com a GPU da máquina** para "reabastecer" o Hub do Bloco com alto volume de referências reais e correlacionadas. Quando a base local do Bloco está rica e curada, mesmo um modelo leve responde com precisão cirúrgica.
4. **O Ciclo Vivo do "Cérebro do Bloco" (Carga Inicial + Alimentação Contínua):**
   - **Boot do Bloco:** Scripts puxam uma massa densa de informações confiáveis e correlacionadas para formar a central de consulta daquele tema.
   - **Crescimento Orgânico durante o Estudo:** Conforme a pessoa estuda e faz novas buscas pontuais dentro do Bloco, cada nova descoberta validada **retroalimenta aquele cérebro específico**, cria novas conexões e o motor reorganiza a visualização para deixar o entendimento cada vez mais claro.

---

## 7. Cérebro em Duas Camadas na Mesma Pasta: Vitrine Obsidian + Subterrâneo `.vorticy/` (Zero Conflito)

Decisão consolidada em 17/12/2026 — resolve simultaneamente a **portabilidade total (pendrive)**, o **uso do melhor do Obsidian sem poluir o grafo** e a **preservação do `PostgreSQL + pgvector` para a futura fase Web**:

```text
Cerebro-Estudos/                        <-- Pasta portátil única (PC, Nuvem ou Pendrive)
├── .obsidian/                          <-- Configurado para ignorar .vorticy/
├── .vorticy/                           <-- SUBTERRÂNEO DO MOTOR (invisível no Obsidian)
│   ├── hub_fontes.sqlite (sqlite-vec)  <-- Centenas de fontes mineradas + vetores locais (RTX 2050 4GB)
│   ├── rotina_fsrs.sqlite              <-- Progresso, revisões FSRS, telemetria e histórico de erros
│   └── backups/                        <-- Snapshots automáticos anti-perda
│
└── 01-Bloco-Economia/                  <-- VITRINE LIMPA NO OBSIDIAN (só conhecimento organizado!)
    ├── 00-Mapa-do-Bloco.canvas         <-- Ordem "o que vem antes / depois" (JSON Canvas aberto)
    ├── 01-Fundamentos.md               <-- Notas destiladas, YAML, [[Wikilinks]], LaTeX e Mermaid
    ├── _importado-notion/              <-- Páginas, comentários e manifesto vindos do Notion
    └── assets/                         <-- Imagens, gráficos e PDFs baixados localmente (links relativos)
```

- **Por que não há conflito:**
  1. O **Obsidian** cuida apenas do que faz de melhor: leitura/edição de `.md` limpos, `[[Wikilinks]]`, quadros `.canvas`, `LaTeX`/`Mermaid` e portabilidade física. Ele **não** recebe despejo bruto de 500 artigos de scraping (evitando a "bola de pelos" no grafo).
  2. O **Subterrâneo `.vorticy/`** (`SQLite` + `sqlite-vec` ou `LanceDB`) viaja dentro da mesma pasta/pendrive sem precisar de servidor ou Docker, guardando o estoque pesado de fontes mineradas, embeddings gerados na **RTX 2050 (4 GB VRAM)** e a fila de rotina/FSRS.
  3. A **Mesa de Estudo do Vorticy** (`Next.js / React` + `React Flow` + `Sandbox`) lê e grava direto nessa mesma pasta, entregando o que o Obsidian não possui (Barra Fixa de Rodapé, Sessão do Dia, Sandbox Matemático com sliders, Direito Bipartido, Desafio Feynman e Busca Científica).
  4. Na futura **Fase Web/Comunidade**, um adaptador de persistência sincroniza esse mesmo esquema com **`PostgreSQL + pgvector`** (preservando integralmente a Seção 15 do documento Word).

---

## 8. Convergência dos 6 Documentos Complementares (Dezembro/2026 — Upgrades & Filtros)

Triagem arquitetural detalhada em `docs/novos-motores-e-diretrizes-gdocs.md` e `docs/protocolo-controle-claude.md`:

- **Autoria Oficial Consolidada:** Concepção e desenvolvimento pertencem exclusivamente a **Vinicius Losi** e **Lucas** (resolvendo a divergência textual do documento bruto original).
- **O que entrou como Upgrade Direto ("Mudança para Melhor"):**
  1. **Desafios de Investigação Ativa na Camada 3 (Síntese Manual + Motor Auditor + Trava de Maturidade):** Desafios de *Pesquisa Interdisciplinar*, *Refutação Teórica (Falseabilidade)* e *Tradução Conceitual*, liberados somente quando o nó atinge maturidade/densidade no grafo e exigindo escrita manual do estudante auditada pelo motor.
  2. **Active Recall Estocástico Ponderado pelo Grafo + Schema JSON Portável:** Soma ao FSRS (com teto diário) o **peso de centralidade estrutural no grafo** (priorizando pré-requisitos vitais) e sorteio estocástico padronizado em JSON compatível com a UI e o Obsidian.
  3. **Curadoria Unificada *Vault-First* + Triangulação por Livros-Base:** Consulta primeiro a memória consolidada no Obsidian antes de buscar na web, usa livros canônicos como eixo estrutural, aplica travas automáticas de admissão e reutiliza o cérebro como ativo para produzir artigos, aulas e projetos.
  4. **Modo Slides Escaneáveis + Pacote 1-Clique para NotebookLM:** Transformação de módulos validados em apresentações visuais sem paredes de texto e exportação otimizada para quem quiser gerar *Audio Overviews* gratuitos no Google NotebookLM.
  5. **Governança e Controle Cirúrgico sobre o Claude Code:** Adoção do **Gabarito Pré-Envio de Prompts** + **5 Travas Obrigatórias de Execução** (`docs/protocolo-controle-claude.md`).
- **O que foi Filtrado para Proteger o Foco e o Hardware (`RTX 2050 — 4 GB VRAM`):**
  - *Módulo de Voz:* Aprovado o uso do **`Kokoro TTS`** (open-source ultraleve, custo R$ 0, tempo real nos 4 GB de VRAM) junto ao `Whisper` para voz local imediata. Descartada do MVP a ideia de *gerar datasets sintéticos pagos na ElevenLabs para fine-tuning de XTTS v2* (evitando violação de Termos de Serviço, custo financeiro e semanas de treino pesado de áudio fora do foco central; inferência zero-shot `XTTS v2` com voz própria fica como experimento opcional futuro na Fase 4+).
