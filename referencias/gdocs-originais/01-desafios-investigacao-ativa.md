> **Fonte Bruta Original (Google Docs):** https://docs.google.com/document/d/10pvG-p7nXuein0ES-fMF3Zf6WQaQvQtXDC_euPQ4QAI/edit
> **Nota:** Para a versão filtrada e aprovada na arquitetura (especialmente o filtro da ADR-06 sobre voz local Kokoro TTS), consulte docs/novos-motores-e-diretrizes-gdocs.md.

# Votsy — Desafios de Investigação Ativa

Data de registro: 20 de dezembro de 2026

## 1. Visão Geral e Princípio Pedagógico

- **Foco em Desafios (não quizzes/exercícios):** A proposta central é manter o usuário engajado nos estudos por meio de desafios profundos que exigem esforço manual e tradicional de pesquisa e anotação.
- **Abordagem Híbrida (Trabalho Manual + Motor Auditor):** O usuário pode utilizar ferramentas de chat para auxiliar na busca, mas a síntese, o registro e o apontamento dos resultados são feitos manualmente. Essas anotações entram no motor do Votsy para centralizar o conhecimento e alimentar o **Grafo Vivo** com notas reais.
- **Papel do Motor:** Atua como um auditor crítico e curador moderno. Ele cruza as notas registradas com o que já existe no grafo, analisa a robustez da argumentação, aponta erros na pesquisa, identifica falta de base teórica e sugere fontes ou melhorias.

---

## 2. Tipos de Desafios

### 2.1. Desafio de Pesquisa (Investigação Ativa)

- **Mecânica:** O sistema propõe a investigação de um determinado tópico — podendo misturar áreas de estudo para orientar a análise sob uma nova lente (ex.: *"Investigue a evolução urbana com os princípios da termodinâmica"*).
- **Execução Manual:** O usuário realiza a pesquisa, traz os resultados e faz suas anotações manualmente (formato tradicional), podendo seguir orientações prévias sobre como conduzir as buscas.
- **Curadoria do Motor:** O Votsy registra as anotações, valida se as informações estão corretas, aponta onde o usuário errou na pesquisa e indica o que poderia ter sido utilizado.

### 2.2. Desafio de Refutação Teórica

- **Base Conceitual:** Inspirado no princípio da **Falseabilidade**.
- **Mecânica:** O sistema seleciona uma tese já consolidada no grafo do usuário.
- **Execução Manual:** O desafio consiste em buscar evidências contrárias, limites ou falhas lógicas naquela tese e registrar o contraponto manualmente.
- **Curadoria do Motor:** O motor cruza o argumento apresentado com a literatura, valida a consistência lógica e aponta o limite de validade daquela teoria.
- **Foco:** Pensamento crítico.

### 2.3. Desafio de Tradução Conceitual

- **Base Conceitual:** Focado em **plasticidade cognitiva**.
- **Mecânica:** O sistema sorteia um conceito denso que o usuário já domina e o desafia a explicá-lo utilizando a lógica de uma área totalmente diferente (ex.: explicar algoritmos de busca com metáforas musicais).
- **Execução Manual:** O usuário estrutura a narrativa/explicação manualmente.
- **Curadoria do Motor:** Avalia se a analogia preservou o rigor conceitual sem cair em simplismo.

---

## 3. Trava de Maturidade

- **Propósito:** Desafios com alto nível de abstração exigem um estágio avançado de estudo e funcionam como o teste definitivo de domínio.
- **Regra de Liberação:** O motor do Votsy só libera esses desafios mais complexos quando o nó correspondente no grafo já possui **densidade suficiente** ou **conexões interdisciplinares consolidadas**.
- **Efeito no Ecossistema:** Transforma o desafio não apenas em uma avaliação, mas em um **termômetro de maturidade** do conhecimento do usuário.

