# 04 — Cérebro Portátil (Obsidian + `.vorticy/`), Captura Onipresente, Slides e NotebookLM

> **Lote 1 · Fundação** · **Autoria:** Vinicius Losi e Lucas · Origem: Seções 10 e 15 do original + `00-MAPA` §4 e §7 + ADR-01 + ADR-03 (captura local-first) + ADR-07 + `docs/novos-motores-e-diretrizes-gdocs.md` §3–4.
> Navegação: [Índice](00-INDICE-GERAL.md) · Anterior: [03 — Motor de Rotina](03-MOTOR-DE-ROTINA-ACTIVE-RECALL-ESTOCASTICO-E-DESAFIOS.md) · Próximo: 05 — Ponte Notion *(Lote 2)*

---

## 1. O problema que este arquivo resolve

Quatro exigências puxam em direções diferentes:

1. **Portabilidade real:** o cérebro inteiro cabe numa pasta. Plugou o pendrive em outro PC, abriu.
2. **Obsidian limpo:** o grafo do Obsidian não pode virar uma "bola de pelos" com 500 artigos minerados.
3. **Motor rápido:** FSRS, telemetria, busca vetorial e grafo tipado precisam de banco de verdade, não de varredura de arquivos.
4. **Escala futura:** a Seção 15 do original especifica `PostgreSQL + pgvector` para a camada web, e isso não pode ser perdido.

A resposta é o **cérebro em duas camadas na mesma pasta** (ADR-01).

---

## 2. Anatomia da pasta portátil

```text
Cerebro-Estudos/                          <-- pasta única (PC, nuvem pessoal ou pendrive)
├── .obsidian/                            <-- config do Obsidian; ignora .vorticy/
│   └── app.json                          <-- "userIgnoreFilters": [".vorticy/"]
├── .vorticy/                             <-- SUBTERRÂNEO (invisível no Obsidian)
│   ├── hub_fontes.sqlite                 <-- fontes mineradas + trechos + vetores (sqlite-vec)
│   ├── rotina_fsrs.sqlite                <-- sessões, Active Recall (JSON), FSRS, telemetria, erros
│   ├── grafo.sqlite                      <-- nós, arestas tipadas, estados de domínio (ou dentro de hub)
│   └── backups/                          <-- snapshots automáticos anti-perda (fora do Git)
├── _inbox/                               <-- capturas rápidas ainda sem destino
├── 00-Painel-Geral.md                    <-- espelho legível da Interface Geral
└── 01-Bloco-Economia/                    <-- VITRINE: só conhecimento curado
    ├── 00-Mapa-do-Bloco.canvas           <-- "o que vem antes / depois" (JSON Canvas)
    ├── 01-Fundamentos.md                 <-- notas destiladas: YAML + [[Wikilinks]] + LaTeX + Mermaid
    ├── _autorais/                        <-- sínteses dos Desafios de Camada 3 e produção própria
    ├── _importado-notion/                <-- original do Notion preservado + manifesto (ver 05)
    ├── _slides/                          <-- slides escaneáveis gerados (Marp / Obsidian Slides)
    ├── _exportar/                        <-- pacote NotebookLM gerado sob demanda
    └── assets/                           <-- imagens, PDFs, áudios (caminhos relativos)
```

> A divisão exata entre `hub_fontes`, `rotina_fsrs` e `grafo` (um arquivo ou vários) é decidida na Fase 2.1. O que é inegociável é: tudo dentro da mesma pasta, tudo relativo, nada que exija servidor.

---

## 3. Camada 1 — Vitrine (Obsidian)

**O que entra:** somente conhecimento **curado e aprovado** pelas Travas de Admissão (§6): notas destiladas, mapas, notas autorais, notas importadas preservadas.

**Formato de uma nota:**

```markdown
---
id: eco-pol-monetaria-juros
bloco: bloco-economia-macro
disciplina: Economia
camada: 2
estado: em-retroalimentacao     # a-explorar | em-retroalimentacao | dominado
prerequisitos: ["[[Inflação]]", "[[Taxa de Câmbio]]"]
fontes: ["src-0412", "src-0419"] # ids no hub_fontes do .vorticy/
atualizado: 2026-12-24
---
# Política Monetária e Juros
Texto destilado com marcadores de citação [^src-0412] ...
Ver também: [[Dominância Fiscal]]
```

**O que o Obsidian faz bem e fica com ele:** leitura e edição de `.md`, `[[Wikilinks]]`, grafo nativo, `.canvas`, LaTeX, Mermaid, plugins de slides, portabilidade física.

**O que o Obsidian não faz e fica com a Mesa de Estudo do Vorticy:** Barra Fixa de Rodapé, Sessão do Dia, Active Recall, Sandbox com sliders, Direito Bipartido, Desafio Feynman por voz, busca científica.

### 3.1. Arestas tipadas → `[[Wikilinks]]`
O grafo vivo (Seção 10, detalhe em [15](15-GRAFO-VIVO-E-INTEGRACAO-DE-NOVAS-DISCIPLINAS.md)) tem arestas com tipo: `pré-requisito`, `causa-efeito`, `contraste`, `paralelo-estrutural`, `contexto-histórico`, `aplicação-prática`. Na vitrine, o tipo vai no YAML (`prerequisitos:`, `contrasta_com:` etc.) e o link aparece como `[[Wikilink]]`. Assim o Obsidian mostra a conexão e o motor sabe o significado dela.

Pontes interdisciplinares sugeridas pelo motor **só viram `[[Wikilink]]` depois que o estudante valida** (human-in-the-loop, Seção 10).

---

## 4. Camada 2 — Subterrâneo (`.vorticy/`)

**O que entra:** tudo que é volume, máquina ou histórico, e que não deve aparecer no grafo do Obsidian.

| Conteúdo | Por que fica escondido |
| :--- | :--- |
| Centenas de fontes brutas do boot do Bloco, segmentadas em trechos com origem exata (página, URL, timestamp) | Poluiriam o grafo; a vitrine só recebe o que passou pela curadoria |
| Embeddings (vetores) gerados na RTX 2050 | Binário, sem valor de leitura |
| Estado FSRS, sessões e itens de Active Recall (contrato JSON) | Muda a cada resposta; atualizar `.md` a cada clique seria lento e sujo |
| Telemetria pedagógica (dúvidas, latência, tags de erro) | Alto volume de eventos |
| Backups e histórico de versões | Proteção, não conteúdo |

**Tecnologia:** `SQLite` + `sqlite-vec` como padrão (um arquivo, zero instalação, roda em qualquer máquina). `LanceDB` fica como alternativa se o volume de vetores crescer além do que o `sqlite-vec` aguenta bem.

**Busca por significado:** a indexação vetorial (Seção 10) roda aqui. A busca combina similaridade semântica com filtros (`bloco`, `disciplina`, `camada`, `estado`) numa só consulta.

**Reconstrução:** se o `.vorticy/` for apagado ou corromper, o índice do que está na vitrine pode ser **reconstruído a partir dos `.md`** (YAML + links). O que se perde é só o que nunca foi para a vitrine (fontes brutas, histórico FSRS), por isso os backups (§7).

---

## 5. Modo Pendrive

1. O usuário copia `Cerebro-Estudos/` para pendrive ou nuvem pessoal.
2. Em outra máquina, abre a pasta no Obsidian: a vitrine funciona na hora, com grafo e mapas.
3. Abre a pasta na Mesa de Estudo do Vorticy: o motor lê o `.vorticy/` e retoma Sessão do Dia, fila e progresso.
4. Se a outra máquina não tiver GPU, tudo funciona; só a geração de **novos** embeddings fica mais lenta (CPU) ou é adiada.

**Regras para isso funcionar:**
- Todo caminho é **relativo** à raiz da pasta.
- Nomes de arquivo sem caracteres que quebrem em Windows, macOS ou FAT32 do pendrive.
- Nada fora da pasta é necessário para abrir (chaves de API ficam no `.env` da máquina, nunca na pasta).

---

## 6. Curadoria *Vault-First* e Travas de Admissão (porta de entrada da vitrine)

Detalhe do protocolo de busca no 06. Aqui fica só o que afeta o armazenamento (ADR-07, `novos-motores` §3):

1. **Vault-First:** toda busca consulta primeiro o que já está consolidado (vitrine + subterrâneo do Bloco). Só vai à web se faltar.
2. **Livros-base como eixo:** livros canônicos, manuais e fontes primárias (legislação) estruturam o Bloco; papers revisados triangulam.
3. **Travas de Admissão:** nada entra na vitrine sem (a) fonte Tier 1–2, ou Tier 3 triangulada; (b) citação ancorada; (c) utilidade pedagógica para o objetivo do Bloco. O que não passa fica no subterrâneo, disponível para consulta, invisível no grafo.

O cérebro consolidado também é um **ativo de produção autoral**: artigos, aulas, roteiros e projetos partem dele em vez de começar do zero. Essas produções vão para `_autorais/`.

---

## 7. Segurança anti-perda ("tranquilidade nível Notion")

Perder anotação é inaceitável. Camadas de proteção, da mais frequente para a mais rara:

| Camada | O que faz | Quando |
| :--- | :--- | :--- |
| **Escrita atômica** | Grava em arquivo temporário e renomeia; nunca deixa `.md` pela metade | Toda escrita |
| **Snapshot antes de reescrever** | Cópia da nota em `.vorticy/backups/` antes de qualquer alteração feita **pelo motor** | Antes de toda escrita automática |
| **Histórico de versões** | Versões anteriores recuperáveis contra exclusão acidental | Contínuo, com retenção configurável |
| **Backup espelho** | Cópia da pasta inteira para um destino escolhido (outro disco, nuvem pessoal) | Diário ou ao fechar a sessão |
| **Nunca sobrescrever autoral** | Notas escritas pelo usuário e originais do Notion nunca são apagadas; reorganização cria camada nova apontando para elas | Sempre (Trava 5) |

---

## 8. Barra Fixa de Rodapé (Captura Onipresente)

Amplia a camada de **Registro** da Tríade (`00-MAPA` §4).

```mermaid
flowchart LR
    U["Estudante digita ou fala<br/>na Barra Fixa"] --> L["Grava local na hora<br/>(escrita atômica)"]
    L --> D{"Destino escolhido"}
    D --> I["_inbox/ do Bloco"]
    D --> N["Nota existente<br/>(ancorada ao trecho)"]
    D --> X["Notion (opcional)"]
    X -. "sync assíncrono, com retry" .-> NS["Página/database Notion"]
```

- **Sempre presente** no rodapé da Mesa de Estudo, sem tirar o estudante do fluxo.
- **Ancoragem:** a nota guarda o ponto exato de onde veio (nota + trecho, página do PDF, timestamp do vídeo).
- **Entrada por voz:** `Whisper` transcreve (ADR-06).
- **Roteamento:** `_inbox/` do Bloco (padrão), uma nota existente, ou um destino externo mapeado (página/database do Notion).
- **Local-first + sync assíncrono (ADR-03):** grava local primeiro; o envio ao Notion acontece depois e, se falhar, fica na fila e tenta de novo. A rede nunca faz o usuário perder uma nota.
- **Tipos de nota (Zettelkasten, Ahrens):** captura rápida (barra) → nota de fonte → nota permanente (vitrine). A barra só cria a primeira; a promoção é feita pelo estudante ou sugerida pelo motor.

---

## 9. Saídas: Modo Slides Escaneáveis e Pacote NotebookLM

Duas saídas leves de **Visualização** e interoperabilidade (ADR-07, `novos-motores` §4).

### 9.1. Modo Slides Escaneáveis
- Qualquer módulo **curado e validado** pode virar slides de estudo, em Markdown (compatível com Marp e Obsidian Slides) e no visualizador interno.
- **Regra cognitiva:** proibido parede de texto. Cada slide tem **1 ideia central**, hierarquia visual limpa, uma analogia ou contraste prático e um gatilho de revisão rápida.
- Respeita a camada: slides de Camada 1 mostram só o tronco; Camadas 2 e 3 trazem pegadinhas e conexões.
- Arquivo gerado em `_slides/` do Bloco. É derivado: pode ser regenerado a qualquer momento a partir das notas.

### 9.2. Exportador 1-Clique para NotebookLM
- Botão **"Empacotar Bloco para NotebookLM"**: compila notas limpas, citações e resumos estruturados do Bloco num **documento único** otimizado para subir como fonte no Google NotebookLM.
- Uso típico: gerar *Audio Overviews* gratuitos do Bloco.
- É **saída opcional**, não dependência: o Vorticy tem seu próprio pipeline de fontes ancoradas (Seção 11). Nada volta do NotebookLM automaticamente.
- Arquivo gerado em `_exportar/`.

---

## 10. Adaptador futuro `PostgreSQL + pgvector` (Degrau 3)

A Seção 15 do original define `PostgreSQL + pgvector` como núcleo de persistência, com o Obsidian só como exportação. A ADR-01 **inverte a ordem para o Degrau 1** sem descartar nada:

| | Degrau 1 (agora) | Degrau 3 (web) |
| :--- | :--- | :--- |
| Fonte de verdade | Pasta portátil (vitrine + `.vorticy/`) | `PostgreSQL + pgvector` |
| Obsidian | Vitrine viva, bidirecional | Exportação e backup legível (como na Seção 15) |
| Vetores | `sqlite-vec` | `pgvector` (HNSW/IVFFlat + filtros relacionais) |
| Concorrência | Um usuário, uma máquina por vez | Multiusuário, tempo real |

**O que garante a migração sem retrabalho:** um **adaptador de persistência**. O motor fala com uma interface única (salvar nota, buscar por vetor, registrar resposta, atravessar grafo); no Degrau 1 ela é implementada sobre SQLite, no Degrau 3 sobre PostgreSQL. Os mesmos conceitos da Seção 15 (YAML gerado a partir do banco, arestas → `[[Wikilinks]]`, export `.zip` como vault) continuam valendo.

---

## 11. Pontos em aberto (decisão do Lucas)

| # | Ponto | Proposta provisória |
| :--- | :--- | :--- |
| 1 | Um `.sqlite` ou vários dentro do `.vorticy/` | Decidir na Fase 2.1. Inclinação: um arquivo por função (fontes, rotina), para backup e reconstrução independentes. |
| 2 | Uma pasta-cérebro para tudo ou uma por Bloco | Uma pasta única com subpastas por Bloco (permite pontes entre Blocos). |
| 3 | Destino do backup espelho | Pasta em outro disco ou nuvem pessoal escolhida pelo usuário; sem serviço pago. |
| 4 | Retenção do histórico de versões | 30 dias de versões + snapshot semanal permanente. |
| 5 | Ferramenta de slides | Markdown compatível com Marp e Obsidian Slides; sem dependência de serviço externo. |
| 6 | O pacote NotebookLM inclui fontes brutas do subterrâneo? | Não. Só o que está na vitrine, com as citações. |

---

## 12. Rastreabilidade

| Trecho | Fonte |
| :--- | :--- |
| §1, §2 | `00-MAPA` §7 · ADR-01 · Original §10 (modelo híbrido) |
| §3, §3.1 | Original §10 (nós, arestas tipadas, estados, HITL) · Original §15 item 2 (YAML, Wikilinks) |
| §4 | `00-MAPA` §7 · ADR-01 · ADR-02 · Original §10 (busca semântica) e §11 (segmentação com origem) |
| §5 | `00-MAPA` §4.3 e §7 |
| §6 | ADR-07 · `novos-motores` §3 · Trava 4 |
| §7 | `00-MAPA` §4.4 · `CLAUDE.md` (Trava 5) |
| §8 | `00-MAPA` §4.1–4.2 · ADR-03 · ADR-06 · `mineracao` §2 (Ahrens) |
| §9 | `novos-motores` §4 · ADR-07 |
| §10 | Original §15 · ADR-01 |
