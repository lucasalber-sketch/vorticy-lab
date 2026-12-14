# 03 — Arquitetura Conceitual e Decisões em Aberto

Este documento organiza as fronteiras conceituais do **Vorticy Lab** e lista os insumos/decisões que precisam ser fechados antes de iniciarmos o código em `src/`.

---

## 1. Hierarquia Conceitual do Sistema

1. **Interface Geral (Hub Macro)**
   - Lista e prioriza as **Entradas (Objetivos)** ativas do usuário.
   - Protege o foco (mecanismos anti-dispersão: limite recomendado de frentes simultâneas, foco do dia, status de consistência global).
2. **Entrada (Workspace de um Objetivo)**
   - Possui uma **Finalidade / Perfil** (`Prova`, `Livro`, `Exatas`, `Imersão/Repertório`, `Habilidade Prática`) que define os padrões iniciais da Tríade.
   - Contém sua própria **Base de Conhecimento** (PDFs, notas, editais, transcrições), sua **Grade / Mapa em Camadas** e seu **Ciclo de Execução Diária**.
3. **Unidades Atômicas de Conhecimento**
   - **Fonte:** Documento bruto importado (PDF, vídeo transcrito, livro, edital).
   - **Nota de Consulta:** Material de referência e "estacionamento de detalhes" (fora da fila de repetição espaçada).
   - **Conceito / Tópico:** Nó da grade com estado de Camada (`Camada 1`, `Camada 2`, `Camada 3`) e nível de Domínio.
   - **Card / Item de Extração:** Unidade ativa com `Frente`, `Gatilho/Dica`, `Resposta Direta`, `Base Teórica`, `Pegadinha da Banca` e `Aprofundamento Opcional`.

---

## 2. Decisões e Insumos em Aberto (Backlog de Definição)

Antes de estruturar o banco de dados e o código-fonte, vamos fechar os seguintes pontos:

- [ ] **Insumo 1 — Filtro de Conhecimento:** Como o sistema (e o usuário) filtra, prioriza e recorta o que realmente importa dentro de materiais extensos (PDFs, livros, aulas).
- [ ] **Insumo 2 — Schema Padrão de Entrada e Card:** Definir os campos exatos de uma `Entrada`, de um `Tópico` (3 camadas) e de um `Card` para suportar múltiplos nichos sem virar um formulário complexo.
- [ ] **Insumo 3 — Estratégia para Grandes Bancos de Questões:** Como ingerir, indexar e cruzar questões de provas anteriores por `banca`, `assunto` e `modelo` (fonte dos dados, armazenamento e busca).
- [ ] **Insumo 4 — Mecanismo Anti-Dispersão na Interface Geral:** Como equilibrar a liberdade de criar várias entradas com proteção real de foco e rotina.
- [ ] **Insumo 5 — Stack Técnica do MVP:** Definir frontend, backend, banco de dados (relacional + busca vetorial/RAG para a base de conhecimento) e engine de visualização matemática.
