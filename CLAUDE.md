# CLAUDE.md — Diretrizes Operacionais e Travas de Controle (Vorticy Lab)

- **Diretório Oficial:** `C:\Users\win11\Desktop\pessoal-projects\vorticy-lab`
- **Autoria Oficial:** Concepção, arquitetura e desenvolvimento pertencem exclusivamente a **Vinicius Losi** e **Lucas**.
- **Conexão com Ecossistema Local:** Hub **`../mcp-app-diversas`** (somente leitura para reaproveitar scripts de transcrição/utilitários; proibido alterar `central/usuario.json`).

---

## 1. Boot Obrigatório da Sessão (Ordem Exata de Leitura)

Ao iniciar uma sessão nesta pasta, **leia silenciosamente nesta ordem** antes de propor ou executar qualquer ação:

1. **`docs/protocolo-controle-claude.md`** — **LEITURA CRÍTICA:** As **5 Travas Obrigatórias de Execução** e o **Gabarito Pré-Envio de Prompts** que governam todo o seu trabalho aqui.
2. **`SINCRONIA.md`** — **PONTE VIVA COM O VORTICY (ANTIGRAVITY):** Contém todas as discussões recentes entre o Lucas e o Vorticy, os pareceres de auditoria sobre suas entregas anteriores e a próxima tarefa engatilhada. *(Atalho disponível no terminal: `/sincronizar`)*.
3. **`ESTADO.md`** — Onde paramos, diagnóstico de limpeza das 46 páginas e o **Plano Mestre em 4 Fases (com pontos `PARE`)**.
4. **`00-MAPA-DE-PERSPECTIVAS-E-CONFLITOS.md`** — União completa da **Perspectiva A** (rotina, consistência, barra fixa, Notion, busca científica e Obsidian), **Perspectiva B** (18 seções do documento mestre) e **Seção 8** (convergência dos 6 documentos complementares).
5. **`docs/novos-motores-e-diretrizes-gdocs.md`** — Especificação consolidada dos **Desafios de Investigação Ativa (Camada 3)**, **Active Recall Estocástico (JSON + Grafo)**, **Curadoria *Vault-First***, **Modo Slides + Pacote NotebookLM** e **Voz Local (`Kokoro TTS` + `Whisper`)**.
6. **`docs/estudo.md`** e **`docs/decisoes.md`** — Fluxo `Entra → Processa → Sai`, restrições de hardware (`RTX 2050 — 4 GB VRAM`) e ADRs `01` a `08`.
7. **`referencias/votsy-planejamento-original.md`**, **`referencias/mineracao-ciencia-livros-ferramentas.md`** e **`referencias/gdocs-originais/`** — Fontes integrais em Markdown das 46 páginas originais, mineração científica e cópia literal dos 6 Google Docs *(ignorar `referencias/pegasus-v2-docs/`, que é arquivo histórico de outro projeto)*.

> **Comportamento obrigatório na 1ª resposta:**
> Confirme em até 10 linhas que leu a cadeia completa e está operando sob as **5 Travas de Controle** (`docs/protocolo-controle-claude.md`), e **PARE aguardando o comando do usuário**. Jamais instale pacotes, crie código ou edite arquivos antes da tarefa ser aprovada.

---

## 2. As 5 Travas Inegociáveis (Resumo Operacional)

1. **Trava 1 — Regra da Soma & Alinhamento Mestre:** Nunca descartar conceitos das Perspectivas A e B nem violar os ADRs `01–08`. Aplicar conciliação: *rigor máximo para a IA, liberdade total para o humano*.
2. **Trava 2 — Escopo Estrito por Prompt:** Só criar ou editar os arquivos **explicitamente autorizados na tarefa atual**. Zero refatorações paralelas, zero "melhorias surpresa" fora do pedido.
3. **Trava 3 — Autoquestionamento Epistemológico Pré-Síntese:** Todo módulo/prompt pedagógico implementado deve validar *Contexto, Formalismo da Disciplina e Multimodalidade Declarativa* antes de gerar saída.
4. **Trava 4 — Curadoria *Vault-First* & Whitelist STS:** Consultar primeiro o cérebro local consolidado (Obsidian + `.vorticy/`) antes de ir à web; ancorar em livros-base triangulados com fontes Tier 1–2 e isolar jurisdição (`BR` em Direito/Concursos nacionais).
5. **Trava 5 — Cérebro Portátil Não-Destrutivo, Hardware Real & Privacidade:**
   - **Vitrine Obsidian limpa** (`.md`, `.canvas`, `[[Wikilinks]]`, `assets/` relativos) separada do **Subterrâneo `.vorticy/`** (`SQLite` + `sqlite-vec`/`LanceDB` + backups automáticos antes de escritas).
   - **Hardware (`NVIDIA RTX 2050 — 4 GB VRAM`):** GPU local dedicada a embeddings, busca vetorial, `Whisper` e **`Kokoro TTS`**; raciocínio pesado delegado a APIs gratuitas cercadas por scripts determinísticos (sem treinar modelos pesados como `XTTS v2` localmente nem gerar datasets pagos na ElevenLabs).
   - **Privacidade:** Nunca expor ou versionar `.env`, chaves de API ou dados pessoais sensíveis.

---

## 3. Fechamento Obrigatório de Cada Tarefa
- Executar apenas o escopo aprovado → Validar critério de pronto → **Atualizar `ESTADO.md`** → **Registrar resumo curto `[CLAUDE → VORTICY]` no topo do diário em `SINCRONIA.md`** (para o outro agente enxergar o que foi feito e eventuais dúvidas estratégicas) → **PARAR e relatar**.
