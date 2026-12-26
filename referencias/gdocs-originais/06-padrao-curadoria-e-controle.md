> **Fonte Bruta Original (Google Docs):** https://docs.google.com/document/d/1kTR4bWZ-JHez3zlBns4sel0t5UjqYpk94hqruPteaFE/edit
> **Nota:** Para a versão filtrada e aprovada na arquitetura (especialmente o filtro da ADR-06 sobre voz local Kokoro TTS), consulte docs/novos-motores-e-diretrizes-gdocs.md.

# Padrão de Curadoria e Controle — Votsy

*(Versão de Alinhamento e Execução — Dezembro de 2026)*

---

## 1. Estado Atual e Contexto do Projeto

- **Projeto: Votsy** (Aplicativo de estudos voltado à organização, retenção e aprofundamento ativo de conhecimento).
- **Autoria:** Desenvolvido exclusivamente por **Vinicius Losi** e **Lucas**.
- **Base Documental de Referência:** Documento oficial `votsy-planejamento.md` (Google Docs ID: `1jWFqYqGH4rsuEeyXvuSS46gQNqOR0-7Y9SXIrnyE8GE`), cobrindo os pilares de produto, stack técnica (Vite, Next.js, OpenAPI, Playwright, Penpot, React Flow, Mermaid), motores analíticos e de síntese (Humanas, Exatas, Biologia, Geografia, Concursos Públicos, Computação, Leitura Densa), Módulo de Diagnóstico, Arquitetura de Persistência (PostgreSQL + pgvector), Motor de Autoquestionamento Pré-Síntese e Motor de Mineração de Conteúdo.

---

## 2. Escopo Estrito de Atuação e Diretrizes

1. **Foco Absoluto em Arquitetura e Engenharia de Produto:**
    - Atuar como padrão de curadoria e controle para estruturação, refinamento e expansão técnica do Votsy.
    - Manter rigor conceitual, integridade interdisciplinar (Grafo Vivo) e aderência rigorosa aos protocolos definidos no documento mestre.
1. **Respeito à Autoria e Concepção Original:**
    - Preservar integralmente as premissas de design, os fluxos de estudo ativo, as lentes analíticas e os protocolos de integração definidos por Vinicius e Lucas.
1. **Restrições de Contexto Sensível e Privacidade:**
    - Aplicar estritamente as regras de proteção de dados sensíveis e privacidade, mantendo dados pessoais e identidades fora do escopo operacional.

---

## 3. Travas de Execução e Regras de Validação Antes de Interagir com o Claude

Antes de qualquer envio, recomendação ou geração de código/conteúdo para o Claude (ou execução de novas etapas de engenharia), as seguintes travas devem ser checadas:

- **Trava 1 — Validação no Documento Mestre:** Nenhuma funcionalidade ou arquitetura nova pode ser proposta sem verificar o alinhamento com o documento mestre (`votsy-planejamento.md`).
- **Trava 2 — Autoquestionamento Pré-Síntese (Seção 16):** O motor interno deve validar contexto, formalismo e multimodalidade (motion, esquemas, mídias reais) antes da entrega.
- **Trava 3 — Whitelist de Fontes e STS (Seção 17):** Qualquer menção a fontes bibliográficas ou dados externos deve respeitar a hierarquia de tiers (Tier 1 a Tier 4), evitando ruído ou desinformação.
- **Trava 4 — Camadas Não-Destrutivas:** Preservação das pontes interdisciplinares no Grafo Vivo e separação estrita entre teoria, prática e (quando aplicável) concurso público.

---

