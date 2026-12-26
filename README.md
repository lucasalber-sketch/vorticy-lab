# Vorticy Lab

> **"Universidade pessoal" inteligente e portátil** — unindo **mudança de rotina e consistência diária**, **síntese multimodal por lentes disciplinares** e **cérebro de conhecimento vivo compatível com Obsidian**.  
> **Autoria:** Concepção, arquitetura e desenvolvimento por **Vinicius Losi** e **Lucas**.

---

## Visão Geral
O **Vorticy Lab** integra duas frentes complementares em um único sistema de aprendizagem de alta retenção:

1. **Rotina, Foco e Qualidade de Estudo:**
   - **Interface Geral → Entradas Isoladas por Objetivo (Blocos):** Proteção contra dispersão (Concursos/ENEM, Ciências Exatas, Domínio Profundo de Livros, Economia/Finanças, Habilidades Práticas).
   - **Consistência Sem Paralisia:** Ciclo de estudos contínuo, botão *"Iniciar Sessão de Hoje"*, *Modo Energia Baixa (15 min)*, estudo em **3 Camadas** (Tronco 80/20 → Pegadinhas/Firmeza → Mestria).
   - **Retenção e Domínio Real:** **Active Recall Estocástico** (FSRS com teto diário + peso de centralidade estrutural no Grafo + contrato JSON), calibração de confiança, dicas/gatilhos como memória assistida, *Desafio Feynman* e **Desafios Manuais de Investigação Ativa na Camada 3** (*Pesquisa Cruzada, Refutação Teórica/Falseabilidade e Tradução Conceitual*) auditados pelo motor.
2. **Motores Epistemológicos, Curadoria Científica & Portabilidade Total:**
   - **Lentes Analíticas + Gate de Autoquestionamento Pré-Síntese:** Renderização adaptada à epistemologia de cada área (*Humanas com mídias documentais, Exatas com micro-módulos e Sandbox interativo, Biologia multinível, Geografia integradora, Computação, Concursos com Direito Bipartido Lei Seca vs. Doutrina/Jurisprudência, e Leitura Densa/Mortimer Adler*).
   - **Cérebro Portátil em Duas Camadas ("Modo Pendrive"):** **Vitrine limpa no Obsidian** (`.md`, YAML, `[[Wikilinks]]`, `.canvas`, `assets/` relativos) + **Subterrâneo `.vorticy/`** (`SQLite` + `sqlite-vec`/`LanceDB` + backups automáticos), com adaptador futuro para `PostgreSQL + pgvector` na camada Web comunitária.
   - **Ponte Notion, Captura Onipresente & Curadoria *Vault-First*:** Teletransporte completo do Notion (texto, comentários, download físico de assets + reorganização pela árvore real do conhecimento), barra fixa de captura rápida, geração de **Slides Escaneáveis**, exportador 1-clique para **NotebookLM** e voz local gratuita (**`Kokoro TTS`** + `Whisper`).

---

## Mapa do Repositório

```text
vorticy-lab/
├── README.md                                  # Visão geral e mapa de navegação
├── CLAUDE.md                                  # Instrução automática de boot e 5 Travas para o Claude Code
├── SINCRONIA.md                               # Ponte viva bidirecional (Vorticy ↔ Claude Code)
├── ESTADO.md                                  # Handover vivo e Plano Mestre de Execução (Fases 1 a 4)
├── 00-MAPA-DE-PERSPECTIVAS-E-CONFLITOS.md     # União das Perspectivas A + B + 6 Docs e conciliações
├── .claude/commands/sincronizar.md            # Comando /sincronizar para o Claude puxar o contexto novo
├── .env.example                               # Modelo seguro de variáveis (sem chaves reais)
├── docs/
│   ├── arquitetura/                           # Suíte modular desenvolvida (00 a 17 — gerada em lotes)
│   ├── protocolo-controle-claude.md           # As 5 Travas de Execução e Gabarito Pré-Envio de Prompts
│   ├── novos-motores-e-diretrizes-gdocs.md    # Desafios Camada 3, Active Recall JSON, Slides, Kokoro TTS
│   ├── estudo.md                              # Arquitetura funcional (Entra → Processa → Sai) e restrições
│   └── decisoes.md                            # Registro formal de decisões arquiteturais (ADRs 01 a 08)
├── referencias/
│   ├── gdocs-originais/                       # Cópia literal dos 6 Google Docs para paridade offline
│   ├── votsy-planejamento-original.md         # Conversão integral em Markdown do planejamento de 46 páginas
│   ├── mineracao-ciencia-livros-ferramentas.md# Dossiê de neurociência, livros fundamentais e ferramentas
│   └── visao-inicial-conversa.md              # Registro histórico do primeiro mapeamento conceitual
├── scripts/                                   # Scripts operacionais (Fase 2: Vault, Boot Científico, Notion)
├── src/                                       # Código-fonte da aplicação (Fase 3: Mesa de Estudo Ativo)
└── saida/                                     # Entregáveis, pacotes exportados e testes locais
```

---

## Fluxo de Desenvolvimento com Claude Code
1. Abrir o terminal na raiz deste repositório.
2. Seguir o protocolo e os prompts prontos em [`docs/protocolo-controle-claude.md`](docs/protocolo-controle-claude.md).
3. Validar entregas e pontos de parada (`PARE`) em [`ESTADO.md`](ESTADO.md).
