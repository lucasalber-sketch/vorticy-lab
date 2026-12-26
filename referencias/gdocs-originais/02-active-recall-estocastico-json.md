> **Fonte Bruta Original (Google Docs):** https://docs.google.com/document/d/1KZ481-SShv1LFhFAIEjKGetugwiPRYw2NFr4yZbnecc/edit
> **Nota:** Para a versão filtrada e aprovada na arquitetura (especialmente o filtro da ADR-06 sobre voz local Kokoro TTS), consulte docs/novos-motores-e-diretrizes-gdocs.md.

# Ideias e Ferramentas - Votsy


### Estratégias e Metadados


    - **Clonagem de Voz (ElevenLabs / Dataset Sintético)**
    - **Active Recall Estocástico**


---


### Detalhamento Consolidado: Active Recall Estocástico


## Votsy — Motor de Active Recall Estocástico e Perguntas Estruturadas em JSON


### 1\. Propósito Arquitetural


    - Formalizar o subsistema de revisão ativa e retenção de longo prazo baseado em **Active Recall Estocástico** combinado com **Perguntas e Respostas Estruturadas em JSON**, alimentando o **Módulo de Estudo Ativo** e conectando-se diretamente ao **Motor de Autoquestionamento** e ao **Grafo Vivo de Conhecimento**.
    - Superar a ineficiência de flashcards lineares ou puramente textuais por meio da geração algorítmica de perguntas direcionadas a pontos de alta densidade cognitiva, lacunas identificadas e conceitos-chave do grafo.




-----


### 2\. Arquitetura de Seleção Estocástica e Recorrência Inteligente


    - **Seleção Ponderada por Fatores (Stochastic Sampling):**


        1. **Taxa de Erro Histórica / Dificuldade Percebida:** Conceitos com histórico de falhas ou baixa retenção recebem maior peso de amostragem.
        1. **Espaçamento Temporal (Spaced Repetition / Leitner-SM2 Adapted):** Intervalos dinâmicos baseados no desempenho anterior do usuário no Votsy.
        1. **Densidade de Conexões no Grafo Vivo:** Conceitos centrais que servem de pré-requisito para múltiplos nós do grafo são priorizados para evitar fragilidades estruturais na retenção.




-----


### 3\. Estrutura de Dados e Contrato em JSON


    - **Padronização e Interoperabilidade:**


<!-- end list -->


    - Todas as sessões de Active Recall geradas pelo motor são estruturadas em um esquema JSON estrito para garantir renderização fluida no front-end (Vite/Next.js), exportação para Obsidian e reuso em baralhos comunitários.
    - **Exemplo de Esquema JSON Estruturado:**




{


  "active\\_recall\\_session": {


    "session\\_id": "ar-2026-12-21-001",


    "topic\\_id": "votsy-core-architecture",


    "discipline": "Ciências da Computação",


    "lente\\_ativa": "Acadêmico/Exploratório",


    "items": \\[


      {


        "question\\_id": "q-01",


        "type": "conceptual\\_recall",


        "prompt": "Explique o propósito arquitetural do Ciclo de Autoquestionamento (Self-Questioning Loop) e como ele interage com o Gate de Qualidade Pré-Entrega.",


        "expected\\_key\\_points": \\[


          "Execução obrigatória antes da síntese",


          "Calibração por disciplina e lente ativa",


          "Verificação de contexto, formalismo e multimodalidade",


          "Bloqueio de saídas genéricas ou rasas"


        \\],


        "stochastic\\_weight": 0.85,


        "spaced\\_interval\\_days": 3


      }


    \\]


  }


}




-----


### 4\. Integração com el Ecossistema Votsy


    - **Sincronização com o Obsidian e Notas de Estudo:**


            - Os baralhos gerados podem ser exportados como blocos JSON embutidos em arquivos Markdown no Obsidian, permitindo revisão interativa local ou na interface web do Votsy.
    - **Feedback Loop com o Motor de Mineração e Síntese:** O desempenho do usuário nas questões de Active Recall retroalimenta diretamente os pesos do grafo, sinalizando ao motor quais tópicos exigem aprofundamento ou nova mineração de fontes Tier 1/Tier 2.


