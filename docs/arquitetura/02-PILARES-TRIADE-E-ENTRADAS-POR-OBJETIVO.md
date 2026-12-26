# 02 — Pilares, Tríade e Arquitetura de Entradas (Macro → Micro)

> **Lote 1 · Fundação** · **Autoria:** Vinicius Losi e Lucas · Origem: Seção 2 do original (Pilares) + jornada da Seção 3 + Perspectiva A (Tríade, Interface Geral, Entradas isoladas) + Conflitos 2 e 3 do `00-MAPA` + ADR-04.
> Navegação: [Índice](00-INDICE-GERAL.md) · Anterior: [01 — Visão](01-VISAO-GERAL-PROPOSITO-E-DEGRAUS.md) · Próximo: [03 — Motor de Rotina](03-MOTOR-DE-ROTINA-ACTIVE-RECALL-ESTOCASTICO-E-DESAFIOS.md)

---

## 1. Os pilares do produto

O documento original definia três pilares. A Perspectiva A acrescentou dois que já estavam implícitos na conversa. Pela Regra da Soma, ficam os cinco.

| # | Pilar | Origem | Pergunta que ele responde |
| :--- | :--- | :--- | :--- |
| P1 | **Captura e Estruturação de Ideias** | Original §2 | Como o que eu penso e leio vira conhecimento organizado, sem sair do fluxo? |
| P2 | **Estudo Ativo e Retenção** | Original §2 | Como eu provo que sei, e como não esqueço? |
| P3 | **Comunidade Gratuita** | Original §2 | Como isso chega a outras pessoas sem custo? *(Degraus 2 e 3)* |
| P4 | **Rotina e Consistência** | Perspectiva A | Como eu começo hoje, mesmo cansado, e continuo amanhã? |
| P5 | **Profundidade por Lentes** | Perspectiva B (§5–9, §16) | Como cada matéria é explicada do jeito que a natureza dela exige? |

**Detalhe dos pilares originais (preservado):**
- **P1:** entrada rápida de conceitos, resumos e insights (texto e voz); organização por temas, trilhas e conexões entre ideias.
- **P2:** transformar anotações em revisão ativa (perguntas, flashcards, explicação com as próprias palavras, técnica Feynman); ciclos de revisão espaçada para fixação de longo prazo.
- **P3:** compartilhar trilhas, materiais, baralhos e guias criados pelos usuários; atrito mínimo para entrar, estudar e colaborar.

Os pilares P4 e P5 são desenvolvidos, respectivamente, no [03 — Motor de Rotina](03-MOTOR-DE-ROTINA-ACTIVE-RECALL-ESTOCASTICO-E-DESAFIOS.md) e nos arquivos de lentes (08 a 14) e no [17 — Autoquestionamento](17-MOTOR-DE-AUTOQUESTIONAMENTO-PRE-SINTESE.md).

---

## 2. A Tríade Fundamental: Registro → Visualização → Interação

Todo recurso do Vorticy é desenhado passando pelas três camadas. Se um recurso não tem as três, está incompleto.

```mermaid
flowchart LR
    R["REGISTRO<br/>o que entra e fica guardado"] --> V["VISUALIZAÇÃO<br/>como aparece e se organiza"]
    V --> I["INTERAÇÃO<br/>como eu ajo e provo domínio"]
    I -->|"erros, dúvidas, notas novas"| R
```

| Camada | Pergunta | Exemplos no Vorticy |
| :--- | :--- | :--- |
| **Registro** | O que é capturado e onde fica? | Barra Fixa de Rodapé, nota ancorada a um trecho, teletransporte do Notion, fontes do boot do Bloco, tag de erro, telemetria silenciosa. |
| **Visualização** | Como isso aparece de forma que eu entenda? | Mapa do Bloco (`.canvas`), grafo com estados de domínio, Trilho Bipartido de Lei Seca, quadros comparativos, Sandbox com sliders, painel da Sessão do Dia, **Modo Slides Escaneáveis**. |
| **Interação** | O que eu faço com isso para aprender? | Active Recall Estocástico, Desafio Feynman (texto ou voz), Desafios de Investigação Ativa (Camada 3), calibração de confiança, botão de dica, validar uma Ponte de Contexto sugerida. |

O ciclo fecha: o que acontece na Interação (um erro, uma dúvida, uma nota nova) volta como Registro. É isso que alimenta a telemetria ([16](16-DIAGNOSTICO-DE-INTERACAO-E-TELEMETRIA-PEDAGOGICA.md)) e o grafo vivo ([15](15-GRAFO-VIVO-E-INTEGRACAO-DE-NOVAS-DISCIPLINAS.md)).

**Exemplo aplicado — uma questão errada de Direito Administrativo:**
1. *Registro:* o erro é gravado com a tag `[Pegadinha]`, a confiança marcada (`Certeza`) e o artigo de lei envolvido.
2. *Visualização:* o nó "Atos Administrativos" muda de `Dominado` para `Em Retroalimentação`; o card aparece no Caderno de Erros Vivo ao lado do Trilho A (Lei Seca).
3. *Interação:* a revisão seguinte traz uma questão cirúrgica sobre a mesma pegadinha, não um card genérico.

---

## 3. Arquitetura Macro → Micro

O estudante tem vários objetivos ao mesmo tempo (um concurso, um livro, uma área de repertório, uma habilidade prática). Misturar tudo numa tela gera dispersão. Separar demais gera ilhas que nunca conversam. A arquitetura resolve isso em dois níveis.

```mermaid
flowchart TB
    subgraph MACRO["INTERFACE GERAL (Hub Macro)"]
        HG["Visão dos objetivos · prioridade · consistência da semana · Sessão de Hoje"]
    end
    subgraph MICRO["INTERFACES INTERNAS (um Bloco por objetivo)"]
        B1["Bloco: Concurso X<br/>Modo Prova · Base Fechada"]
        B2["Bloco: Economia<br/>Modo Imersão · Mineração"]
        B3["Bloco: Dominar um Livro<br/>Modo Imersão · Base Fechada"]
        B4["Bloco: Cálculo<br/>Modo Imersão · Mineração"]
    end
    HG --> B1 & B2 & B3 & B4
    B2 -. "Ponte de Contexto (validada pelo humano)" .- B4
```

### 3.1. Interface Geral (Macro)
- Mostra **todos os objetivos ativos** e a prioridade de cada um.
- Mostra **consistência**, não volume: sequência de dias, Sessões concluídas na semana, revisões em dia. O horizonte é curto (dia e semana), nunca "faltam 340 dias".
- Contém o botão **"Iniciar Sessão de Hoje"**, que decide sozinho por onde começar (ver [03](03-MOTOR-DE-ROTINA-ACTIVE-RECALL-ESTOCASTICO-E-DESAFIOS.md)).
- Hospeda o **Conselho de Classe Semanal** (revisão do que funcionou na semana).
- **Não** mostra conteúdo de estudo. Quem quer estudar entra num Bloco.

### 3.2. Interface Interna do Bloco (Micro)
- Ambiente **isolado** e focado em um único objetivo.
- Tem seu próprio mapa (`00-Mapa-do-Bloco.canvas`), suas notas, sua fila de revisão, suas fontes no subterrâneo `.vorticy/` e sua lente predominante.
- Barra Fixa de Rodapé sempre presente para captura rápida.

### 3.3. Tipos de Bloco (exemplos da Perspectiva A)
| Tipo | Exemplo | Lente predominante | Modo sugerido |
| :--- | :--- | :--- | :--- |
| Concurso / Prova | Concurso X, ENEM, Militar | Concursos e Direito Bipartido (13) | Prova |
| Repertório / Área | Economia, Geopolítica, História | Humanas (08), Geografia (11) | Imersão |
| Dominar um Livro | Um livro específico | Leitura Densa e Domínio de Livros (14) | Imersão, Base Fechada |
| Exatas | Cálculo, Física | Exatas e Sandbox (09) | Imersão |
| Habilidade Prática | Programação, finanças pessoais | Computação (12) ou a mais próxima | Imersão |

O tipo é só uma sugestão inicial de configuração. O usuário pode mudar tudo.

---

## 4. As duas chaves de configuração de cada Bloco

Estas duas chaves são a forma concreta de aplicar os Conflitos 2 e 3 do `00-MAPA` sem excluir nenhuma das perspectivas.

### 4.1. Modo do Bloco (controla a visibilidade do grafo) — Conflito 2
| Modo | Para quando | Comportamento do grafo interdisciplinar |
| :--- | :--- | :--- |
| **Prova / Reta Final** | Data de prova próxima, foco em banca | Conexões ficam silenciosas em 2º plano. Só aparecem por clique em *Ponte de Contexto*. |
| **Imersão / Repertório** | Aprender a fundo, sem prazo curto | Grafo vivo e pontes em destaque, sugestões inter e transdisciplinares ativas. |

### 4.2. Escopo de Fontes (controla a mineração) — Conflito 3
| Escopo | Para quando | Comportamento |
| :--- | :--- | :--- |
| **`[100% Fiel à Minha Base]`** | Edital e material do cursinho, tese de um autor específico | Síntese usa **só** o que o usuário trouxe. Nada externo é injetado. |
| **`[Expandir com Mineração Confiável]`** | Repertório, área nova, corrigir vieses locais | Primeiro consulta o que já está consolidado no cérebro local (*Vault-First*); só depois o boot do Bloco e as buscas trazem fontes Tier 1–3, ancoradas em livros-base (ver [06](06-CURADORIA-VAULT-FIRST-BUSCA-CIENTIFICA-E-MINERACAO.md)). Mineração **sob demanda** no Degrau 1. |

As duas chaves são independentes: um Bloco pode ser *Prova + Base Fechada* (concurso) ou *Imersão + Base Fechada* (dominar um livro) ou *Imersão + Mineração* (Economia).

> **Proposta provisória:** as chaves também podem ser definidas por **Módulo** dentro do Bloco, não só no Bloco inteiro (ex.: um Bloco de concurso em Modo Prova com o módulo de Atualidades em Mineração). O padrão é herdar do Bloco.

---

## 5. A jornada principal do usuário

O original define a jornada **Capturar ideia → Estruturar/Estudar → Revisar → Compartilhar**. A Perspectiva A acrescenta o começo (abrir o Bloco com conhecimento antes da pasta) e o laço de rotina. A jornada unificada:

```mermaid
flowchart LR
    A["1. Abrir Bloco<br/>boot de fontes + teletransporte"] --> B["2. Mapear<br/>árvore do conhecimento<br/>(antes → depois, lacunas)"]
    B --> C["3. Sessão do Dia<br/>estudar em camadas"]
    C --> D["4. Capturar<br/>Barra Fixa, notas ancoradas"]
    C --> E["5. Extrair e Revisar<br/>FSRS, Feynman, erros"]
    D --> E
    E -->|"telemetria, lacunas"| C
    E --> F["6. Exportar e Compartilhar<br/>Slides · NotebookLM · (Degraus 2 e 3)"]
```

Os passos 1, 2 e 6 acontecem raramente (abrir um Bloco, reorganizar, exportar slides ou pacote NotebookLM, compartilhar). Os passos 3, 4 e 5 são o **laço diário**, e é nele que o produto ganha ou perde.

---

## 6. Diretrizes de interface (preservadas do original §3)

- **Clareza e minimalismo cognitivo:** interface limpa, foco total na retenção, carga cognitiva mínima.
- **Modularidade e componentização:** design system de blocos reutilizáveis (cards, tooltips, painéis laterais, blocos de teoria e exatas).
- **Fluidez multimodal:** transição suave entre leitura, sandbox, grafo e revisão ativa.
- **Acessibilidade e responsividade:** legível e ergonômico em diferentes dispositivos.

Ferramentas de design e stack estão em [07 — Estrutura Técnica](07-ESTRUTURA-TECNICA-VOZ-KOKORO-E-ROTEIRO.md).

---

## 7. Pontos em aberto (decisão do Lucas)

| # | Ponto | Proposta provisória |
| :--- | :--- | :--- |
| 1 | **"Entrada" ou "Bloco"?** Os dois termos aparecem para a mesma coisa. | Usar **Bloco** como termo oficial (é o que aparece no `ESTADO.md` e na estrutura de pastas) e citar "Entrada" só como sinônimo histórico. |
| 2 | Chaves de Modo e Escopo valem por Bloco ou também por Módulo? | Por Bloco, com sobrescrita opcional por Módulo (§4). |
| 3 | O Pilar P3 (Comunidade) entra no Degrau 1? | Não. Fica documentado e só é construído no Degrau 2. |

---

## 8. Rastreabilidade

| Trecho | Fonte |
| :--- | :--- |
| §1 | Original §2 · `00-MAPA` §1 |
| §2 | `00-MAPA` §1 (Tríade), §4 (Registro onipresente) e §8 · `novos-motores` §1, §2, §4 |
| §3 | `00-MAPA` §1 (Macro → Micro) · `docs/estudo.md` §3.1 |
| §4 | `00-MAPA` Conflitos 2 e 3 · ADR-04 · ADR-07 (*Vault-First*) |
| §5 | Original §3 (Jornada) e §4 (Etapa 2) · `00-MAPA` §6 |
| §6 | Original §3 (Diretrizes de Modelagem da Interface) |
