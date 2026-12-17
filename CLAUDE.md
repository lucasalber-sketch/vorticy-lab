# CLAUDE.md — Vorticy Lab

Projeto em `c:\Users\win11\Desktop\pessoal-projects\vorticy-lab`, conectado ao ecossistema local do hub **`../mcp-app-diversas`**.

---

## 1. Instrução Obrigatória de Início (Primeira Coisa ao Abrir o Projeto)

Antes de propor, editar ou executar qualquer tarefa, **leia nesta ordem exata** os arquivos Markdown já preparados neste diretório:

1. **`ESTADO.md`** — Onde paramos, diagnóstico completo do acervo e o **Plano Mestre de Execução em Fases**.
2. **`00-MAPA-DE-PERSPECTIVAS-E-CONFLITOS.md`** — Como as **duas perspectivas do projeto** se unem sem excluir nada, a resolução dos 5 conflitos arquiteturais e os novos motores (Barra Fixa de Captura, Teletransporte do Notion, Busca Científica Multi-IA e Cérebro Obsidian + `.vorticy/`).
3. **`docs/estudo.md`** e **`docs/decisoes.md`** — Estrutura `Entra → Processa → Sai`, restrições de hardware (`RTX 2050 4 GB VRAM`) e decisões arquiteturais (ADRs 01 a 04).
4. **`referencias/votsy-planejamento-original.md`** — Conversão integral em Markdown das **46 páginas (18 seções)** do documento `votsy-planejamento.md.docx`.
5. **`referencias/mineracao-ciencia-livros-ferramentas.md`** — Repertório minerado de neurociência (Huberman, Eslen, sistema PERIO), livros (Mortimer Adler, *Make It Stick*, Oakley, Kahneman, Zettelkasten) e benchmark de ferramentas.

> **Comportamento na 1ª resposta ao usuário:**
> Assim que terminar a leitura silenciosa dos arquivos acima, confirme em poucas linhas que capturou 100% do contexto (Perspectiva A + Perspectiva B + Arquitetura Obsidian/Notion/Busca Científica) e **aguarde a orientação do Lucas** sobre por qual frente ou etapa do `ESTADO.md` ele quer começar. **Não instale dependências nem gere código antes do comando dele.**

---

## 2. Regras Inegociáveis do Projeto

- **Regra da Soma (Zero Exclusão):** Nenhuma ideia das duas perspectivas deve ser descartada. Quando houver tensão entre liberdade de rotina e rigor das lentes, aplique as conciliações de `00-MAPA-DE-PERSPECTIVAS-E-CONFLITOS.md` (*Rigor máximo para a IA, liberdade total para o humano*).
- **Resolver o Nosso Problema Sem Virar Problema Nosso:** Prioridade zero é funcionar na rotina real do Lucas com custo operacional ~R$ 0 e manutenção leve, antes de abrir para amigos ou escalar na web.
- **Organizar o Conhecimento Antes da Pasta:** Todo novo Bloco começa mapeando a estrutura real do tema por fontes confiáveis e método científico/literário/psicológico; a organização de páginas (inclusive vindas do Notion) e da pasta física é consequência dessa árvore do conhecimento.
- **Cérebro Portátil em Duas Camadas ("Modo Pendrive"):**
  - **Vitrine Limpa (Obsidian Vault):** Apenas conhecimento estruturado e notas humanas em `.md` + YAML + `[[Wikilinks]]` + `.canvas` + `assets/` com caminhos relativos.
  - **Subterrâneo do Motor (`.vorticy/` oculto no Obsidian):** Banco embarcado (`SQLite` + `sqlite-vec` / `LanceDB`) para guardar as centenas de fontes brutas mineradas no boot do Bloco, vetores, fila FSRS, telemetria e backups automáticos anti-perda.
- **Hardware Local (`NVIDIA RTX 2050 — 4 GB VRAM`):** Use a GPU local para embeddings, busca vetorial, Whisper e triagem leve; nunca force LLMs locais pesados para síntese complexa — use scripts determinísticos fortes em volta da busca alimentando IAs gratuitas plugadas.
- **Segurança & Higiene:**
  - Nunca versionar `.env`, chaves de API ou backups brutos pesados.
  - Nunca sobrescrever ou apagar notas autorais do usuário sem backup prévio e preservação em `_importado-notion/` ou `.vorticy/backups/`.
  - Nunca editar `../mcp-app-diversas/central/usuario.json` (integrações com o hub são somente leitura, ex.: scripts de transcrição).

---

## 3. Protocolo Contínuo de Trabalho
- Trabalhar **um passo/frente por vez**, validando com o usuário nos pontos **`PARE`** definidos em `ESTADO.md`.
- Ao iniciar e ao encerrar qualquer sessão, **atualizar `ESTADO.md`** e registrar novas escolhas técnicas em **`docs/decisoes.md`**.
