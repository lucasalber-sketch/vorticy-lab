# Protocolo de Controle, Travas de Execução e Gabarito de Prompts (Claude Code)

> **Autoria Oficial do Projeto:** Desenvolvido exclusivamente por **Vinicius Losi** e **Lucas**.  
> **Objetivo deste documento:** Garantir controle total sobre o **Claude Code** (ou qualquer agente executor), impedindo desvios de escopo, edições não autorizadas, perda de contexto entre sessões ou degradação arquitetural.

---

## 1. As 5 Travas Obrigatórias de Execução (Gatekeeper do Agente)

Antes de propor arquitetura, instalar pacotes, alterar arquivos ou gerar sínteses, o agente **DEVE** passar pelas 5 travas abaixo:

1. **Trava 1 — Alinhamento ao Contexto Mestre & Regra da Soma:**
   - Nenhuma funcionalidade, mudança estrutural ou corte pode contradizer `00-MAPA-DE-PERSPECTIVAS-E-CONFLITOS.md`, `docs/estudo.md`, `docs/decisoes.md` e `referencias/votsy-planejamento-original.md`.
   - Nada das duas perspectivas é excluído sem ordem explícita dos autores.
2. **Trava 2 — Escopo Estrito por Prompt (Proibição de "Melhorias Extras" Não Pedidas):**
   - O agente só pode criar ou editar os arquivos **explicitamente listados no escopo da tarefa aprovada**.
   - É estritamente proibido refatorar arquivos vizinhos, trocar bibliotecas decididas, apagar comentários/notas originais ou instalar dependências globais por conta própria.
3. **Trava 3 — Autoquestionamento Epistemológico Pré-Síntese:**
   - Qualquer motor ou prompt de geração de conteúdo de estudo implementado deve respeitar o ciclo de *Autoquestionamento Pré-Síntese* (Contexto, Formalismo da Disciplina e Multimodalidade Declarativa), bloqueando textos genéricos/rasos.
4. **Trava 4 — Whitelist de Fontes (STS Tier 1–3) & Curadoria *Vault-First*:**
   - Priorizar consulta ao cérebro local consolidado (Obsidian + `.vorticy/`) antes de buscas externas redundantes.
   - Em buscas externas, aplicar rigorosamente os Tiers de confiança (STS), triangulação com livros-base/estudos revisados e isolamento jurisdicional (`BR` para Direito/Concursos brasileiros).
5. **Trava 5 — Camadas Não-Destrutivas, Backup & Privacidade:**
   - Preservar pontes interdisciplinares sem poluir o foco de prova; manter separação entre Vitrine Obsidian limpa e Subterrâneo `.vorticy/`.
   - Fazer backup antes de operações que reescrevam índices/estados e **jamais expor ou commitar chaves de API (`.env`), dados pessoais sensíveis ou e-mails privados**.

---

## 2. Gabarito Oficial Pré-Envio de Prompts (Para Comandar o Claude com Precisão)

Sempre que iniciar uma tarefa no Claude Code (ou quando o próprio Claude propuser o próximo passo antes de executar), utilize este gabarito curto de **6 linhas**:

```markdown
### TAREFA — [Nome curto da entrega]
1. **Fase atual (`ESTADO.md`):** [Ex.: Fase 1 — Documentação Modular | ou Fase 2.1 — Vault Portátil]
2. **Objetivo exato:** [O que precisa existir ao final deste passo em 1–2 frases]
3. **Arquivos permitidos:** [Lista exata de arquivos que podem ser criados/editados]
4. **TRAVAS (O que NÃO mudar):** [Ex.: Não instalar pacotes sem pedir; não tocar em referencias/; não alterar docs/decisoes.md]
5. **Critério de pronto / Teste:** [Como validar objetivamente que funcionou]
6. **Fechamento obrigatório:** Atualizar `ESTADO.md` com o que foi feito e PARAR aguardando aprovação.
```

---

## 3. Ciclo Operacional de Cada Sessão no Claude Code (Ponte Viva `SINCRONIA.md`)

```mermaid
flowchart LR
    A["1. /sincronizar\nLer SINCRONIA.md + ESTADO.md"] --> B["2. Puxar Discussões &\nGabarito da Tarefa"]
    B --> C["3. Checar as 5 Travas\n+ Confirmar com Usuário"]
    C --> D["4. Executar APENAS\nos Arquivos Permitidos"]
    D --> E["5. Atualizar ESTADO.md +\nRegistrar [CLAUDE -> VORTICY]"]
    E --> F["6. PARE\nRelatar e Aguardar"]
```

- **Atalho rápido no Claude Code:** Basta digitar **`/sincronizar`** (comando definido em `.claude/commands/sincronizar.md`) ou pedir *"puxa a sincronia"* sempre que houver uma nova conversa/registro feito no chat do Vorticy (Antigravity).

---

## 4. Prompts Prontos de Partida (Copiar e Colar no Claude Code)

### Prompt 0 — Boot e Captura Total de Contexto *(1ª abertura na pasta)*
```text
Leia CLAUDE.md e siga estritamente a ordem de leitura indicada lá (ESTADO.md, 00-MAPA-DE-PERSPECTIVAS-E-CONFLITOS.md, docs/ e referencias/). Não altere nenhum arquivo ainda. Confirme em até 10 linhas que capturou as duas perspectivas, os novos motores e as 5 travas de controle, e aguarde minha escolha de qual tarefa iniciar.
```

### Prompt 1A — Caso queira começar desenvolvendo a Documentação Modular (`Fase 1`)
```text
TAREFA — Lote 1 da Documentação Modular (Arquivos 00 a 04)
1. Fase atual (ESTADO.md): Fase 1 — Suíte Modular de Documentação Desenvolvida.
2. Objetivo exato: Criar os primeiros 5 arquivos desenvolvidos em docs/arquitetura/ (00-INDICE-GERAL.md até 04-CEREBRO-PORTATIL-OBSIDIAN-E-CAPTURA-ONIPRESENTE.md), unindo as seções correspondentes das 46 páginas com os motores da Perspectiva A e de docs/novos-motores-e-diretrizes-gdocs.md, sem duplicações.
3. Arquivos permitidos: docs/arquitetura/00-*.md até 04-*.md e ESTADO.md.
4. TRAVAS (O que NÃO mudar): Não tocar em referencias/, CLAUDE.md, docs/decisoes.md nem criar código em scripts/ ainda.
5. Critério de pronto: Os 5 arquivos criados com profundidade técnica, diagramas Mermaid quando útil e links internos consistentes.
6. Fechamento obrigatório: Atualizar ESTADO.md marcando o Lote 1 e PARAR para minha revisão.
```

### Prompt 1B — Caso queira começar direto pelo Protótipo do Cérebro Obsidian + Boot do Bloco (`Fase 2`)
```text
TAREFA — Esqueleto do Cérebro Portátil (Obsidian + .vorticy/)
1. Fase atual (ESTADO.md): Fase 2.1 — Inicializador de Vault Portátil.
2. Objetivo exato: Propor o desenho exato das tabelas SQLite do subterrâneo (.vorticy/) e dos templates Markdown/YAML da vitrine Obsidian (incluindo o contrato JSON do Active Recall Estocástico e o manifesto do Notion) antes de escrever o script inicializador.
3. Arquivos permitidos: Nenhum código ainda — apresente a proposta técnica no chat primeiro.
4. TRAVAS (O que NÃO mudar): Zero instalação de pacotes e zero alteração nos documentos existentes antes do meu "aprovado".
5. Critério de pronto: Proposta enxuta, 100% compatível com modo pendrive e RTX 2050 (4 GB VRAM).
6. Fechamento obrigatório: PARAR após apresentar a proposta e aguardar meu ok.
```
