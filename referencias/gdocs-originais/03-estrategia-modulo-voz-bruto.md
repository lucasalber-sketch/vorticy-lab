> **Fonte Bruta Original (Google Docs):** https://docs.google.com/document/d/1olYqJOUeWZx4JyHKrK3Uq_rjFDbVpGmJHq4ep_reJIo/edit
> **Nota:** Para a versão filtrada e aprovada na arquitetura (especialmente o filtro da ADR-06 sobre voz local Kokoro TTS), consulte docs/novos-motores-e-diretrizes-gdocs.md.

# Estratégia do Módulo de Voz - Votsy

## 1. Visão Geral

Este documento registra a estratégia do módulo de voz para o sistema Votsy, focando na integração de pré-treinamento com a ElevenLabs para geração de dataset sintético e na utilização de modelos open-source eficientes (Kokoro e XTTS v2).

## 2. Geração de Dataset Sintético com ElevenLabs

- **Objetivo:** Produzir áudios de alta fidelidade e expressividade para servir como base de treinamento e fine-tuning.
- **Abordagem:** Utilizar as vozes e capacidades da ElevenLabs para sintetizar conjuntos de dados diversificados (diferentes tons, emoções e durações) alinhados aos casos de uso da Votsy.
- **Armazenamento e Organização:** Os arquivos gerados devem ser estruturados e catalogados com metadados detalhados (texto transcrito, parâmetros de síntese, falante).

## 3. Modelos Open-Source (Kokoro e XTTS v2)

- **Kokoro:**
    - **Uso:** Síntese de voz rápida, leve e de alta qualidade para inferência em tempo real ou baixa latência.
    - **Vantagens:** Eficiência computacional e excelente clareza fonética.
- **XTTS v2:**
    - **Uso:** Clonagem de voz zero-shot, expressividade multilíngue avançada e adaptação fina (fine-tuning) baseada no dataset sintético gerado via ElevenLabs.
    - **Vantagens:** Suporte a múltiplos idiomas e robustez na manutenção da identidade vocal com poucos segundos de áudio de referência.

## 4. Próximos Passos

1. Definir o pipeline automatizado de geração de áudios sintéticos via API da ElevenLabs.
1. Configurar o ambiente de treinamento e avaliação para os modelos Kokoro e XTTS v2.
1. Estabelecer métricas de qualidade (MOS, WER e similaridade de voz).

