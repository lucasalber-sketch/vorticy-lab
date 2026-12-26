# 03 — Motor de Rotina, Active Recall Estocástico e Desafios de Investigação

> **Lote 1 · Fundação** · **Autoria:** Vinicius Losi e Lucas · *(Novo — Perspectiva A + 6 Google Docs)* · Origem: os 5 Mecanismos de Qualidade do `00-MAPA` §1 + `docs/novos-motores-e-diretrizes-gdocs.md` §1–2 + ADR-05 + `referencias/mineracao-ciencia-livros-ferramentas.md` (Huberman, Eslen, PERIO, livros e ferramentas) + Conflitos 1 e 4 do `00-MAPA` + Seção 14 do original (ponte com telemetria).
> Navegação: [Índice](00-INDICE-GERAL.md) · Anterior: [02 — Pilares e Entradas](02-PILARES-TRIADE-E-ENTRADAS-POR-OBJETIVO.md) · Próximo: [04 — Cérebro Portátil](04-CEREBRO-OBSIDIAN-CAPTURA-SLIDES-E-NOTEBOOKLM.md)

---

## 1. Por que este motor existe

O documento original (Perspectiva B) é forte em **o que** estudar e **como** explicar. Ele é fraco em **fazer a pessoa sentar e estudar todo dia**. Este motor cobre esse buraco. Sem ele, as lentes produzem material excelente que ninguém revisa.

Ele responde cinco perguntas:

1. **Por onde eu começo hoje?** (fim da paralisia)
2. **Como eu avanço sem me afogar?** (3 Camadas)
3. **Como eu não esqueço sem acumular revisão?** (Active Recall Estocástico: FSRS com teto + peso do grafo)
4. **Como eu sei que sei de verdade?** (Esforço ≠ Domínio, Feynman)
5. **Como eu viro mestre, e não só um bom decorador?** (Desafios de Investigação Ativa na Camada 3)

---

## 2. Base científica (resumo do que sustenta cada decisão)

| Achado | Fonte | Decisão no motor |
| :--- | :--- | :--- |
| Recompensa distante e incerta é rejeitada pelo circuito dopaminérgico | Eslen Delanogare | Horizonte curto: vitória do dia e da semana, nunca "faltam 340 dias". |
| Plasticidade exige atrito (~85% de acerto mantém o alerta ótimo) | Huberman | Extração ativa obrigatória; dificuldade calibrada, não conforto. |
| Consolidação acontece no sono da primeira noite | Huberman | Check-in de consolidação na manhã seguinte (5 min). |
| Rolar redes no intervalo não é descanso | Eslen · Huberman | Intervalo Limpo. |
| Repetição não salva codificação ruim (PERIO) | Justin Sung | Mapa antes do estudo, Estacionamento de detalhes, volume só depois. |
| Geração, elaboração e prática intercalada | *Make It Stick* | Tentar antes de ver; questões intercaladas entre tópicos. |
| Modo focado vs. difuso; chunking | Barbara Oakley | Pausas reais; empacotar procedimentos em blocos. |
| Menor esforço para começar; não falhar duas vezes | James Clear · BJ Fogg | "Iniciar Sessão de Hoje"; Modo Dia Ruim. |
| Sistema 1 cai em atalhos sob pressão | Kahneman | Treino de pegadinhas; calibração de confiança. |
| FSRS reduz 20–30% da carga para a mesma retenção | Benchmark Anki/FSRS | FSRS como base temporal da revisão. |
| Fila previsível vira decoreba da ordem dos cards | `novos-motores` §2 | Sorteio ponderado (estocástico) sobre os itens elegíveis. |
| Falseabilidade como teste de conhecimento | Popper (via `novos-motores` §1.2) | Desafio de Refutação Teórica na Camada 3. |
| Ciclo contínuo não quebra com imprevisto | Estudei / Aprovado | Ciclo de estudos em vez de cronograma por dia da semana. |

---

## 3. Mecanismo 1 — Separar Esforço (Input) de Domínio (Output)

O motor mede duas coisas diferentes e **nunca soma uma na outra**.

| Métrica | O que mede | Exemplos | Para que serve |
| :--- | :--- | :--- | :--- |
| **Esforço / Constância (Input)** | Se a pessoa apareceu | Minutos estudados, Sessões concluídas, sequência de dias, páginas lidas | Motivação e hábito. Aparece na Interface Geral. |
| **Domínio (Output)** | Se a pessoa sabe | Acerto em extração, Feynman aprovado, retenção prevista pelo FSRS, autonomia (acerto sem dica) | Decidir o que revisar e o que avançar. Aparece no Bloco e no grafo. |

Ler 3 horas de PDF conta como **esforço alto e domínio zero** até haver extração. Isso combate diretamente a ilusão de competência.

O Índice de Domínio Real da Seção 14 do original (acerto ponderado por latência e autonomia de consulta) é a forma refinada do Output. Detalhe em [16 — Telemetria](16-DIAGNOSTICO-DE-INTERACAO-E-TELEMETRIA-PEDAGOGICA.md).

---

## 4. Mecanismo 2 — Estudo em 3 Camadas + Active Recall Estocástico

### 4.1. As 3 Camadas (passes)
Cada tópico é estudado em passes sucessivos, não esgotado no primeiro contato.

| Camada | Objetivo | O que entra | O que fica de fora |
| :--- | :--- | :--- | :--- |
| **1 — Tronco (80/20)** | Entender o esqueleto e destravar o avanço | Conceitos centrais, intuição, visual, o que mais cai | Exceções, minúcias, correntes divergentes |
| **2 — Firmeza (Pegadinhas)** | Segurar sob pressão | Exceções, pegadinhas de banca, contrastes entre institutos parecidos | Lapidação fina |
| **3 — Lapidação / Mestria** | Domínio de especialista | Correntes divergentes, conexões transdisciplinares, *overlearning*, **Desafios de Investigação Ativa** (§8) | — |

**Conciliação com o Conflito 4:** os Resumos Camaleônicos da Seção 9 e a densidade máxima das lentes são **destravados por camada**. A Camada 1 recebe saída enxuta; a densidade total chega nas Camadas 2 e 3. A lente nunca perde profundidade, ela só a entrega na hora certa.

**Relação com PERIO:** Camada 1 = *Priming + Encoding*; detalhes vão para o *Reference* (Estacionamento); Camadas 2 e 3 = *Retrieval + Interleaving*; volume de questões = *Overlearning*, só depois.

### 4.2. Nota de Consulta (Estacionamento) ≠ Card de Revisão
| | Nota de Consulta | Card de Revisão |
| :--- | :--- | :--- |
| **Para quê** | Guardar detalhe que se consulta, não se decora | Algo que precisa estar na memória |
| **Entra no FSRS?** | Não | Sim |
| **Exemplo** | Tabela de alíquotas, lista completa de prazos | "Qual o prazo do recurso X?" (se cai em prova) |

Regra: **na dúvida, vai para o Estacionamento.** Um card só nasce quando há motivo para memorizar. Isso evita o baralho de 3.000 cards desconexos.

### 4.3. Active Recall Estocástico (FSRS com teto + peso do grafo)

A fila de revisão não é uma lista fixa de cards por data. É um **sorteio ponderado** sobre os itens elegíveis do dia, onde o peso de cada item combina três sinais (ADR-05):

| Peso | Sinal | Sobe quando |
| :--- | :--- | :--- |
| **(a) Erro e hesitação** | Calibração de confiança, uso de dica, tag de erro, telemetria | Erro recente, acerto só com dica, **erro com `Certeza`**, latência alta |
| **(b) Curva de esquecimento** | Estabilidade e intervalo do FSRS | O item está perto ou além do ponto ótimo de revisão |
| **(c) Centralidade no grafo** | Quantos nós dependem deste como pré-requisito | O nó é alicerce de muitos outros (ex.: Proporção para Química inteira) |

```mermaid
flowchart LR
    E["Itens elegíveis hoje"] --> P["peso = f(erro/hesitação, FSRS, centralidade)"]
    P --> S["Sorteio ponderado<br/>(interleaving)"]
    S --> T{"Teto diário<br/>atingido?"}
    T -- "não" --> Q["Entra na sessão"]
    T -- "sim" --> A["Amortecedor: fica para os próximos dias"]
```

- **Por que sortear:** com fila 100% previsível, o estudante decora a ordem dos cards em vez do conteúdo. O sorteio força recuperação flexível (*interleaving*).
- **Por que pesar a centralidade:** sem ela, conceitos-alicerce caem no esquecimento silenciosamente e derrubam os tópicos avançados que dependem deles.
- **Teto diário:** o usuário define quantas revisões aceita por dia (ex.: 60). O motor nunca passa disso.
- **Amortecedor de atraso:** quando a pessoa some 3 dias e voltam 400 revisões, o motor **não** despeja tudo. Os itens de maior peso entram; o resto se espalha nos dias seguintes. Sem efeito bola de neve.
- **Ajuste por telemetria:** dúvidas frequentes e latência alta aumentam o peso (a) mesmo sem erro explícito (Seção 14 do original; detalhe em [16](16-DIAGNOSTICO-DE-INTERACAO-E-TELEMETRIA-PEDAGOGICA.md)).

### 4.4. Contrato JSON portável

Toda sessão de Active Recall segue um schema JSON fixo, o mesmo na interface, no `.vorticy/` e na exportação para Obsidian e baralhos compartilháveis. O exemplo completo está em `docs/novos-motores-e-diretrizes-gdocs.md` §2.2. Os campos que este motor exige:

| Nível | Campo | Para quê |
| :--- | :--- | :--- |
| Sessão | `session_id`, `block_id`, `topic_id`, `discipline` | Identificar sessão, Bloco e tópico |
| Sessão | `lente_ativa`, `camada_atual` | Saber o Modo do Bloco e em qual camada o tópico está |
| Item | `question_id`, `type`, `prompt` | A pergunta e seu tipo (ex.: `conceptual_recall`) |
| Item | `hint_trigger` | Conteúdo do botão de Gatilho/Dica (§5.2) |
| Item | `expected_key_points` | Pontos que a resposta precisa cobrir, **incluindo a pegadinha/limite** |
| Item | `graph_centrality_weight`, `stochastic_weight`, `fsrs_stability_days` | Os três pesos do sorteio |

**Retroalimentação:** quando o mesmo `expected_key_point` falha várias vezes, o motor marca aquele subconceito para reforço ou para nova curadoria de fontes Tier 1–2.

> O schema final (tipos, campos obrigatórios, versão) é desenhado na Fase 2.1, junto com as tabelas do `.vorticy/`.

---

## 5. Mecanismo 3 — Psicologia do Erro e da Resposta

### 5.1. Calibração de Confiança (antes de responder)
Antes de ver a resposta, o estudante marca: **`Chutei` · `Na dúvida` · `Certeza`**.

| Confiança | Acertou | Errou |
| :--- | :--- | :--- |
| **Certeza** | Domínio real | **Alerta máximo:** conceito errado consolidado. Revisão prioritária. |
| **Na dúvida** | Domínio frágil | Lacuna conhecida |
| **Chutei** | Sorte, não conta como domínio | Lacuna conhecida |

"Errei com certeza" é o dado mais valioso do sistema: é onde a pegadinha da banca vai pegar.

### 5.2. Botão de Gatilho / Dica
- Antes de desistir, o estudante pede uma **dica parcial** (primeira palavra, contexto, analogia).
- Acerto com dica conta como **meio-acerto**: entra no FSRS com peso menor e intervalo mais curto.
- É memória assistida: melhor que ver a resposta inteira, pior que lembrar sozinho.

### 5.3. Diagnóstico do Erro em 1 clique
Depois de errar, um clique classifica a causa:

| Tag | Significa | O que o motor faz |
| :--- | :--- | :--- |
| `[Falta de Base]` | Não sabia o conceito | Rastreia pré-requisitos no grafo; sugere revisão de 5 min. |
| `[Pegadinha]` | Sabia, mas caiu na armadilha | Gera card de contraste; registra o padrão da banca. |
| `[Conta / Interpretação]` | Sabia, errou na execução | Questão de treino do mesmo tipo; não mexe no conceito. |
| `[Cansaço]` | Errou por estado físico | Não penaliza o domínio; reduz carga nova da sessão. |

O `[Cansaço]` é o que impede o sistema de rebaixar um conhecimento que a pessoa tem só porque ela estava exausta.

---

## 6. Mecanismo 4 — Fim da Paralisia (Planejador vs. Executor)

O planejador é quem monta a grade com calma. O executor é quem está cansado às 21h. O motor tira do executor toda decisão que puder.

### 6.1. Ciclo de Estudos Contínuo
- Fila circular de matérias/tópicos, ponderada por **peso** (incidência, prioridade) e **dificuldade**.
- Não é cronograma por dia da semana. Se terça foi perdida, o ciclo continua de onde parou; nada "atrasa".

### 6.2. Botão "Iniciar Sessão de Hoje"
Um clique monta a sessão, nesta ordem:
1. **Check-in de consolidação** (5 min) do que foi estudado ontem.
2. **Active Recall do dia** (sorteio ponderado, respeitando o teto).
3. **Próximo item do ciclo** na camada certa.
4. **Extração** sobre o que acabou de ser estudado.

O executor só aperta o botão e segue.

### 6.3. Modo Dia Ruim / Energia Baixa (15 min)
- Para quando a pessoa está cansada, doente ou sem tempo.
- Sessão mínima: só as revisões mais urgentes ou uma extração curta.
- **Conta como dia cumprido na sequência.** O objetivo é "não falhar duas vezes", não render.
- Pode ser ativado manualmente ou sugerido quando há sono ruim declarado ou muitas tags `[Cansaço]`.

### 6.4. Intervalo Limpo
- Entre blocos da sessão, o motor sugere pausa real: água, caminhar, olhar longe, NSDR.
- Avisa (sem bloquear) contra redes sociais no intervalo.

### 6.5. Conselho de Classe Semanal
- Uma vez por semana, na Interface Geral: o que avançou, o que travou, erros que se repetem, quanto de esforço virou domínio.
- Termina com **um ajuste** concreto para a semana seguinte (peso de uma matéria, teto de revisão, horário).

---

## 7. Mecanismo 5 — Validação de Domínio Profundo (Feynman)

- **Desafio Feynman:** o estudante explica o conceito com as próprias palavras, em **texto ou voz** (voz transcrita por `Whisper`, local ou Groq gratuito; ADR-06).
- Uma IA gratuita avalia a explicação contra as fontes do Bloco: lacunas, termos usados sem entender, analogias erradas.
- Aprovação no Feynman é o que move um nó do grafo para **`Dominado`** (junto com a retenção do FSRS).
- Para Blocos do tipo *Dominar um Livro*, o Feynman se combina com o método Adler (Raio-X da tese, dicionário do autor, argumentos, crítica, debate socrático). Detalhe em [14](14-LEITURA-DENSA-FONTES-PRIMARIAS-E-DOMINIO-DE-LIVROS.md).

---

## 8. Desafios de Investigação Ativa (Camada 3) com Trava de Maturidade

Flashcards e Feynman provam que a pessoa **lembra e entende**. Não provam que ela **pensa com** o conceito. Para isso existem os Desafios de Investigação Ativa (`novos-motores` §1, ADR-05).

### 8.1. Mecânica: síntese humana manual + Motor Auditor
1. O motor propõe o desafio.
2. O estudante investiga (pode usar busca) e **escreve a síntese à mão**. A IA não redige a tese.
3. O **Motor Auditor** lê o texto, cruza com o grafo e com fontes Tier 1–2 e devolve: consistência lógica, pontos cegos, falta de base teórica e fontes complementares.
4. A síntese vira **nota autoral** na vitrine Obsidian do Bloco.

### 8.2. As 3 modalidades
| Modalidade | O que pede | Exemplo |
| :--- | :--- | :--- |
| **Pesquisa (Investigação Cruzada)** | Analisar um fenômeno pela lente estrutural de outra disciplina | Dinâmica urbana vista por termodinâmica ou teoria de redes |
| **Refutação Teórica (Falseabilidade)** | Achar limites de validade, exceções, contraexemplos ou falhas lógicas de uma tese já consolidada no grafo | Onde o canal cambial dos juros deixa de funcionar (dominância fiscal) |
| **Tradução Conceitual** | Explicar um conceito denso com a estrutura lógica de outro domínio, sem perder rigor | Seleção natural explicada como algoritmo de otimização |

### 8.3. Trava de Maturidade
- Os desafios **nunca aparecem no começo de um tópico**. Fazer isso geraria frustração e paralisia (o oposto do Mecanismo 4).
- Só destravam quando o nó está na **Camada 3** e já tem densidade e pré-requisitos consolidados no grafo.
- Mesmo destravados, seguem a regra da §9: são **oferecidos**, nunca obrigatórios para avançar.

---

## 9. Regra de convivência: recomendação, nunca cadeado (Conflito 1)

A Seção 14 do original fala em desacelerar a liberação de módulos e inserir nivelamento quando há lacunas. Pela ADR-04, **isso vira recomendação de 1 clique**:

> *"Detectamos lacuna em Proporção (pré-requisito de Estequiometria). Quer revisar em 5 min?"* **[Revisar agora]** · **[Seguir mesmo assim]**

O estudante sempre pode seguir. O motor registra a escolha e, se a lacuna continuar gerando erro, volta a sugerir mais tarde. O rigor fica no motor; a liberdade fica com o humano.

---

## 10. O que este motor registra (visão conceitual)

Sem esquema de banco ainda (isso é Fase 2). Apenas **quais** dados precisam existir, todos no subterrâneo `.vorticy/rotina_fsrs.sqlite`:

- Sessões (início, fim, modo normal ou 15 min, itens feitos).
- Ciclo de estudos (fila, posição atual, pesos).
- Cards e estado FSRS; notas de consulta ficam fora do FSRS.
- Respostas (confiança, uso de dica, acerto, tempo, tag de erro).
- Desafios Feynman (texto ou transcrição, avaliação, lacunas apontadas).
- Sessões e itens de Active Recall no contrato JSON (§4.4), com os três pesos.
- Desafios de Investigação Ativa (modalidade, texto do estudante, parecer do Motor Auditor, nota gerada).
- Conselhos de Classe (resumo e ajuste decidido).

Detalhe de armazenamento em [04 — Cérebro Portátil](04-CEREBRO-OBSIDIAN-CAPTURA-SLIDES-E-NOTEBOOKLM.md).

---

## 11. Pontos em aberto (decisão do Lucas)

| # | Ponto | Proposta provisória |
| :--- | :--- | :--- |
| 1 | Teto diário padrão de revisões | Começar em 60 e ajustar no Conselho de Classe. |
| 2 | Duração de bloco de foco e intervalo | Não fixar método (agnóstico). Padrão sugerido 25–50 min de foco com intervalo limpo, editável. |
| 3 | Modo 15 min conta na sequência? | Sim, sempre. |
| 4 | Quem avalia o Feynman no Degrau 1 | IA gratuita via API, alimentada só pelas fontes do Bloco (ADR-02). |
| 5 | Implementação do FSRS | Usar uma biblioteca FSRS aberta existente em vez de reescrever. Escolha fica para a Fase 2. |
| 6 | Como combinar os 3 pesos do sorteio | Começar com média ponderada simples e pesos editáveis (ex.: erro 0,4 · FSRS 0,4 · centralidade 0,2), calibrar no uso real. |
| 7 | Critério objetivo da Trava de Maturidade | Nó na Camada 3 **e** Feynman aprovado **e** todos os pré-requisitos diretos fora de `A Explorar`. |
| 8 | Frequência dos Desafios de Camada 3 | No máximo 1 por semana por Bloco, oferecido no Conselho de Classe. |

---

## 12. Rastreabilidade

| Trecho | Fonte |
| :--- | :--- |
| §2 | `mineracao` §1, §2 e §3 |
| §3 | `00-MAPA` §1 Mecanismo 1 · Original §14.2 (Índice de Domínio Real) |
| §4.1–4.2 | `00-MAPA` §1 Mecanismo 2 e Conflito 4 · `mineracao` §1.3 (PERIO) |
| §4.3–4.4 | `novos-motores` §2 · ADR-05 · `mineracao` §3 (FSRS) |
| §5 | `00-MAPA` §1 Mecanismo 3 · `mineracao` §2 (Kahneman) |
| §6 | `00-MAPA` §1 Mecanismo 4 · `mineracao` §1.1, §2 (Clear/Fogg), §3 (Estudei/Aprovado) |
| §7 | `00-MAPA` §1 Mecanismo 5 e §2 (Estudo Ativo) · Original §10 (Estados de Domínio) |
| §8 | `novos-motores` §1 · ADR-05 · `00-MAPA` §8 |
| §9 | `00-MAPA` Conflito 1 · ADR-04 · Original §14.3 |
