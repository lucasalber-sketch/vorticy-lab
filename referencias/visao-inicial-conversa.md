# 01 — Visão e Mapeamento do Produto (Vorticy Lab)

> Documento vivo de descoberta e registro de ideias. Consolida o propósito, os pilares, a arquitetura de experiência e os mecanismos de qualidade do estudo definidos para o **Vorticy Lab**.

---

## 1. Propósito Central
- **Objetivo maior:** Não apenas organizar conhecimento, mas **mudar a rotina** de uma pessoa e ajudá-la a construir e manter **consistência** nos estudos.
- **Problema atacado:** A dificuldade de começar a estudar sozinho ou de montar um preparo decente (como para uma prova de concurso ou para se tornar especialista em um assunto) sem o suporte estrutural de uma escola ou universidade.
- **Acessibilidade:** Tornar uma estrutura de aprendizado de alto nível viável para qualquer pessoa.

---

## 2. Pilares do Produto
1. **Unir processo + ferramentas:** Conectar não só ferramentas isoladas (ex.: revisão espaçada estilo Anki, anotações/documentos, agendamento de tarefas, ecossistema Google, IA — apenas referências iniciais, sem se prender a elas), mas o **processo de aprendizagem** de ponta a ponta.
2. **Modelo "Escola / Universidade Pessoal":** Permitir que a própria pessoa gerencie e personalize sua estrutura de ensino — grade curricular, planejamento de aulas, objetivos, controles e acompanhamento.
3. **Agnóstico a métodos de estudo:** A ferramenta **não impõe** um método específico. Ela fornece a estrutura e os controles para suportar diversos métodos escolhidos pela pessoa, adaptados à sua rotina real.
4. **Foco em consistência:** Controles, metas e mecanismos voltados para sustentar o hábito e evitar o abandono.

---

## 3. Arquitetura de Experiência: Entradas por Objetivo

A plataforma se organiza em **dois níveis de interface**, permitindo múltiplos objetivos sem perder o foco dentro de cada um:

```mermaid
flowchart TD
    Hub["Interface Geral (Visão Macro)"] --> Obj1["Entrada: Concurso X"]
    Hub --> Obj2["Entrada: Assunto de Interesse Y"]
    Hub --> Obj3["Entrada: Especialização Z"]
    Obj1 --> Int1["Interface Interna Própria\n(Grade, aulas, metas e conhecimento só do Concurso X)"]
    Obj2 --> Int2["Interface Interna Própria\n(Estrutura e recursos só do Assunto Y)"]
    Obj3 --> Int3["Interface Interna Própria\n(Estrutura e recursos só da Especialização Z)"]
```

- **Interface Geral (Macro):** Espaço onde a pessoa cria, visualiza e segmenta suas diferentes **entradas (objetivos)** — por exemplo, passar em um concurso, estudar um tema de interesse pessoal, dominar um livro, etc.
- **Interface Interna (Micro / Escopo do Objetivo):** Ao entrar em um objetivo, o usuário acessa um ambiente próprio e isolado, dedicado exclusivamente àquele propósito (estruturando conhecimento e rotina como uma universidade faria para aquele curso/objetivo).

> **Ponto de atenção (Risco de Dispersão):** Ter múltiplas entradas/objetivos pode gerar dispersão se a pessoa segmentar demais ou tentar abraçar frentes demais ao mesmo tempo. A Interface Geral precisará ajudar a priorizar e proteger o foco.

---

## 4. Base de Conhecimento do Usuário (Ingestão & Derivação)
- **Entrada multi-fonte:** Opção para a pessoa acrescentar sua própria base de conhecimento (documentos, PDFs, transcrições de vídeos e outras fontes) dentro da ferramenta.
- **Organização e acessibilidade:** A plataforma organiza e separa esse material para que tudo o que a pessoa já possui fique estruturado e fácil de acessar.
- **Transformação em materiais de estudo:** A partir dessa base, a ferramenta permite trabalhar o conteúdo para gerar artefatos ativos — por exemplo, **geração automática de cards** (flashcards/revisão).

---

## 5. Recursos Dedicados por Tipo de Conteúdo (Exatas & Matemática Visual)
- Conteúdos de **ciências exatas** demandam uma experiência de interface própria e dedicada, indo além de texto estático.
- Suporte a **matemática visual**: não apenas cálculos básicos, mas também cálculos complexos com **gráficos interativos/visuais** e representações que facilitem o entendimento intuitivo do tópico.

---

## 6. Modos / Finalidades dentro de uma Entrada
Dentro de uma entrada, a finalidade do estudo pode variar (ou coexistir), mudando o foco dos recursos:
- **Estudo voltado para prova (Concursos, ENEM, vestibulares, provas militares):**
  - Uso de **editais e conteúdos programáticos** detalhados como espinha dorsal da grade.
  - Mapeamento da **variável banca** (qual é a banca, como ela cobra, padrões e perfil).
  - Mapeamento do **modelo de questões**.
  - Integração/ingestão de **grandes bases de questões de provas anteriores** para direcionar e otimizar a preparação.
- **Estudo para imersão / repertório:**
  - Foco em contato aprofundado com a matéria, construção de base sólida e ampliação de repertório de conhecimento, sem estar preso a um formato de prova.

---

## 7. Qualidade do Estudo & Resolução dos 5 Gargalos Recorrentes

Mecanismos estruturais definidos para garantir **qualidade real de aprendizado** (e não apenas horas sentadas):

1. **Validação Real de Aprendizado (Esforço vs. Domínio):**
   - Separar métricas de **Esforço/Constância (Input)** (tempo lendo, assistindo, grifando) de **Domínio (Output)**.
   - Gráficos de tempo não validam aprendizado. O domínio só sobe mediante **Checkpoints de Extração** escolhidos pelo usuário (Recordação Livre de 1 min avaliada por IA contra a base, Cards de revisão ativa ou Micro-bateria de questões).
2. **Revisão Espaçada Sem "Bola de Neve" + Avanço em Camadas:**
   - **Separar "Nota de Consulta" de "Card de Revisão":** Não usar a fila de revisão espaçada como bloco de notas de releitura passiva.
   - **Estudo em Camadas (Passes):** Combater o perfeccionismo paralisante (*"só avanço quando dominar 100% do tópico"*). Dividir cada tópico em **Camada 1 (Tronco 80/20)**, **Camada 2 (Aprofundamento/Pegadinhas)** e **Camada 3 (Lapidação)** — o próprio sistema autoriza e incentiva o usuário a avançar após fechar a Camada 1.
   - **Amortecedor de Atraso:** Teto diário de revisões com redistribuição automática por peso quando o usuário falha alguns dias.
3. **Anatomia do Erro, Gatilhos/Dicas e Pegadinhas da Banca:**
   - **Botão "Pedir Gatilho/Dica" (Memória Assistida):** Ajuda a forçar a lembrança antes de ver o gabarito, mas conta como "meio-acerto" e reagenda o item sem dica para breve.
   - **Estrutura do Card/Questão (Conteúdo):** 1) Resposta/Explicação direta; 2) Base Teórica; 3) **Pegadinha da Banca** (como o conceito é distorcido em prova); 4) Aprofundamento opcional (*"Quero ir mais fundo"*).
   - **Diagnóstico do Erro (Estado do Usuário em 1 clique):** Ao errar, classificar entre `[Falta de Base]`, `[Caí na Pegadinha]`, `[Erro de Conta/Interpretação]` ou `[Cansaço/Desatenção]`. Erros por cansaço alertam queda de rendimento em vez de inflar revisões teóricas.
4. **Fim da Paralisia ao Sentar para Estudar (Planejador vs. Executor):**
   - Ao abrir um objetivo para estudar, exibir o botão **"Iniciar Sessão de Hoje"** com a fila já pronta (Aquecimento rápido com cards → Continuação do material exatamente onde parou → Fechamento ativo).
   - **Modo "Dia Ruim / Energia Baixa (15 min)":** Sessão curta e leve para manter a rotina viva nos dias de exaustão.
5. **Termômetros de Progresso Real:**
   - **Modo Prova:** Assertividade cruzada com **velocidade de resposta** + imunidade a pegadinhas.
   - **Qualquer Modo / Imersão (Desafio Feynman):** Explicar o tópico com as próprias palavras (em texto ou voz) como se fosse para um iniciante, em vários níveis de profundidade, com avaliação pela IA baseada nos materiais do usuário.
   - **Mapa de Cobertura por Camadas.**

---

## 8. Amplitude de Nichos & Casos de Uso das Entradas
- **Provas de Alta Concorrência:** Concursos públicos, ENEM, vestibulares, provas militares.
- **Domínio Profundo de um Livro:** Estudar uma obra específica para se tornar "especialista" naquele livro — reter os conceitos centrais, conectar ideias e discutir a obra de forma totalmente autônoma.
- **Estudos Pessoais e Profissionais:** Finanças pessoais, investimentos macroeconômicos, etc.
- **Habilidades Práticas / Aplicadas:** Ex.: aprender a usar redes sociais para monetização ou dominar uma ferramenta/ofício.

---

## 9. A Tríade Fundamental de Cada Recurso
Para cada tipo de estudo ou conteúdo dentro da plataforma, mapeamos três dimensões:
1. **Forma de Registro:** Como o conhecimento entra e é estruturado.
2. **Forma de Visualização:** Como o usuário enxerga o conhecimento e a evolução.
3. **Forma de Interação:** Como o usuário trabalha ativamente sobre aquilo.

> **Estratégia de Evolução (Repertório antes de Personalização):** Antes de abrir a camada de personalização livre para o usuário, consolidamos um repertório forte (ciência da mente/corpo, livros de referência e ferramentas consolidadas de mercado) que define os padrões da plataforma.


---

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

