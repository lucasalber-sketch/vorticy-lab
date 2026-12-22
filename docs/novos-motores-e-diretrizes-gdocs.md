# Novos Motores, Curadoria e Diretrizes Incorporadas (Triagem dos 6 Documentos)

> **Propósito:** Este documento consolida tudo o que foi extraído dos 6 registros complementares do Google Docs (Dezembro/2026), aplicando curadoria arquitetural rigorosa para trazer **apenas mudanças para melhor** — elevando a profundidade pedagógica, a retenção e o controle de engenharia sem inflar custos ou travar o hardware local (`RTX 2050 — 4 GB VRAM`).

---

## 1. Desafios de Investigação Ativa & Trava de Maturidade (A "Camada 3" Definitiva)

Além dos flashcards e da explicação rápida Feynman, o sistema passa a contar com **Desafios de Alta Ordem** que exigem **esforço manual real de pesquisa, raciocínio e síntese escrita pelo estudante**, evitando que a IA pense no lugar do humano.

### 1.1. Mecânica Híbrida: Síntese Humana Manual + Motor Auditor
- O estudante pode usar ferramentas de busca para investigar, mas **a redação da tese, o cruzamento e o registro da nota são feitos manualmente**.
- O motor entra depois como **Auditor Crítico e Curador**: cruza o texto do estudante com o Grafo Vivo e com a literatura de Tier 1/2, avalia a consistência lógica, aponta pontos cegos ou falta de base teórica e sugere fontes complementares — alimentando o cérebro no Obsidian com notas autorais reais.

### 1.2. As 3 Modalidades de Desafio
1. **Desafio de Pesquisa (Investigação Cruzada):** Investigar um fenômeno sob a lente estrutural de outra disciplina (ex.: *analisar dinâmica urbana sob princípios de termodinâmica ou teoria de redes*).
2. **Desafio de Refutação Teórica (Falseabilidade / Popper):** O sistema seleciona uma tese já consolidada no grafo do usuário e o desafia a encontrar seus **limites de validade, exceções empíricas, contraexemplos ou falhas lógicas**, treinando pensamento crítico real (vital em Humanas, Economia, Direito e Ciências).
3. **Desafio de Tradução Conceitual (Plasticidade Cognitiva):** Sortear um conceito denso já estudado e exigir que o estudante o explique usando a estrutura lógica de um domínio completamente diferente, sem perder rigor técnico nem cair em simplismo.

### 1.3. Trava de Maturidade (Encaixe nas 3 Camadas do Vorticy)
- Esses desafios **nunca aparecem no início de um tópico** (o que geraria frustração e paralisia).
- O motor aplica uma **Trava de Maturidade**: eles só são desbloqueados na **Camada 3 (Lapidação / Mestria)**, quando o nó correspondente já atingiu densidade suficiente e conexões pré-requisito consolidadas no grafo.

---

## 2. Active Recall Estocástico Ponderado pelo Grafo + Contrato JSON

Evolui a nossa fila de revisão espaçada (**FSRS com Teto Diário**) para superar dois defeitos clássicos de flashcards tradicionais (decorar a ordem mecânica dos cards e deixar conceitos-alicerce esquecidos):

### 2.1. Amostragem Estocástica por 3 Pesos Combinados
A probabilidade de um item entrar na sessão diária combina:
1. **Histórico de Erro, Hesitação e Calibração de Confiança (`Chutei / Dúvida / Certeza` + Telemetria):** Tópicos com erro recente, uso de dica/gatilho ou erro com falsa certeza ganham peso alto.
2. **Curva Temporal de Esquecimento (FSRS com Amortecedor de Atraso):** Intervalo ótimo de memória de longo prazo respeitando o teto diário anti-bola de neve.
3. **Centralidade Estrutural no Grafo Vivo (Novo!):** Nós que funcionam como **pré-requisito para múltiplos outros nós** recebem peso estrutural extra — protegendo as fundações do conhecimento antes que o esquecimento derrube tópicos avançados.
- *Componente Estocástico:* Em vez de uma fila 100% previsível, aplica sorteio ponderado sobre os itens elegíveis, forçando recuperação flexível (*Interleaving*).

### 2.2. Contrato JSON Estrito e Portável (UI ↔ Obsidian ↔ Comunidade)
Toda sessão e item de revisão ativa segue um schema JSON padronizado (embutível em blocos de código/metadados no `.vorticy/` ou exportável para Markdown/Obsidian e baralhos compartilháveis):

```json
{
  "active_recall_session": {
    "session_id": "ar-2026-12-22-001",
    "block_id": "bloco-economia-macro",
    "topic_id": "politica-monetaria-juros",
    "discipline": "Economia",
    "lente_ativa": "Imersão / Repertório",
    "camada_atual": 2,
    "items": [
      {
        "question_id": "q-01",
        "type": "conceptual_recall",
        "prompt": "Por que um aumento na taxa básica de juros afeta o câmbio e a inflação por canais distintos, e qual é o atraso típico (lag) de cada canal?",
        "hint_trigger": "Compare o fluxo imediato de capitais financeiros com o custo de crédito na economia real.",
        "expected_key_points": [
          "Canal cambial (diferencial de juros e entrada de capital — efeito mais rápido)",
          "Canal de crédito e demanda agregada (desaceleração do consumo/investimento — efeito defasado)",
          "Canal de expectativas de inflação",
          "Pegadinha/Limite: risco fiscal elevado pode inverter o canal cambial (dominância fiscal)"
        ],
        "graph_centrality_weight": 0.90,
        "stochastic_weight": 0.85,
        "fsrs_stability_days": 4.5
      }
    ]
  }
}
```

- **Retroalimentação Direta:** Falhas recorrentes em `expected_key_points` sinalizam automaticamente ao motor quais subconceitos precisam de reforço ou nova curadoria de fontes Tier 1/2.

---

## 3. Curadoria Unificada: "Vault-First", Triangulação com Livros-Base e Travas de Admissão

Aperfeiçoa o **Protocolo Científico de Busca** com 3 regras operacionais que reduzem ruído, custo e retrabalho:

1. **Memória Consolidada Primeiro (*Vault-First*):** Antes de disparar novas buscas externas na web, o motor consulta primeiro o que já foi validado e consolidado no **Cérebro Local (Obsidian + `.vorticy/`)**. Além de estudar, esse acervo funciona como **memória intelectual permanente** para resolver problemas novos e produzir materiais autorais (artigos, aulas, roteiros, projetos) sem começar do zero.
2. **Triangulação Centrada em Livros e Obras Canônicas:** Em vez de depender só de páginas soltas da web, o sistema trata **livros de referência, manuais canônicos e legislação/fontes primárias** como eixo estrutural principal, cruzando-os com artigos científicos revisados por pares para reduzir vieses.
3. **Travas Automáticas de Admissão (Gatekeeper da Vitrine):** Nenhuma fonte ou síntese entra na base consolidada (Vitrine do Obsidian) sem cumprir os critérios mínimos de autoridade (STS Tier 1–2, ou Tier 3 triangulado), ancoragem de citação e utilidade pedagógica — mantendo o cérebro enxuto e de alta confiança.

---

## 4. Saídas de Alta Retenção & Pontes Produtivas: Modo Slides + Pacote NotebookLM

Duas novas formas de **Visualização e Interoperabilidade** leves e de altíssimo valor prático:

1. **Geração Automática de Slides de Estudo Escaneáveis:**
   - Qualquer módulo já curado e validado pode ser renderizado/exportado como **Slides Visuais de Estudo** (compatíveis com Markdown Slides / Marp / Obsidian Slides e visualizador interno da UI).
   - **Regra cognitiva:** Proibido jogar paredes de texto em slides — cada slide apresenta hierarquia visual limpa, 1 ideia central, analogia/contraste prático e gatilho de revisão rápida.
2. **Exportador 1-Clique de Pacotes Otimizados para o Google NotebookLM:**
   - Embora o Vorticy possua seu próprio pipeline interno de fontes ancoradas, o estudante pode querer usar recursos gratuitos específicos do Google NotebookLM (como *Audio Overviews* / podcasts de discussão em áudio).
   - O Vorticy inclui um botão **"Empacotar Bloco para NotebookLM"**, que compila as notas limpas, citações e resumos estruturados do Bloco em um documento único otimizado para upload imediato como fonte no NotebookLM.

---

## 5. Estratégia de Voz Filtrada para a Nossa Realidade (O que Entra Agora vs. Pós-MVP)

> **Filtro Arquitetural Aplicado ("Mudança para Melhor, Não Problema Novo"):**
> O registro bruto de voz sugeria *gerar datasets sintéticos na ElevenLabs para fazer fine-tuning de modelos XTTS v2*. Avaliado contra nossas restrições reais:
> 1. Usar saída da ElevenLabs para treinar modelos terceiros viola os Termos de Uso da plataforma e gera custo financeiro;
> 2. Treinar/fine-tunar `XTTS v2` localmente exige VRAM alta (8–16+ GB) e semanas de engenharia de áudio, o que desviaria o foco do motor de estudos e travaria a nossa **RTX 2050 (4 GB VRAM)**.

**Como incorporamos a mudança PARA MELHOR (Custo R$ 0 e Leveza Total):**
- **No Núcleo Local (Fase 3 — Imediato e Gratuito):**
  - **Entrada (STT):** `Whisper` (local já disponível no ecossistema ou via Groq Whisper gratuito) para captura rápida por voz e *Desafio Feynman falado*.
  - **Saída (TTS Local Ultraleve):** **`Kokoro TTS` (open-source, ~82M parâmetros)** + fallback nativo neural do navegador/Windows (`pt-BR`). O **Kokoro** entrega síntese de voz natural, rápida e limpa rodando com folga nos **4 GB de VRAM** (ou mesmo em CPU), a custo R$ 0 e sem precisar treinar nada!
- **No Horizonte Experimental (Fase 4+ / Opcional):**
  - Inferência zero-shot com `XTTS v2` (apenas usando amostra de voz própria/autorizada, sem treino em cima de APIs proprietárias) fica registrada como experimento futuro opcional, nunca como pré-requisito do sistema de estudos.
