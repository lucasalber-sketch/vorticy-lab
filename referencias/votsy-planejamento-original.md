> **Arquivo-Fonte Extraído Integralmente de otsy-planejamento.md.docx (46 páginas)**
> Preservado sem cortes para leitura direta em Markdown pelo Claude Code. Observação: este arquivo bruto contém 4 blocos duplicados e numerações fora de ordem gerados no brainstorm original, mapeados em ESTADO.md para limpeza na versão modular.


# Votsy — Planejamento e Arquitetura de Produto

Data de retomada: 14 de dezembro de 2026
Origem do nome: Votsy (com "y" no final — associado à ideia de "ideia" / faísca de aprendizado e estruturação do conhecimento)
Status: Concepção e arquitetura inicial (sem código produzido até o momento)
---

### 1. Visão Geral e Propósito


## Nota de Autoria e Parceria: Toda a concepção, ideia de arquitetura e desenvolvimento do Votsy pertencem exclusivamente a Lucas.1. Visão Geral e Propósito

- O que é: Aplicativo de estudo voltado à organização, retenção e aprofundamento ativo de conhecimento.
- Duplo objetivo:
- Uso próprio: Resolver dores reais no fluxo pessoal de estudos (captura de ideias, síntese, revisão e prática), servindo como ferramenta diária de alta eficiência.
- Uso pela comunidade (gratuito): Disponibilizar uma versão gratuita e acessível para outras pessoas utilizarem, validando a experiência real de uso e construindo comunidade em torno do produto.
---

## 2. Pilares de Produto

- Captura e Estruturação de Ideias ("Votsy = Ideia")
- Entrada rápida de conceitos, resumos e insights de estudo (texto/voz).
- Organização clara por temas, trilhas ou conexões entre ideias.
- Estudo Ativo e Retenção
- Transformação de anotações em revisão ativa (perguntas, flashcards, explicação com próprias palavras / técnica Feynman).
- Ciclos de revisão espaçada para fixação de longo prazo.
- Experiência de Comunidade (Gratuita)
- Compartilhamento de trilhas, materiais ou baralhos/guias de estudo criados pelos usuários.
- Atrito mínimo para entrar, estudar e colaborar gratuitamente.
---

## 3. Estrutura Técnica e Arquitetura Inicial

Plataforma e Stack Técnica:
- Front-end: Vite e Next.js
- Contrato de API: OpenAPI
- Testes de Ponta a Ponta (E2E): Playwright
- Stack de UI/UX e Modelagem de Interface:
  - Design e Prototipagem: Penpot — escolhido como ferramenta principal de design de interface, criação de wireframes, protótipos de alta fidelidade e design system colaborativo.
  - Edição de Fluxos e Canvas Interativo: React Flow — biblioteca robusta e customizável para renderização de nós, mapas conceituais, fluxos de estudo e canvas interativos de estruturação de conhecimento.
  - Diagramas e Arquitetura: Mermaid — utilizado para geração dinâmica e versionável de diagramas de arquitetura, sequências, fluxogramas e grafos de conhecimento diretamente via Markdown.
  - Diretrizes de Modelagem da Interface:
    - Clareza e Minimalismo Cognitivo: Interfaces limpas com foco total na retenção de conhecimento, evitando distrações visuais e reduzindo a carga cognitiva do estudante.
    - Modularidade e Componentização: Design system consistente baseado em blocos reutilizáveis (cards, tooltips, painéis laterais deslizantes, blocos modulares de teoria e exatas).
    - Fluidez Multimodal: Transições suaves entre leitura teórica, simulações interativas (sandbox), grafos de correlação e revisão ativa (flashcards/perguntas).
    - Acessibilidade e Responsividade: Layouts adaptáveis para uso contínuo em diferentes dispositivos, garantindo legibilidade e ergonomia visual.
- Jornada Principal do Usuário: Capturar ideia → Estruturar/Estudar → Revisar → Compartilhar.
- Modelo de Dados Base:
  - Usuários: Perfis, preferências de estudo e progresso.
  - Tópicos e Ideias: Unidades de conhecimento, anotações, conexões e trilhas.
  - Sessões de Estudo: Revisões ativas, flashcards, histórico de prática e intervalos de repetição espaçada.
  - Conteúdos Públicos (Comunidade): Trilhas, guias e baralhos compartilhados.
- Infraestrutura e Custos: Arquitetura enxuta para suportar camada gratuita sustentável e baixo custo operacional de processamento/IA.
---

## 4. Roteiro de Implementação (Roadmap)

- Etapa 1 — Definição do Escopo do MVP (Uso Próprio Primeiro):
  - Definir as 2 ou 3 funcionalidades essenciais para resolver o fluxo pessoal de estudo.
  - Escolher plataforma inicial e stack técnica definitiva.
- Etapa 2 — Fluxo Principal e Arquitetura de Dados:
  - Detalhar a jornada completa (Capturar ideia → Estruturar/Estudar → Revisar → Compartilhar).
  - Estruturar esquema de banco de dados (usuários, tópicos/ideias, sessões de estudo, conteúdos públicos).
- Etapa 3 — Protótipo Funcional (Dogfooding):
  - Construir a primeira versão funcional focada no uso diário próprio.
  - Validar na prática por 1 a 2 semanas e iterar sobre a experiência.
- Etapa 4 — Abertura Gratuita para a Comunidade:
  - Implementar camada gratuita sustentável e fluxos simples de compartilhamento e feedback.
  - Disponibilizar para os primeiros usuários externos testarem e acompanharem a evolução.
---

## 5. Motor de Síntese Multimodal e Lentes Analíticas — Disciplinas Teóricas (Ciências Humanas)

- Aplicação: História, Geografia, Filosofia, Sociologia, Artes e Literatura (extensível a demais disciplinas teóricas).
- Arquitetura Base Compartilhada:
  - Blocos de Texto Estruturados: Organização modular do conteúdo sintetizado com suporte a consulta automática híbrida (tooltip rápido sobre termos pontuais + painel lateral sob demanda para aprofundamento sem quebra de fluxo).
  - Curadoria de Fontes e Automação Web: Coleta, triagem e validação automatizada de referências confiáveis para embasar cada tópico.
  - Mídias Reais Sempre Presentes na Saída: A imagem ou objeto visual/documental (retrato, mapa, obra, manuscrito, capa de livro, cena histórica) acompanha obrigatoriamente a saída, mas o texto descritivo e analítico abaixo da mídia é modulado pela lente específica da disciplina (nunca uma legenda genérica).
  - Grafo de Correlações Interdisciplinares: O motor cruza conceitos automaticamente entre matérias (ex.: ao estudar um período histórico, conecta as correntes filosóficas, obras literárias, manifestações artísticas e transformações geográficas daquela época), evitando aprendizado em silos.
- Lentes Analíticas por Disciplina (Direcionamento do Motor):
  - História: Contextualização temporal, relações de causa e consequência, rupturas/continuidades e conexões culturais e políticas da época.
  - Geografia: Espacialidade e leitura territorial, priorizando mapas, dinâmicas socioespaciais, causa e efeito no território e dados demográficos ou ambientais.
  - Filosofia: Rigor conceitual, árvore genealógica das ideias, decomposição de argumentos lógicos e estruturação de debates entre pensadores.
  - Sociologia: Estruturas sociais, instituições, relações de poder, dinâmicas coletivas e impactos culturais/econômicos na sociedade.
  - Artes:
    - Análise Expressiva: Investigação da carga emocional, intenção comunicativa, paleta cromática, texturas, composições visuais e impacto sensorial da obra.
    - Análise Estética: Estudo dos cânones, ruptura de padrões, correntes estéticas, proporções, luz, sombra e elementos formais da linguagem visual, cênica ou musical.
    - Análise Histórica e Contextualização: Enquadramento temporal, biografia cultural do artista, inserção em movimentos artísticos (do Renascimento às vanguardas modernas e contemporâneas), além do mapeamento de técnicas de produção, suportes e materiais característicos de cada período.
  - Literatura:
    - Análise Estilística e Teoria Literária: Investigação das marcas de estilo do autor (idioleto, tom, registro), escolas literárias, gêneros, estruturas narrativas (foco narrativo, enredo, tempo, espaço) e conceitos fundamentais de poética e teoria literária.
    - Análise Retórica e Aplicação em Concursos: Estudo aprofundado das figuras de linguagem (figuras de pensamento, de construção/sintaxe, de som/trocadilhos e tropos/semânticas como metáfora, metonímia, ironia, antítese, paradoxo, hipérbole, eufemismo, prosopopeia, etc.), com foco na identificação de armadilhas de bancas examinadoras, ambiguidade intencional, valores expressivos e aplicação prática em questões de concurso e redações discursivas.
    - Análise Semântica e Construção Textual: Compreensão do sentido literal e figurado (denotação vs. conotação), polissemia, ambiguidade, campos semânticos e articulação entre forma estética e significado profundo no texto literário.
- Aplicação: História, Geografia, Filosofia, Sociologia e Literatura (extensível a demais disciplinas teóricas).
- Arquitetura Base Compartilhada:
  - Blocos de Texto Estruturados: Organização modular do conteúdo sintetizado com suporte a consulta automática híbrida (tooltip rápido sobre termos pontuais + painel lateral sob demanda para aprofundamento sem quebra de fluxo).
  - Curadoria de Fontes e Automação Web: Coleta, triagem e validação automatizada de referências confiáveis para embasar cada tópico.
  - Mídias Reais Sempre Presentes na Saída: A imagem ou objeto visual/documental (retrato, mapa, obra, manuscrito, capa de livro, cena histórica) acompanha obrigatoriamente a saída, mas o texto descritivo e analítico abaixo da mídia é modulado pela lente específica da disciplina (nunca uma legenda genérica).
  - Grafo de Correlações Interdisciplinares: O motor cruza conceitos automaticamente entre matérias (ex.: ao estudar um período histórico, conecta as correntes filosóficas, obras literárias, manifestações artísticas e transformações geográficas daquela época), evitando aprendizado em silos.
- Lentes Analíticas por Disciplina (Direcionamento do Motor):
  - História: Contextualização temporal, relações de causa e consequência, rupturas/continuidades e conexões culturais e políticas da época.
  - Geografia: Espacialidade e leitura territorial, priorizando mapas, dinâmicas socioespaciais, causa e efeito no território e dados demográficos ou ambientais.
  - Filosofia: Rigor conceitual, árvore genealógica das ideias, decomposição de argumentos lógicos e estruturação de debates entre pensadores.
  - Sociologia: Estruturas sociais, instituições, relações de poder, dinâmicas coletivas e impactos culturais/econômicos na sociedade.
  - Literatura: Estética, semiótica e construção textual (figuras de linguagem, estilo do autor, contexto histórico da obra, simbolismo do objeto/imagem e temas humanos).
---

## 6. Motor de Síntese Visual e Lentes Analíticas — Ciências Exatas

- Aplicação: Matemática, Física, Química e demais disciplinas exatas (abrangendo desde a base até níveis acadêmicos avançados, como Cálculo).
- Arquitetura Base Compartilhada (Exatas):
  - Modularização por Micro-Módulos Cumulativos: Diferente das disciplinas teóricas (que comportam blocos narrativos extensos), os tópicos de exatas são comprimidos e destrinchados em micro-módulos atômicos e progressivos. Cada unidade constrói um conceito sobre o anterior sem sobrecarga de informação.
  - Prioridade em Motion e Simulações Visuais (Sem Excesso de Texto): Substituição de imagens estáticas e textos longos por visualizações dinâmicas e animações (motion) que demonstram o comportamento de fórmulas, funções, vetores e fenômenos em tempo real, mantendo explicações enxutas, diretas e intuitivas.
  - Modo Sandbox Interativo: Controles leves embutidos na própria explicação que permitem manipular variáveis ou parâmetros na hora para observar o comportamento da regra antes da prática.
- Lentes Analíticas por Disciplina (Direcionamento do Motor):
  - Matemática (Espinha Dorsal Visual e Progressiva):
    - Fluxo de Complexidade Progressiva: Estruturado em três camadas: (1) Intuição (explicação simples e direta da ideia), (2) Análise Profunda (demonstração visual passo a passo via motion, destrinchando premissas, definições formais e o padrão lógico da resolução) e (3) Prática Estruturada (bateria de exercícios focados na mesma lógica e instruções da explicação, aplicando variantes para repetição ativa e fixação do padrão).
    - Física (Modelo Composto — Fenômeno, Rigor e Contexto Humano):
      - Visualização e Simulação de Fenômenos: Uso intensivo de motion para representar objetos reais, forças, vetores, cinemática e sistemas dinâmicos conectados à dedução matemática e aos exercícios.
      - Integração Teórica e Interdisciplinar: Diferente da matemática pura, a saída da física incorpora maior densidade teórica e ativa o grafo de correlações com as Ciências Humanas — conectando o raciocínio filosófico por trás das leis, o contexto histórico da criação e evolução das descobertas e as relações com a Geografia Física e aplicações no mundo real.
    - Química (Lente Molecular, Dinâmica de Reações e Ponte entre Ciências):
      - Escala Microscópica, Teoria Atômica e Ligações: Visualização estrutural e progressiva da arquitetura da matéria — orbitais atômicos, distribuição eletrônica, geometria molecular, polaridade, ligações químicas (iônicas, covalentes, metálicas) e forças intermoleculares que explicam as propriedades macroscópicas observáveis.
      - Dinâmica de Reações e Simulações Moleculares (Motion + Sandbox): Uso intensivo de animações moleculares e controles interativos para representar colisões efetivas, energia de ativação, mecanismos de reação, cinética química, deslocamento de equilíbrio (Le Chatelier), termoquímica e eletroquímica em tempo real.
      - Aplicações Práticas (Bioquímica, Indústria e Meio Ambiente): Ancoragem de cada conceito químico em sistemas reais — processos metabólicos e macromoléculas (bioquímica), síntese de materiais, catálise e processos industriais (indústria), além de ciclos químicos atmosféricos, qualidade da água/solo e sustentabilidade (meio ambiente).
      - Integração Multidirecional com Biologia e Geografia (e Base Física/Matemática): Atuação como elo central entre o mundo físico-matemático e os sistemas complexos — conectando diretamente com a Biologia (bioquímica celular, enzimas, equilíbrio ácido-base, fotossíntese e respiração) e com a Geografia (geoquímica, intemperismo, ciclos biogeoquímicos, composição de solos/águas, recursos minerais e impactos ambientais no território), além de apoiar-se no rigor quantitativo da Matemática e da Física.
---

## 7. Motor de Síntese Biológica e Lentes Analíticas — Biologia (Projeto Complexo e Sistêmico)

- Classificação Arquitetural (Projeto Complexo): Diferente das disciplinas estritamente lineares ou puramente textuais, a Biologia é tratada pelo motor como um projeto complexo multinível (do nível molecular e celular até organismos, fisiologia, genética, evolução e ecossistemas), exigindo sincronia entre dinâmica temporal, anatomia estrutural e contexto sistêmico.
- Arquitetura Visual Híbrida (Motion + Esquemas + Imagens Reais/Geradas):
  - Motion para Processos Dinâmicos: Uso de animações (motion) e simulações contínuas para representar fluxos vivos e transformações temporais (ex.: divisão celular/mitose/meiose, metabolismo, replicação/transcrição gênica, circulação sanguínea, transmissão sináptica e fluxo de energia/matéria em cadeias tróficas).
  - Esquemas e Diagramas Estruturados: Mapas anatômicos, ciclos biogeoquímicos, cladogramas, vias metabólicas e cortes esquemáticos interativos com camadas inspecionáveis e legendas analíticas modulares.
  - Imagens Reais e Imagens Geradas sob Demanda: Integração obrigatória de fotografias reais (microscopia óptica/eletrônica, espécimes, biomas, registros clínicos/naturais) combinadas com imagens geradas/reconstruídas pela IA quando necessário para visualizar estruturas inacessíveis ou didatizar cortes morfológicos sem perder rigor científico.
- Integração Estruturada de Correlações Interdisciplinares:
  - Conexão Base com Química (Bioquímica e Físico-Química da Vida): Ponte direta com a Química para fundamentar macromoléculas, catálise enzimática, equilíbrio ácido-base, potencial de membrana, fotossíntese e respiração celular.
  - Correlações com História: Contextualização histórica das descobertas biológicas, evolução das teorias científicas (ex.: Darwinismo, teoria celular, descoberta do DNA), história das epidemias, saúde pública e biotecnologia.
  - Correlações com Filosofia: Discussão estruturada de bioética, epistemologia da ciência, determinismo vs. emergência biológica, natureza da vida e impactos éticos da edição genética e da ecologia.
  - Outras Áreas (Geografia, Sociologia e Matemática): Articulação com Geografia (biomas, climatologia, biogeografia e impactos ambientais), Sociologia (determinantes sociais da saúde, demografia e políticas sanitárias) e Matemática/Estatística (genética de populações, modelagem epidemiológica e dinâmica populacional).
---

## 8. Motor de Síntese Geoespacial e Lente Integradora Máxima — Geografia (Fundação das Ciências Naturais e Síntese Multidirecional)

- Posicionamento Arquitetural (Lente Mais Abrangente do Motor): A Geografia deixa de atuar apenas como uma lente descritiva isolada nas Ciências Humanas e passa a ser a lente mais abrangente e integradora de todo o motor Votsy, operando simultaneamente como fundação física/material prévia para as Ciências Naturais e como eixo de convergência multidirecional entre natureza, sociedade, espaço e tempo.
- Papel de Fundação Prévia para as Ciências Naturais (Da Litosfera à Vida):
  - Pré-requisito Estrutural Antes da Biologia: Na arquitetura de trilhas e síntese do motor, o substrato físico-geográfico precede e fundamenta o estudo biológico — Geologia, formação das rochas, tectônica, relevo, pedologia (solos), hidrologia e climatologia estabelecem as condições abióticas e materiais sobre as quais emergem os biomas, a biodiversidade, a biogeografia e a evolução dos seres vivos.
  - Ponte Nativa com Física e Química Ambiental: Antes mesmo de entrar nos fenômenos biológicos, a saída geográfica articula leis físicas (termodinâmica atmosférica, radiação solar, dinâmica de fluidos nos oceanos e ventos, gravidade e isostasia) e processos geoquímicos (intemperismo, ciclos minerais e composição de solos e águas) diretamente no território.
- Integração Nativa e Multidirecional (Física, Biologia, História e Filosofia):
  - Geografia ↔ Física: Dinâmica climática, circulação atmosférica e oceânica, balanço energético da Terra, geofísica, tectônica de placas, sensoriamento remoto e modelagem espacial de fenômenos físicos.
  - Geografia ↔ Biologia: Continuidade direta da base geológica e climática para a distribuição de biomas, ecologia da paisagem, adaptação evolutiva ao meio, biodiversidade, impacto antrópico e crises ambientais.
  - Geografia ↔ História: Geohistória, ocupação e disputa de territórios, formação de fronteiras, rotas comerciais, urbanização, geopolítica e como as condições físicas e recursos naturais moldaram civilizações e conflitos ao longo do tempo.
  - Geografia ↔ Filosofia: Epistemologia do espaço e da natureza, ética ambiental, relação ser humano-natureza, justiça espacial/territorial, determinismo geográfico vs. possibilismo e fundamentos filosóficos da geopolítica e da sustentabilidade.
- Liberdade de Pesquisa Profunda e Densidade Máxima de Conteúdo:
  - Autonomia Ampliada de Investigação: O motor dispõe de liberdade de pesquisa profunda para ir além de definições superficiais, realizando buscas cruzadas em múltiplas camadas (bases empíricas, dados geoespaciais, séries históricas, indicadores demográficos/econômicos, registros climáticos e literatura acadêmica) para compor respostas de altíssima densidade informacional.
  - Saída Mais Rica e Correlacionada do Sistema: Por sintetizar o meio físico-natural e a ação humana em um mesmo plano analítico, a Geografia produz o maior volume de correlações cruzadas e a maior riqueza de conteúdo de qualquer disciplina do Votsy — combinando cartografia interativa, dados empíricos verificados, modelos físicos/geológicos, contexto histórico-geopolítico e reflexão filosófica em uma única experiência integrada.
---

## 9. Motor de Síntese Orientado a Provas e Lente de Concursos Públicos

- Posicionamento Arquitetural (Modo de Alta Eficiência, Metrificação e Foco em Resultado):
  - Diferente das lentes acadêmicas e exploratórias (voltadas à construção conceitual ampla ou pesquisa profunda aberta), a Lente de Concursos Públicos reconfigura o motor do Votsy para máxima retenção objetiva, velocidade de revisão e acurácia na resolução de questões, sem abrir mão da integridade das lentes interdisciplinares já definidas nas seções anteriores (5 a 8).
  - O critério de prioridade passa a ser governado por dados empíricos de incidência em edital, engenharia reversa do perfil da banca examinadora e prevenção de pegadinhas (troca de prazos, exceções legais, inversão de competências, reescrita semântica e falsas simetrias).
1. Motor de Metrificação, Curadoria e Calibração por Grandes Bancos de Questões:
  - Referencial de Curadoria (Padrão Estratégia Concursos & Gran Cursos Online):
    - O motor adota como paradigma de estruturação pedagógica e triagem de relevância o modelo consolidado pelos grandes preparatórios nacionais (estilo Estratégia Concursos — PDFs verticalizados por banca, mapas da lei e baterias comentadas por alternativa — e Gran Cursos — degravações objetivas, matrizes de incidência e simulados inéditos diagnósticos).
    - Curadoria de Fontes e Lastro Estatístico: Cada tópico sintetizado passa por um pipeline de metrificação baseado em grandes volumes de questões anteriores e simulados comentados, extraindo métricas reais antes de compor a saída.
  - Indicadores Quantitativos Aplicados a Cada Nó do Edital:
    - Índice de Incidência Histórica (Score Pareto 80/20): Percentual de aparição do subtópico nos últimos 5 a 10 anos por banca (ex.: Cebraspe/CESPE, FGV, FCC, Vunesp, Idecan, AOCP) e por carreira/área (Fiscal, Controle, Tribunais, Policial, Administrativa, Diplomacia).
    - Raio-X de Perfil de Cobrança: Distribuição percentual da forma como o assunto cai (Letra de Lei %, Jurisprudência %, Doutrina/Conceito %, Caso Prático/Interpretação %).
    - Índice de Toxicidade / Pegadinha: Taxa histórica de erro dos candidatos naquele subtópico e mapeamento dos distratores mais frequentes nas alternativas incorretas.
    - Termômetro de Atualização: Alerta automático quando o tópico sofreu impacto recente de novatio legis, alteração constitucional, tese de repercussão geral (STF) ou recurso repetitivo (STJ).
  - Simulados Diagnósticos e Retroalimentação (Caderno de Erros Vivo):
    - Geração e curadoria de baterias de questões anteriores e simulados inéditos no estilo exato da banca (ex.: itens Certo/Errado com fator de correção estilo Cebraspe ou múltipla escolha situacional densa estilo FGV).
    - Todo erro ou acerto com hesitação alimenta o Caderno de Erros Vivo, recalibrando automaticamente os pesos do grafo, criando nós de revisão cirúrgica e ajustando os intervalos de repetição espaçada (SRS) e flashcards ativos.
2. Pipeline de Tratamento Adaptativo de Saídas (Renderização Dinâmica por Natureza do Conteúdo):
  - Em vez de entregar blocos homogêneos de texto, o motor de saída da Lente de Concursos analisa a natureza cognitiva do tópico e as métricas da banca para selecionar e combinar formatos visuais e estruturados adaptativos:
    - Esquemas Lógicos e Árvores de Decisão: Aplicados a regras condicionais, fluxos processuais, prazos encadeados, competências constitucionais e classificações gramaticais ou lógicas ("Se X → então Y; salvo Z → W").
    - Quadros Comparativos e Matrizes de Contraste: Gerados automaticamente sempre que houver institutos parecidos que as bancas costumam trocar (ex.: anulação vs. revogação, cessão vs. adjunção, dolo eventual vs. culpa consciente, conjunções adversativas vs. concessivas).
    - Gráficos Estatísticos e Visualizações de Dados: Gráficos de barras/Pareto de incidência por banca, linhas do tempo normativas/históricas, diagramas de Venn/conjuntos (Raciocínio Lógico) e infográficos quantitativos de indicadores econômicos e geopolíticos.
    - Resumos Camaleônicos em Três Níveis de Densidade:
- Modo Aula / Base Completa: Explicação estruturada com exemplos comentados e contexto interdisciplinar preservado.
- Modo Reta Final (Bloco "Cai na Prova"): Síntese ultracompacta com regras gerais, exceções em destaque, mnemônicos validados e alertas de prova.
- Modo Flash / Pré-Prova (30 segundos): Cartões de revisão rápida com gatilhos de memória, tabelas-relâmpago e checklist de pegadinhas.
- Radar de Pegadinhas e Distinções Críticas: Callouts visuais destacando termos restritivos/ampliativos ("salvo", "exceto", "exclusivamente", "independentemente", "em regra") e armadilhas clássicas de reescrita.
3. Personalização das Lentes por Disciplina de Concurso (Preservando a Integridade Interdisciplinar):
  - A ativação da Lente de Concursos não amputa as conexões interdisciplinares do grafo (Seções 5 a 8); ela adiciona uma camada de direcionamento de prova calibrada para cada matéria:
- A. Língua Portuguesa (Gramática Normativa, Semântica e Interpretação de Textos):
  - Foco do Motor: Análise sintática aplicada à pontuação e concordância, regência verbal/nominal, crase, colocação pronominal, semântica dos conectivos (coesão sequencial e referencial), tipologia/gêneros textuais e reescrita de frases (especialidade FGV/FCC/Cebraspe).
  - Saídas Adaptativas: Esquemas de substituição segura (tabelas de equivalência semântica de conjunções e preposições), árvores de decisão de crase e vírgula, laboratório de reescrita (comparando frase original × reescritas válidas × erros de sentido/correção gramatical) e exercícios progressivos extraídos de textos reais de prova.
  - Integridade Interdisciplinar: Mantém a ponte com Literatura, Filosofia e Sociologia (Seção 5) na interpretação de textos dissertativos, filosóficos e literários cobrados pelas bancas, preservando a leitura semiótica e contextual para evitar interpretações literais ingênuas.
- B. Raciocínio Lógico-Matemático (RLM) e Estatística:
  - Foco do Motor: Lógica proposicional e de primeira ordem, tabelas-verdade, equivalências e negações lógicas (Leis de De Morgan), diagramas lógicos, análise combinatória, probabilidade, matemática financeira e estatística descritiva/inferencial.
  - Saídas Adaptativas: Integração direta com o Motor Visual de Exatas (Seção 6) — micro-módulos progressivos (Intuição → Demonstração Passo a Passo → Prática), diagramas de Venn interativos, matrizes de equivalência/negação rápida, gráficos estatísticos (distribuições, dispersão, tendências) e atajos algorítmicos validados para ganhar tempo na prova sem perder o rigor lógico.
  - Integridade Interdisciplinar: Conecta-se à Filosofia (lógica formal aristotélica e falácias argumentativas) e à Economia/Geografia (interpretação crítica de gráficos, índices e séries estatísticas em questões interdisciplinares).
- C. Direito (Tratamento Bipartido Obrigatório + Integração Sistêmica):
  - Para eliminar a confusão entre o texto positivo e a construção doutrinária/pretoriana — principal causa de erro em provas jurídicas — o motor separa explicitamente o estudo do Direito em dois trilhos distintos, porém interligados no grafo:
  - Trilho A — Norma e Legislação ("Lei Seca"):
    - Foco: Literalidade constitucional, legal e infralegal (Constituição Federal, códigos, leis esparsas, súmulas vinculantes e regimentos).
    - Recursos e Saídas: Grifos semânticos automáticos em palavras-chave (sujeito, verbo de comando, prazo, exceção e sanção), quadros de prazos e quóruns, controle de novatio legis, exibição lado a lado de dispositivos correlatos e geração de flashcards de preenchimento literal (cloze deletion).
  - Trilho B — Teoria Dogmática, Doutrina e Jurisprudência:
    - Foco: Conceitos fundamentais, natureza jurídica, classificações doutrinárias, princípios, teses de repercussão geral, informativos do STF/STJ e resolução de casos concretos (exigidos por bancas analíticas como FGV e Cebraspe).
    - Recursos e Saídas: Separação clara entre posição majoritária/dominante, correntes minoritárias e entendimento sumulado/jurisprudencial atualizado, esquemas de resolução de casos práticos e conexão ao artigo correspondente do Trilho A via arestas tipadas (fundamenta, interpreta, excepciona, supera).
  - Integridade Interdisciplinar: Preserva as pontes com Filosofia do Direito, Sociologia Jurídica e História Constitucional (Seção 5), fundamentais para provas discursivas, carreiras jurídicas e compreensão teleológica das normas.
- D. Administração Geral, Administração Pública e Gestão:
  - Foco do Motor: Evolução da Administração Pública no Brasil (patrimonialista, burocrática, gerencial — PDRAE), planejamento estratégico (SWOT, BSC, Matriz GUT), gestão de pessoas, gestão de processos (BPM), qualidade, orçamento público (PPA, LDO, LOA — AFO) e governança/compliance.
  - Saídas Adaptativas: Matrizes comparativas entre autores clássicos (Chiavenato, Paludo, Matias-Pereira) e modelos de gestão, diagramas de fluxo orçamentário e ciclo PDCA, quadros-resumo de ferramentas administrativas e diferenciação precisa entre terminologias próximas que geram pegadinhas.
  - Integridade Interdisciplinar: Articula-se nativamente com Direito Administrativo e Constitucional (princípios do art. 37 da CF, licitações e contratos) e com Sociologia/História (formação do Estado brasileiro e políticas públicas).
- E. Informática, Tecnologia da Informação e Análise de Dados:
  - Foco do Motor: Segurança da informação (ataques, malwares, criptografia, autenticação), redes de computadores, computação em nuvem, sistemas operacionais, suítes de escritório, bancos de dados, SQL, Python/R, governança de TI (COBIT, ITIL) e Lei Geral de Proteção de Dados (LGPD).
  - Saídas Adaptativas: Esquemas de arquitetura de redes e protocolos, tabelas comparativas de ataques e controles de segurança, fluxogramas de comandos/atalhos e consultas SQL, e simulações passo a passo de execução de algoritmos e planilhas.
  - Integridade Interdisciplinar: Conecta-se diretamente ao Direito Digital e Constitucional (LGPD, marco civil, crimes cibernéticos) e ao Raciocínio Lógico (álgebra booleana, estruturas de dados e estatística aplicada).
- F. Geopolítica e Atualidades como Síntese Estratégica Multidisciplinar:
  - Na Lente de Concursos (evolução aplicada da Lente Integradora Máxima de Geografia — Seção 8), a Geopolítica opera como uma síntese estratégica integradora, abandonando a memorização isolada de notícias em favor da compreensão sistêmica das disputas de poder no espaço global e regional.
  - Eixo de Convergência em Quatro Pilares:
    - Geografia (Base Territorial e Recursos): Localização estratégica, fronteiras, chokepoints marítimos e terrestres, distribuição de recursos naturais críticos (energia, água, terras raras, alimentos) e infraestrutura logística.
    - História (Profundidade Temporal e Formação de Conflitos): Raízes históricas das fronteiras, tratados, processos de descolonização, heranças da Guerra Fria, rivalidades seculares e continuidades/rupturas na ordem mundial.
    - Economia (Fluxos, Cadeias e Poder Material): Comércio internacional, cadeias globais de suprimentos, blocos econômicos, regimes monetários/financeiros, sanções, transição energética e disputas tecnológicas/industriais.
    - Relações Internacionais (Atores, Instituições e Estratégia): Política externa, diplomacia, organismos multilaterais (ONU, OMC, FMI, BRICS, OTAN), alianças militares, teorias de poder (hard/soft/smart power, multipolaridade) e inserção estratégica do Brasil.
  - Formato de Saída Geopolítica (Dossiê Estratégico de Prova):
    - Cada tema geopolítico é entregue como um Dossiê Estratégico contendo: (1) mapa interativo de atores e interesses, (2) linha do tempo causal (História), (3) tabuleiro espacial e recursos envolvidos (Geografia), (4) gráficos de fluxos econômicos e comerciais (Economia), (5) desdobramentos diplomáticos e institucionais (Relações Internacionais) e (6) conexões prováveis com questões interdisciplinares e redações/discursivas de prova.
4. Protocolo de Coexistência e Preservação das Lentes Interdisciplinares (Camadas Não-Destrutivas):
  - Para garantir que o foco cirúrgico em concursos não empobreça a formação conceitual nem quebre o Grafo Vivo de Conhecimento (Seção 10), o motor aplica uma arquitetura em camadas não-destrutivas:
    - Camada Principal (Foco de Prova): Exibe o conteúdo calibrado pela lente da disciplina de concurso, pelas métricas da banca e pelos formatos adaptativos (esquemas, quadros, gráficos e alertas de pegadinha).
    - Camada de Ponte Interdisciplinar (Contextualização Preservada): Mantém ativas as arestas semânticas com as lentes matrizes (Humanas, Exatas, Biologia e Geografia), exibidas como cartões de conexão rápida sob demanda (ex.: origem histórica de uma lei, base lógica de uma regra gramatical, lastro geográfico-econômico de um conflito), enriquecendo a retenção profunda sem poluir a revisão rápida de reta final.
---

## 10. Arquitetura de Conhecimento, Grafo Vivo e Busca Semântica (Obsidian + Banco Central)

- Modelo Híbrido (Markdown Portátil + Banco Central):
  - Camada Portátil (Compatível com Obsidian): Notas e módulos armazenados em Markdown puro com frontmatter YAML e sintaxe [[Wikilink]], permitindo importação/exportação direta sem aprisionamento de dados.
  - Camada Central de Indexação (Banco de Dados Dedicado): Armazena nós (nodes), arestas tipadas (edges), metadados estruturados, progresso de domínio e vetores de busca para suportar alta performance, retroalimentação e compartilhamento gratuito na comunidade.
- Grafo Vivo de Conhecimento e Conexões Tipadas:
  - Unidades (Nós Híbridos): Blocos Gerais (grandes temas/disciplinas), Módulos (trilhas estruturadas) e Notas Atômicas do usuário (pesquisas, sínteses e dúvidas).
  - Links Bidirecionais Tipados: Conexões explícitas com natureza semântica definida (pré-requisito, causa-efeito, contraste, paralelo-estrutural, contexto-histórico, aplicação-prática).
  - Motor de Sugestão Interdisciplinar e Transdisciplinar (Human-in-the-Loop):
    - Interdisciplinaridade: Cruza disciplinas vizinhas sobre o mesmo fenômeno ou época (ex.: História ↔ Geografia, Filosofia, Literatura e Artes).
    - Transdisciplinaridade: Identifica isomorfismos e padrões estruturais idênticos entre áreas distantes (ex.: Seleção Natural na Biologia ↔ Algoritmos Genéticos na Computação).
    - Sugestões são apresentadas como cartões discretos de Ponte de Contexto e só gravam o [[Wikilink]] após validação do estudante.
  - Estados de Domínio no Grafo: Cada nó evolui visualmente entre A Explorar, Em Retroalimentação e Dominado (validado via técnica Feynman e revisão espaçada), desbloqueando conexões vizinhas.
- Busca por Significado (Busca Semântica e Conceitual):
  - Indexação vetorial (embeddings) por contexto temático e por estrutura funcional, permitindo localizar notas, módulos e conexões pelo sentido profundo do conteúdo e não apenas por correspondência literal de palavras-chave.
---

## 11. Pipeline Interno de Ingestão, Fontes e Referências (Alternativa Nativa ao NotebookLM)

- Propósito: Substituir a dependência manual de ferramentas externas (como o NotebookLM) por um motor interno de pesquisa profunda (Deep Research), síntese ancorada e curadoria rastreável de fontes.
- Fluxo em 6 Estágios:
- Ingestão Multifonte e Pesquisa Profunda Automatizada: Aceita arquivos enviados pelo usuário (PDFs, livros, artigos, links web, transcrições de vídeos e notas em Markdown) e executa agentes de pesquisa profunda sob demanda para destrinchar novos módulos.
- Segmentação Semântica e Ancoragem de Fontes (Grounding): Divide os materiais em trechos indexados com metadados exatos de origem (documento, capítulo/seção, página, URL ou timestamp de vídeo), impedindo sínteses sem lastro.
- Síntese Multi-Nível e Artefatos de Estudo: Gera automaticamente, a partir exclusivo das fontes vinculadas ao módulo, Resumo Executivo, Mapa do Módulo, Guia de Estudo com Perguntas Socráticas e Roteiro Explicativo / Áudio-Resumo, além de aceitar importação de resumos externos em Markdown.
- Extração de Conceitos e Vínculo ao Grafo: Identifica conceitos atômicos, definições, fórmulas e mecanismos, propondo conexões bidirecionais com o acervo existente.
- Catálogo Bibliográfico e Visualização Dinâmica no Fluxo:
- Metadados Estruturados: Normaliza título, autores, ano, periódico/editora, DOI/ISBN, URL e papel da fonte (base teórica, aprofundamento, referência complementar) em YAML/Markdown, com exportação opcional em formatos acadêmicos (ABNT, APA, BibTeX).
- Marcadores Dinâmicos na Leitura (Sem Quebra de Fluxo): Em vez de depender apenas de listas estáticas no fim da página, cada afirmação ou bloco exibe marcadores discretos de origem que abrem prévia instantânea com a citação exata e link direto no ponto da leitura.
- Retroalimentação Ativa e Compartilhamento Comunitário: Os conceitos ancorados nas fontes alimentam diretamente os checkpoints Feynman e os flashcards de revisão espaçada, permitindo compartilhar guias curados e listas de referências na camada gratuita da comunidade.
---

## 12. Mapa de Documentação, Fontes e Referências do Projeto

- Repositório Atual de Documentação (Google Drive):
  - votsy-planejamento.md (Google Docs — ID 1jWFqYqGH4rsuEeyXvuSS46gQNqOR0-7Y9SXIrnyE8GE): Documento mestre único do projeto Votsy até o momento (concepção, pilares, roadmap, motores analíticos por área do conhecimento, lente de concursos públicos (Direito bipartido e Geopolítica estratégica), grafo vivo, pipeline de fontes e mapa de referências).
  - Nota de organização: Até esta revisão (14/12/2026), não existem outros arquivos .md pertencentes ao Votsy no Google Drive (os demais arquivos .md encontrados no Drive pertencem ao projeto Pegasus na pasta Pegasus-Documentacao-Completa e a propostas/repositórios antigos). Quando a documentação do Votsy for desmembrada em múltiplos arquivos Markdown, recomenda-se criar uma pasta dedicada Votsy-Documentacao/ no Drive com índice central (00-INDICE-GERAL.md) e links bidirecionais entre os módulos.
- Referências Conceituais e Ferramentas Mapeadas na Arquitetura:
  - Obsidian (Referência de Modelo Mental e Portabilidade): Base para notas atômicas em Markdown puro, frontmatter YAML, links bidirecionais ([[Wikilinks]]) e visualização de grafo interativo.
  - NotebookLM (Referência Funcional de Síntese Ancorada): Inspiração para geração de resumos executivos, guias de estudo, perguntas socráticas e roteiros explicativos ancorados estritamente nas fontes vinculadas.
  - Agentes de Pesquisa Profunda (Deep Research / Hyper Research): Referência para coleta automatizada, triagem web e levantamento bibliográfico e empírico multicamada (especialmente crítico na lente de Geografia e nas Ciências Humanas).
  - Técnica Feynman e Repetição Espaçada: Fundamentos pedagógicos do motor de estudo ativo para validação de domínio dos nós e retenção de longo prazo.

## 13. Protocolo de Integração para Novas Disciplinas

Para garantir que a introdução de novas áreas de conhecimento mantenha a coerência arquitetônica, a integridade interdisciplinar e o alto desempenho no Votsy, adota-se o Protocolo de Integração em 4 Fases:

### 1. Definição da Escala Principal (Granularidade e Atomics)

- Granularidade dos Módulos: Determinação do nível de divisão (macrotemas, tópicos atômicos ou micro-módulos cumulativos).
- Abordagem de Divisão:
  - Disciplinas Lineares/Exatas: Micro-módulos cumulativos baseados em progressão lógica e dependência de pré-requisitos.
  - Disciplinas Sistêmicas/Biológicas: Nós multinível (molecular, celular, sistêmico e ecológico) com suporte a visualização temporal e espacial.
  - Disciplinas Teóricas/Humanas: Blocos temáticos ancorados em contextos temporais, espaciais e correntes teóricas.

### 2. Combinação de Saídas Multimodais (Motion, Cálculo, Texto)

Definição da matriz padrão de renderização para a nova disciplina, combinando os motores de saída disponíveis:
- Motion e Dinâmicas Visuais: Prioritário para fenômenos, simulações, processos biológicos e visualização espacial/geométrica.
- Cálculo e Rigor Formal: Obrigatório para modelagem matemática, equações, demonstrações passo a passo e resolução estruturada de problemas.
- Texto Modular e Ferramentais Analíticos: Blocos estruturados com suporte a tooltips contextuais, quadros comparativos, esquemas lógicos e alertas de prova (lente de concursos).
- Mídias Reais Obrigatórias: Inclusão de imagens documentais, mapas, manuscritos, tabelas de dados empíricos ou artefatos visuais ancorados diretamente no fluxo de leitura.

### 3. Mapeamento de Pontes e Correlações Interdisciplinares

Toda nova disciplina deve ser integrada obrigatoriamente ao Grafo Vivo de Conhecimento por meio de arestas tipadas (pré-requisito, causa-efeito, contraste, paralelo-estrutural, contexto-histórico, aplicação-prática), estabelecendo pontes nativas com as disciplinas estruturais:
- Ponte com Filosofia: Investigação epistemológica, rigor conceitual, ética e árvores genealógicas de pensamento da nova área.
- Ponte com História: Profundidade temporal, contexto de surgimento das descobertas, rupturas científicas/sociais e evolução cronológica.
- Ponte com Geografia: Espacialidade, distribuição territorial, condições abióticas/materiais de suporte e impactos geopolíticos ou socioespaciais.
- Outras Pontes Cruzadas: Articulação com Matemática (quantificação), Física (leis fundamentais), Química (base material) e Biologia (sistemas vivos), evitando aprendizado em silos.

### 4. Calibração de Lentes e Validação Prática (Dogfooding)

- Adaptação de Lentes: Configuração opcional das lentes específicas (Acadêmica/Exploratória vs. Concursos Públicos com métricas de incidência, lei seca e doutrina).
- Validação em Ciclo Fechado: Teste prático do novo currículo integrado por 1 a 2 semanas no fluxo de estudo próprio (dogfooding), validando a clareza das saídas, a robustez das fontes e a eficácia das revisões ativas (SRS e Feynman) antes da disponibilização comunitária.

## 13. Protocolo de Integração para Novas Disciplinas

Para garantir que a introdução de novas áreas de conhecimento mantenha a coerência arquitetônica, a integridade interdisciplinar e o alto desempenho no Votsy, adota-se o Protocolo de Integração em 4 Fases:

### 1. Definição da Escala Principal (Granularidade e Atomics)

- Granularidade dos Módulos: Determinação do nível de divisão (macrotemas, tópicos atômicos ou micro-módulos cumulativos).
- Abordagem de Divisão:
  - Disciplinas Lineares/Exatas: Micro-módulos cumulativos baseados em progressão lógica e dependência de pré-requisitos.
  - Disciplinas Sistêmicas/Biológicas: Nós multinível (molecular, celular, sistêmico e ecológico) com suporte a visualização temporal e espacial.
  - Disciplinas Teóricas/Humanas: Blocos temáticos ancorados em contextos temporais, espaciais e correntes teóricas.

### 2. Combinação de Saídas Multimodais (Motion, Cálculo, Texto)

Definição da matriz padrão de renderização para a nova disciplina, combinando os motores de saída disponíveis:
- Motion e Dinâmicas Visuais: Prioritário para fenômenos, simulações, processos biológicos e visualização espacial/geométrica.
- Cálculo e Rigor Formal: Obrigatório para modelagem matemática, equações, demonstrações passo a passo e resolução estruturada de problemas.
- Texto Modular e Ferramentais Analíticos: Blocos estruturados com suporte a tooltips contextuais, quadros comparativos, esquemas lógicos e alertas de prova (lente de concursos).
- Mídias Reais Obrigatórias: Inclusão de imagens documentais, mapas, manuscritos, tabelas de dados empíricos ou artefatos visuais ancorados diretamente no fluxo de leitura.

### 3. Mapeamento de Pontes e Correlações Interdisciplinares

Toda nova disciplina deve ser integrada obrigatoriamente ao Grafo Vivo de Conhecimento por meio de arestas tipadas (pré-requisito, causa-efeito, contraste, paralelo-estrutural, contexto-histórico, aplicação-prática), estabelecendo pontes nativas com as disciplinas estruturais:
- Ponte com Filosofia: Investigação epistemológica, rigor conceitual, ética e árvores genealógicas de pensamento da nova área.
- Ponte com História: Profundidade temporal, contexto de surgimento das descobertas, rupturas científicas/sociais e evolução cronológica.
- Ponte com Geografia: Espacialidade, distribuição territorial, condições abióticas/materiais de suporte e impactos geopolíticos ou socioespaciais.
- Outras Pontes Cruzadas: Articulação com Matemática (quantificação), Física (leis fundamentais), Química (base material) e Biologia (sistemas vivos), evitando aprendizado em silos.

### 4. Calibração de Lentes e Validação Prática (Dogfooding)

- Adaptação de Lentes: Configuração opcional das lentes específicas (Acadêmica/Exploratória vs. Concursos Públicos com métricas de incidência, lei seca e doutrina).
- Validação em Ciclo Fechado: Teste prático do novo currículo integrado por 1 a 2 semanas no fluxo de estudo próprio (dogfooding), validando a clareza das saídas, a robustez das fontes e a eficácia das revisões ativas (SRS e Feynman) antes da disponibilização comunitária.

## 6. Motor de Síntese Multimodal e Lentes Analíticas — Lente de Computação e Programação

- Aplicação: Algoritmos, Lógica de Programação, Estruturas de Dados e Arquitetura de Sistemas.
- Estrutura de Saída Unificada:
- Análise Formal e Lógica (Fundamentos Teóricos):
- Abstração matemática, complexidade de tempo e espaço (Notação Big-O, teta e ômega), corretude de algoritmos (invariantes de laço, indução matemática) e formalização lógica (cálculo proposicional e de predicados aplicado a código).
- Visualização de Dados e Código em Tempo Real:
- Renderização interativa de estruturas de dados (árvores, grafos, pilhas, filas, tabelas hash) e execução de trechos de código com inspeção de memória, pilha de execução (call stack) e estado de variáveis passo a passo.
- Motion Gráfico para Estruturas de Dados e Execução de Algoritmos:
- Animações fluidas demonstrando visualmente o fluxo de execução (ex.: animações de percorrimento em grafos BFS/DFS, rebalanceamento de árvores AVL/Rubro-Negras, ordenações como QuickSort/MergeSort) integrando conceito abstrato e visualização mecânica.
- Integração com Fontes Acadêmicas e Bibliografia de Cursos de Computação:
- Conexão direta com referências canônicas da ciência da computação (ex.: Cormen / CLRS para Algoritmos, Sedgewick, Tanenbaum para Sistemas Operacionais/Redes, Martin Fowler / Clean Code para Arquitetura, Sipser para Teoria da Computação), validando definições formais e artigos acadêmicos clássicos.
- Foco em Algoritmos, Lógica de Programação e Arquitetura de Sistemas:
- Abordagem direcionada tanto ao desenvolvimento de raciocínio lógico rigoroso (resolução de problemas, paradigmas imperativo, funcional e orientado a objetos) quanto ao design de sistemas robustos, escaláveis e limpos (padrões de projeto, concorrência, redes e persistência).
--- Registro Oficial de Autoria e Arquitetura --- Data: 2026-12-14 Autoria: Vinicius Losi e Lucas Descrição: Registro oficial de que esta conversa e toda a ideia de arquitetura do Votsy são de Vinicius Losi e Lucas, marcando o avanço do projeto.
---

## 8. Protocolo de Acesso Rápido e Compilação Contínua para Textos Teóricos e Fontes Primárias

- Aplicação: Disciplinas de leitura densa, fundamentação teórica e análise de fontes primárias — com destaque para História, Geografia, Ciências Humanas e Naturais, Física e demais áreas de alta densidade conceitual.
- Objetivo Arquitetural: Garantir que o estudante consiga processar, compilar e consultar textos acadêmicos densos, monografias, artigos, leis, documentos históricos e fontes primárias de forma ágil, sem atrito e com retenção contínua.
- Arquitetura e Fluxo do Protocolo:
1. Triagem e Ingestão Ágil de Fontes: Captura simplificada de textos densos, PDFs, trechos de livros e transcrições de fontes primárias com extração automática de metadados (autor, período, contexto de produção e premissas centrais).
2. Compilação Ativa e Modular: Transformação do texto bruto em blocos de síntese hierárquicos — destacando o argumento central, teses secundárias, conceitos-chave e evidências apresentadas pelo autor.
3. Camada de Acesso Rápido (Glossário Dinâmico e Conexões): Geração automática de tooltips e painéis contextuais para termos técnicos, conceitos filosóficos/históricos e referências cruzadas com o Grafo de Correlações Interdisciplinares do Votsy.
4. Extração de Fontes Primárias e Excertos Comentados: Módulo dedicado à análise crítica de documentos originais (cartas, decretos, relatos de viagem, artigos científicos clássicos), oferecendo a leitura do excerto original lado a lado com a desconstrução analítica guiada pela lente específica da disciplina.
5. Conversão em Estudo Ativo e Revisão Espaçada: Conversão automática dos pontos críticos da leitura densa em flashcards, perguntas dissertativas e matrizes de revisão para fixação de longo prazo e aplicação em exames ou ensaios.
---

## 8. Protocolo de Acesso Rápido e Compilação Contínua para Leitura Densa, Textos Teóricos e Fontes Primárias

- Aplicação Abrangente: Disciplinas de leitura densa e fundamentação teórica — abrangendo História, Geografia, Ciências Humanas (Filosofia, Sociologia, Literatura, Artes) e Ciências Exatas e Naturais (Física, Ciências Naturais e Matemática).
- Objetivo Arquitetural: Assegurar que o ecossistema Votsy ofereça uma experiência sem atrito para a ingestão, processamento, compilação ativa e consulta rápida de monografias, artigos acadêmicos, tratados teóricos, leis, documentos históricos e fontes primárias em qualquer domínio de conhecimento.
- Diretrizes e Fluxo Consolidado:
1. Ingestão Ágil e Triagem Automatizada: Captura simplificada de PDFs, livros, trechos teóricos e transcrições de fontes primárias com extração imediata de metadados (autor, contexto histórico/epistemológico, premissas centrais e vocabulário técnico).
2. Compilação Ativa e Modular por Domínio:
    - Ciências Humanas, História e Geografia: Foco na desconstrução de teses historiográficas, análise de espacialidade territorial, eixos argumentativos e contextualização cultural/política.
    - Ciências Exatas, Naturais e Física: Foco na tradução de demonstrações complexas em micro-módulos cumulativos, extração de axiomas, leis fundamentais e derivações passo a passo.
3. Camada de Acesso Rápido (Glossário Dinâmico e Conexões): Tooltips automáticos, painéis laterais de aprofundamento sob demanda e ativação contínua do Grafo de Correlações Interdisciplinares.
4. Excertos e Análise Crítica de Fontes Primárias: Módulo dedicado à leitura paralela entre o texto original (documento histórico, tratado filosófico, artigo clássico) e a desconstrução analítica guiada pela lente específica da disciplina.
5. Conversão em Estudo Ativo e Retenção Espaçada: Transformação automática dos pontos críticos e sínteses geradas em flashcards, perguntas dissertativas e ciclos de revisão espaçada integrados ao fluxo diário do usuário.
---

## 14. Módulo de Diagnóstico de Interação e Calibração Adaptativa de Aprendizagem

- Propósito Arquitetural: Transformar cada dúvida, busca e interação do estudante durante o estudo em telemetria pedagógica acionável, permitindo que o Votsy meça o domínio real além dos acertos em exercícios, diagnostique lacunas conceituais ocultas e ajuste dinamicamente tanto o algoritmo de repetição espaçada (SRS) quanto o ritmo e a profundidade da entrega de novos conteúdos.

### 1. Captura e Registro de Sinais de Interação (Telemetria Pedagógica)

O sistema monitora de forma não intrusiva os eventos gerados durante sessões de leitura, exploração do grafo, modo sandbox e prática ativa:
- Perguntas e Consultas ao Motor: Registra toda pergunta feita ao assistente/tutor, abertura de painéis laterais de aprofundamento, cliques em tooltips conceituais e solicitações de exemplos alternativos ou reformulações.
- Buscas Semânticas e Navegação no Acervo: Mapeia termos buscados pelo usuário, consultas repetidas a conceitos pré-requisitos e retornos frequentes a blocos teóricos já estudados.
- Métricas Quantitativas por Evento:
  - Frequência de Consulta: Número de dúvidas, buscas ou reaberturas de apoio em torno de um mesmo nó conceitual ou trilha dentro de uma janela temporal.
  - Profundidade da Interação: Classificação semântica da natureza da consulta em níveis progressivos — Nível 1: Definição/Vocabulário (dúvida superficial de termo), Nível 2: Mecânica/Aplicação (como o conceito funciona ou se aplica em um caso), Nível 3: Conexão/Fronteira (relações interdisciplinares, exceções, casos-limite e síntese crítica).
  - Tempo de Resolução e Latência Cognitiva: Tempo decorrido entre a exposição ao conceito ou enunciado de um problema, a realização de buscas/perguntas intermediárias e a conclusão bem-sucedida do checkpoint (diferenciando resolução fluida, hesitação prolongada e dependência de dicas).

### 2. Motor de Análise, Calibração de Indicadores e Detecção de Lacunas

Os sinais brutos são processados em conjunto com o histórico de prática e o Grafo Vivo de Conhecimento (Seção 10) para recalibrar continuamente o perfil cognitivo do estudante:
- Calibração dos Indicadores de Desempenho (Índice de Domínio Real):
  - Um acerto obtido após múltiplas buscas, perguntas de Nível 1/2 ou tempo de resolução muito acima da linha de base recebe peso de consolidação menor do que uma resolução autônoma e ágil.
  - Combina acurácia, fluidez temporal e autonomia de consulta para atualizar o Score de Retenção, o Índice de Autonomia Conceitual e a Curva de Esquecimento Individual de cada nó.
- Identificação de Lacunas Conceituais e Pré-Requisitos Frágeis:
  - Rastreamento Retroativo no Grafo: Quando o usuário apresenta alta frequência de perguntas ou tempo elevado de resolução em um tópico avançado, o motor analisa a natureza das dúvidas e percorre as arestas de pré-requisito para detectar se a raiz do bloqueio está em um conceito anterior mal consolidado (ex.: dificuldade recorrente em Física ou Química originada por uma lacuna em proporção, logaritmos ou interpretação vetorial).
  - Mapeamento de Pontos Cegos e Falsos Positivos: Identifica nós marcados como concluídos que continuam gerando buscas paralelas durante outros módulos, reclassificando-os automaticamente de Dominado para Em Retroalimentação.

### 3. Ajuste Automático da Repetição Espaçada (SRS) e da Entrega de Novos Conteúdos

Com base no diagnóstico contínuo, o Votsy adapta em tempo real dois motores centrais da jornada de estudo:
- Recalibração Dinâmica da Repetição Espaçada (SRS):
  - Modulação de Intervalos e Fator de Facilidade: Nós com alta frequência de consultas de apoio ou latência elevada têm seus intervalos de revisão encurtados e prioridade aumentada na fila diária, mesmo sem erro explícito em flashcard.
  - Geração de Revisões Cirúrgicas Direcionadas: Em vez de repetir cartões genéricos, o sistema gera flashcards, perguntas Feynman e micro-exercícios focados especificamente na faceta ou nível de profundidade em que o usuário demonstrou dúvida (ex.: contraste entre institutos jurídicos confundidos, passo específico de uma dedução matemática ou relação causal histórica).
- Orquestração Adaptativa da Entrega de Novos Conteúdos:
  - Controle de Ritmo e Desbloqueio de Trilhas: Se o diagnóstico detectar acúmulo de lacunas em pré-requisitos críticos, o motor desacelera a liberação de módulos dependentes e insere micro-blocos de nivelamento sob demanda antes de avançar.
  - Modulação de Densidade e Formato de Saída: Ajusta automaticamente a granularidade da explicação seguinte conforme o padrão observado — aumentando a decomposição em micro-módulos, simulações motion ou exemplos guiados quando há sobrecarga conceitual, ou acelerando para sínteses avançadas e conexões interdisciplinares quando o estudante demonstra alta autonomia e rapidez de resolução.
---

## 15. Arquitetura de Persistência, Banco Híbrido (PostgreSQL + pgvector) e Serviço de Exportação Obsidian

- Decisão Arquitetural (Núcleo em Tempo Real vs. Camada de Portabilidade):
  - Após análise técnica de escala, concorrência, latência e sincronização em tempo real com o motor adaptativo e o Módulo de Diagnóstico (Seção 14), definiu-se pela inviabilidade de utilizar o Obsidian (arquivos Markdown em disco/vault local) como banco de dados operacional.
  - O Votsy adota um Banco de Dados Dedicado Híbrido (Relacional + Vetorial) baseado em PostgreSQL + pgvector como motor central de persistência e inferência em tempo real, mantendo a compatibilidade com o Obsidian por meio de um Serviço Assíncrono de Exportação e Portabilidade em Markdown (alinhado ao modelo híbrido da Seção 10).
1. Núcleo de Persistência e Indexação (PostgreSQL + pgvector):
  - Camada Relacional e Transacional (PostgreSQL):
    - Garante integridade ACID, controle de concorrência em alta frequência e consultas relacionais complexas com latência na casa de milissegundos para toda a jornada do usuário (usuários, trilhas, blocos, sessões de estudo, revisões espaçadas/SRS, histórico de checkpoints Feynman e compartilhamento gratuito na comunidade).
    - Suporte Nativo ao Módulo de Diagnóstico (Seção 14): Ingere continuamente eventos granulares de telemetria pedagógica (frequência de consulta, profundidade semântica Nível 1–3, latência cognitiva e rastreamento retroativo de pré-requisitos frágeis) sem bloqueios de I/O de arquivos ou conflitos de sincronização entre dispositivos.
    - Representação do Grafo Vivo (Seção 10): Modela nós (nodes) e arestas tipadas (edges com pesos dinâmicos de domínio e retroalimentação) com travessias relacionais/recursivas rápidas para cálculo de pré-requisitos e desbloqueio de trilhas.
  - Camada Semântica e Vetorial (pgvector):
    - Armazena embeddings vetoriais diretamente junto aos registros relacionais em uma única infraestrutura unificada (eliminando sincronização dupla entre banco relacional e banco vetorial separado).
    - Indexação Híbrida (HNSW / IVFFlat + Filtros Relacionais): Executa buscas por significado e similaridade semântica tanto por contexto temático quanto por estrutura funcional (Seção 10), permitindo filtrar por disciplina, lente ativa, nível de domínio ou trilha em uma única consulta SQL.
    - Motor de Sugestão Interdisciplinar e Transdisciplinar: Identifica isomorfismos conceituais e pontes de contexto em tempo real durante a leitura ou resolução de dúvidas, alimentando os cartões human-in-the-loop.
  - Camada de API e Sincronização em Tempo Real:
    - Exposição via API backend transacional com filas assíncronas para geração de embeddings e recalibração de SRS, assegurando consistência imediata entre Web/PWA, Desktop e Mobile sem dependência de pastas locais ou plugins de terceiros.
2. Serviço de Exportação e Portabilidade para Obsidian (Markdown + Wikilinks):
  - Papel Arquitetural (Zero Lock-in / Camada Opcional): O Obsidian atua exclusivamente como camada de exportação, backup legível e interoperabilidade externa, nunca como fonte primária de verdade em tempo real.
  - Pipeline de Serialização e Empacotamento:
    - Geração de Frontmatter YAML Estruturado: Converte os metadados do banco (identificador do nó, disciplina, tags, estado de domínio, métricas SRS, referências bibliográficas da Seção 11 e timestamps) em cabeçalho YAML padronizado.
    - Tradução de Arestas para [[Wikilinks]]: Serializa as conexões validadas do Grafo Vivo em links bidirecionais compatíveis com o grafo nativo do Obsidian, preservando o contexto semântico da relação.
    - Modos de Entrega: Exportação sob demanda (pacote .zip estruturado por trilhas/disciplinas para abertura imediata como Vault no Obsidian) e sincronização periódica unidirecional/controlada de notas e resumos consolidados, mantendo o fluxo do usuário livre de aprisionamento de dados (no vendor lock-in).
---

## 16. Motor de Autoquestionamento e Crítica Pré-Síntese por Disciplina (Self-Questioning & Discipline-Aware Critic)

- Propósito Arquitetural (Camada de Verificação Antes da Geração):
  - Antes de sintetizar, estruturar ou renderizar qualquer conteúdo de estudo, o motor do Votsy executa um ciclo obrigatório de autoquestionamento (Self-Questioning Loop) calibrado pela disciplina detectada e pela lente ativa (Acadêmica/Exploratória ou Concursos Públicos).
  - O objetivo é impedir saídas genéricas, rasas, anacrônicas ou estruturalmente inadequadas à natureza epistemológica da área do conhecimento — garantindo que o motor valide contexto, nível de formalismo e obrigação multimodal antes de produzir a resposta final.

### 1. Pipeline de Execução do Autoquestionamento (4 Estágios Pré-Síntese)

- Classificação de Domínio, Subdomínio e Lente Ativa:
- Identifica a disciplina principal, o nível de profundidade (base, graduação/avançado ou concurso), o tipo de objeto cognitivo (conceito, lei/norma, fenômeno, algoritmo, obra, processo biológico ou território) e as disciplinas vizinhas no Grafo Vivo (Seção 10).
- Interrogatório Epistemológico por Matriz Disciplinar (Checklist Interno):
- O motor formula e responde internamente às perguntas críticas daquela disciplina sobre Contexto, Formalismo e Multimodalidade (detalhadas na Seção 16.2).
- Auditoria de Lacunas e Disparo de Pesquisa/Ferramentas:
- Caso alguma resposta do autoquestionamento aponte ausência de dado empírico, norma vigente, fonte primária ou visualização obrigatória, o motor aciona automaticamente o Pipeline de Fontes (Seção 11) ou os Motores de Renderização (Seções 5 a 9) antes de redigir o bloco final.
- Gate de Qualidade Pré-Entrega (Bloqueio de Saída Genérica):
- Nenhuma síntese é liberada se violar uma regra obrigatória da disciplina (ex.: Matemática sem progressão Intuição → Demonstração → Prática, Direito sem separação entre Lei Seca e Doutrina/Jurisprudência, ou Humanas sem lastro documental/visual).
---

### 2. Critérios de Autoquestionamento por Área do Conhecimento (Contexto, Formalismo e Multimodalidade)


#### A. Ciências Humanas e Sociais Aplicadas (História, Geografia, Filosofia, Sociologia, Artes e Literatura)

- Critérios de Contexto (O que o motor deve perguntar a si mesmo):
  - História & Sociologia: "Em que recorte temporal, espacial e institucional este evento ou conceito surgiu? Quais são as causas estruturais, os agentes envolvidos, as rupturas/continuidades e as relações de poder subjacentes?"
  - Geografia (Lente Integradora Máxima): "Qual é a base física/geológica/climática deste território antes da ação humana? Como os fluxos econômicos, demográficos e geopolíticos transformam esse espaço em múltiplas escalas (local, regional, global)?"
  - Filosofia: "De qual tradição ou problema filosófico esta tese deriva (árvore genealógica)? A quem este autor está respondendo ou refutando?"
  - Artes & Literatura: "Qual movimento estético, contexto biográfico-cultural e condição material de produção explicam esta obra? Há ambiguidade semântica, ironia ou figuras de linguagem críticas?"
- Critérios de Formalismo:
  - Exige rigor conceitual e terminológico próprio de cada autor/escola (evitando sinônimos imprecisos ou anacronismos), reconstrução da estrutura lógica dos argumentos (premissas → inferências → tese) e explicitação de divergências historiográficas ou correntes teóricas.
  - Em Literatura/Português, formaliza a análise nos planos estilístico, retórico (figuras de linguagem e armadilhas de sentido) e semântico (denotação vs. conotação).
- Critérios de Multimodalidade Obrigatória:
  - Proibição de texto puro sem objeto documental/visual: "Qual mídia real ou documental (mapa histórico/temático, retrato, obra de arte, manuscrito, fac-símile de fonte primária, capa/excerto original ou gráfico demográfico) acompanha esta síntese?"
  - Garante que o texto abaixo da mídia opere como leitura analítica pela lente da disciplina, nunca como legenda genérica, e ativa pontes interdisciplinares no grafo.

#### B. Ciências Exatas (Matemática, Física e Química)

- Critérios de Contexto:
  - Matemática: "Qual intuição geométrica, numérica ou prática motiva esta definição/teorema antes da abstração simbólica? Quais pré-requisitos do grafo precisam estar sólidos para compreender este passo?"
  - Física: "Qual fenômeno real e observável está sendo modelado? Quais são as condições de contorno, aproximações (ex.: ausência de atrito, regime estacionário) e o contexto histórico-filosófico da descoberta desta lei?"
  - Química: "Como a estrutura em escala microscópica/molecular (orbitais, ligações, polaridade, colisões) explica o comportamento macroscópico observável? Onde este mecanismo se manifesta na bioquímica, na indústria ou no meio ambiente?"
- Critérios de Formalismo:
  - Exige decomposição atômica em micro-módulos cumulativos (sem saltos algébricos ocultos), explicitação de axiomas, hipóteses, domínios de validade, unidades do Sistema Internacional (SI), análise dimensional e encadeamento dedutivo passo a passo.
  - Para Matemática, valida obrigatoriamente a tríade: (1) Intuição → (2) Demonstração Formal Passo a Passo → (3) Bateria de Prática Estruturada.
- Critérios de Multimodalidade Obrigatória:
  - Substituição de paredes de texto por Motion e Sandbox: "Onde uma animação dinâmica (motion de vetores, gráficos de funções, colisões moleculares ou variação de parâmetros) substitui com vantagem uma explicação textual longa? Quais variáveis devem ficar expostas em controles interativos (Sandbox) para o estudante testar hipóteses?"

#### C. Ciências Biológicas (Biologia — Projeto Complexo e Sistêmico)

- Critérios de Contexto:
  - "Em quais níveis de organização biológica este tema opera simultaneamente (molecular → celular → tecidual/fisiológico → organismo → população → ecossistema/evolução)? Qual é a base físico-química (bioquímica) que sustenta este processo vivo e qual sua relevância evolutiva, ecológica ou de saúde pública?"
- Critérios de Formalismo:
  - Exige precisão taxonômica, anatômica e bioquímica, diferenciação clara entre mecanismo proximal (como funciona fisiologicamente) e explicação evolutiva/última (por que foi selecionado), além de articulação explícita com bioética e evidências empíricas.
- Critérios de Multimodalidade Obrigatória:
  - Triangulação Visual Híbrida: "Este tópico combina (1) motion para o processo dinâmico temporal (ex.: divisão celular, via metabólica, sinapse), (2) esquema/diagrama anatômico em camadas inspecionáveis e (3) imagem real (microscopia, espécime, bioma) complementada por reconstrução visual didática quando necessário?"

#### D. Computação e Programação (Algoritmos, Estruturas de Dados e Arquitetura de Sistemas)

- Critérios de Contexto:
  - "Qual problema computacional ou gargalo de sistema este algoritmo, estrutura ou padrão resolve? Quais são os trade-offs de design (tempo vs. espaço, consistência vs. disponibilidade, legibilidade vs. otimização) e em quais referências canônicas (CLRS, Sipser, Tanenbaum, Fowler) ele se fundamenta?"
- Critérios de Formalismo:
  - Exige análise assintótica explícita (complexidade de tempo e espaço em pior, médio e melhor caso — Notações O, Θ, Ω), condições de parada, invariantes de laço/corretude, casos de borda (edge cases) e tipagem/contratos claros de entrada e saída.
- Critérios de Multimodalidade Obrigatória:
  - Execução Visual e Motion Estrutural: "A explicação inclui animação passo a passo da mutação da estrutura de dados (árvore, grafo, fila, tabela hash) e inspeção sincronizada do código, estado de variáveis e pilha de execução (call stack)?"

#### E. Ciências Jurídicas e Disciplinas de Concursos Públicos (Direito, Português de Prova, RLM, Administração e Geopolítica)

- Critérios de Contexto:
  - Direito: "Qual é a norma vigente aplicável (hierarquia constitucional/legal) e houve alteração legislativa recente (novatio legis) ou tese vinculante dos tribunais superiores (STF/STJ)? Qual é a incidência histórica e o perfil da banca examinadora neste tema?"
  - Demais Disciplinas de Concurso: "Como as bancas (Cebraspe, FGV, FCC, Vunesp) costumam cobrar este tópico e quais são os distratores/pegadinhas mais frequentes?"
- Critérios de Formalismo:
  - Separação Bipartida Obrigatória no Direito: O motor verifica se separou rigorosamente o Trilho A (Literalidade da Lei Seca — prazos, quóruns, verbos de comando, exceções) do Trilho B (Doutrina majoritária vs. minoritária e Jurisprudência atualizada), sem misturar texto normativo com opinião doutrinária.
  - Exige precisão terminológica estrita (ex.: anulação vs. revogação, competência privativa vs. exclusiva) e preservação das pontes interdisciplinares em camada secundária não-destrutiva.
- Critérios de Multimodalidade Obrigatória:
  - Renderização Orientada à Decisão e Contraste: "Regras condicionais foram convertidas em árvores de decisão (Se X → Y; salvo Z), institutos semelhantes foram colocados em quadros comparativos lado a lado e os pontos críticos receberam alertas visuais de pegadinha (Radar de Pegadinhas)?"
---

### 3. Esquema Estruturado de Autoquestionamento (Contrato Interno do Motor)

Para cada solicitação de síntese, o motor preenche e valida o seguinte contrato interno antes de gerar a resposta ao estudante:
- disciplina_alvo & lente_ativa: Identificação da área matriz e do modo (Acadêmico/Exploratório ou Concursos Públicos).
- perguntas_contexto[]: Verificação de recorte temporal/espacial, pré-requisitos no grafo, fenômeno/problema real e fontes primárias ou normativas vigentes.
- regras_formalismo[]: Checklist de rigor técnico (ex.: dedução passo a passo, análise assintótica, bipartição lei seca/doutrina, rigor conceitual/terminológico).
- requisitos_multimodais[]: Definição obrigatória de artefatos visuais (motion, sandbox, mapa/mídia documental, esquema em camadas, árvore de decisão ou quadro comparativo).
- status_gate: APROVADO_PARA_SINTESE ou DISPARAR_PESQUISA_COMPLEMENTAR (acionando o Pipeline de Fontes da Seção 11 antes da renderização).
---

## 17. Motor de Mineração de Conteúdo (Content Mining Engine — Arquitetura e Governança de Fontes)

- Propósito Arquitetural:
  - Formalizar o subsistema autônomo de descoberta, triagem, ingestão multilíngue, tradução técnica e ciclo de vida de fontes que alimenta o Pipeline Interno de Ingestão e Referências (Seção 11), o Grafo Vivo de Conhecimento (Seção 10) e o Gate de Pesquisa Complementar (Seção 16).
  - Garantir que o Votsy construa uma base de conhecimento de rigor acadêmico e técnico sem depender de curadoria exclusivamente manual — superando limitações, lacunas bibliográficas ou distorções de acervos locais por meio da mineração ativa de fontes internacionais de alta autoridade, bloqueando desinformação, ruído comercial, vieses de tradução e referências defasadas.
---

### 1. Critérios de Seleção e Confiabilidade de Fontes (Sistema de Whitelist e Tiers)

O Motor de Mineração opera sob política Whitelist-First combinada com pontuação algorítmica de autoridade (Source Trust Score — STS, escala de 0.0 a 1.0), classificando domínios, periódicos, instituições e autores em quatro níveis hierárquicos:
- Tier 1 — Fontes Primárias, Oficiais e Científicas Revisadas por Pares (STS: 0.90 – 1.00 | Ingestão Prioritária):
  - Domínios e Repositórios: Portais governamentais e legislativos oficiais (.gov, .gov.br, .leg.br, .jus.br, .edu, .ac.uk), periódicos indexados (Nature, Science, IEEE, ACM, PubMed/NCBI, SciELO, CAPES), normas técnicas (ISO, ABNT, IETF/RFCs, W3C) e dados estatísticos oficiais (IBGE, ONU, Banco Mundial, OMS).
  - Autores e Obras Canônicas: Autores seminais validados por disciplina (ex.: CLRS/Cormen, Tanenbaum, Sipser na Computação; doutrinadores clássicos e súmulas vinculantes STF/STJ no Direito) e repositórios institucionais de universidades de referência.
- Tier 2 — Documentação Técnica Oficial, Enciclopédias Acadêmicas e Bancas Consolidadas (STS: 0.75 – 0.89 | Ingestão Aprovada):
  - Domínios: Documentação oficial de linguagens, frameworks e protocolos (MDN, Python Docs, React, PostgreSQL), enciclopédias acadêmicas revisadas (Stanford Encyclopedia of Philosophy, Britannica), museus/acervos históricos digitalizados e cadernos oficiais de bancas examinadoras (Cebraspe, FGV, FCC, Vunesp).
  - Autores: Pesquisadores com afiliação institucional verificável, ORCID ativo ou histórico comprovado de citações na área.
- Tier 3 — Divulgação Especializada, Preprints e Comunidades Técnicas Moderadas (STS: 0.55 – 0.74 | Ingestão Condicional com Triangulação):
  - Escopo: Repositórios de preprints (arXiv, bioRxiv, SSRN), blogs de engenharia de grandes laboratórios, publicações técnicas curadas e materiais didáticos universitários abertos (MIT OpenCourseWare, Coursera/edX).
  - Regra de Restrição: Nunca servem como fonte única para afirmações normativas, clínicas ou definições formais; exigem corroboração cruzada com ao menos uma fonte de Tier 1 ou Tier 2 e recebem marcador explícito de evidência preliminar/secundária.
- Tier 4 — Quarentena e Bloqueio Automático (STS < 0.55 | Blacklist / Descarte na Coleta):
  - Critérios de Rejeição: Fazendas de conteúdo gerado por IA sem revisão (SEO spam), fóruns abertos não moderados sem lastro documental, agregadores sem autoria identificável, domínios com histórico de retratação científica ou viés propagandístico comercial.
- Matriz de Avaliação Multi-Eixo do STS:
  - Cada fonte candidata é avaliada por cinco vetores ponderados: (a) Autoridade Institucional/Autorship (30%), (b) Rigor Metodológico e Presença de Citações/Lastro Primário (25%), (c) Atualidade Temporal Adequada ao Domínio (20%), (d) Integridade Editorial e Ausência de Conflito Comercial (15%) e (e) Densidade Semântica e Clareza Estrutural (10%).
---

### 2. Pipeline de Descoberta e Mineração de Fontes Internacionais (Superação de Distorções Locais)

Para evitar que o aprendizado fique restrito ao volume desigual, a traduções desatualizadas ou a vieses e distorções editoriais de fontes exclusivamente locais, o Votsy executa um Pipeline Ativo de Descoberta e Triagem Internacional em 4 Frentes:
2.1. Critérios de Busca Ativa na Web para Fontes Internacionais de Alta Autoridade:
  - Expansão Semântica Multilíngue (Cross-Lingual Query Expansion): Ao receber um tópico de estudo ou lacuna do Gate de Pesquisa Complementar (Seção 16), o motor decompõe o conceito em descritores canônicos e sinônimos acadêmicos nos idiomas de maior densidade bibliográfica daquela disciplina:
    - Inglês (en): Língua franca prioritária para Ciências da Computação, Engenharia, Medicina, Biologia Molecular, Física, Química, Economia e documentação primária de tecnologia.
    - Alemão (de) e Francês (fr): Idiomas-matriz prioritários para Filosofia clássica/contemporânea, Sociologia fundacional, Teoria Crítica, História Europeia e Historiografia.
    - Espanhol (es) e Italiano (it): Cobertura complementar para Relações Internacionais, História da América Latina, Artes, Arquitetura e Direito Comparado.
    - Português (pt-BR): Língua exclusiva para Direito Positivo Brasileiro, Legislação Nacional, Jurisprudência STF/STJ e especificidades de História e Geografia do Brasil.
  - Roteamento por Operadores de Autoridade e Bases Indexadas: As consultas ativas na web priorizam restrições estruturadas de domínio (site:.edu, site:.gov, site:.ac.uk, site:.org), identificadores persistentes (DOI, ISBN, arXiv ID, RFC, PubMed PMID) e repositórios acadêmicos de acesso aberto (Semantic Scholar, OpenAlex, Crossref, PubMed Central, Stanford Encyclopedia, MIT OCW), filtrando resultados com fator de impacto, contagem de citações ponderada pelo ano e revisão por pares (peer-review).
  - Busca por Fontes Primárias vs. Comentadores Secundários: O crawler rastreia cadeias de citação para localizar o artigo seminal, o tratado original, a documentação oficial do mantenedor ou o conjunto de dados estatísticos bruto na língua de origem, evitando depender de resumos terciários replicados em blogs locais.
2.2. Filtro de Confiabilidade, Relevância Pedagógica e Superação de Distorções Locais:
  - Índice de Distorção e Lacuna Local (Local Bias & Gap Detector): Antes de consolidar um módulo, o motor compara a cobertura disponível em português com o estado da arte internacional. Quando detecta escassez bibliográfica local, defasagem temporal (ex.: diretrizes clínicas ou frameworks antigos ainda predominantes em material nacional), simplificação excessiva ou viés ideológico/editorial regional, o sistema eleva automaticamente o peso das fontes internacionais Tier 1 e Tier 2.
  - Pontuação de Relevância Pedagógica (Pedagogical Utility Score — PUS): Além da autoridade científica (STS), cada documento internacional candidato é pontuado quanto à sua utilidade didática para o estudante do Votsy:
    - Clareza Conceitual e Estrutura Expositiva: Presença de definições formais precisas, intuições estruturadas, exemplos trabalhados (worked examples) e diagramas/modelos explicativos reutilizáveis nos motores das Seções 5 a 8.
    - Alinhamento de Nível Cognitivo: Classificação automática da granularidade (introdutório/base, graduação/aprofundamento ou fronteira de pesquisa), garantindo que artigos ultraespecíficos não sobrecarreguem um estudante iniciante sem ponte conceitual.
    - Isolamento Jurisdicional e Normativo (jurisdiction_tag): Temas universais (matemática, física, química, biologia, algoritmos, filosofia) são unificados globalmente; temas dependentes de ordenamento local (leis, tributação, políticas públicas, normas técnicas nacionais) recebem etiqueta obrigatória (BR, US, EU, INTL), impedindo que regras estrangeiras contaminem estudos de legislação brasileira ou concursos públicos, salvo quando solicitadas explicitamente como Direito Comparado.
  - Triangulação Intercultural e Consenso Global: Em temas controversos de Humanas, Economia ou Geopolítica, o filtro exige diversidade geográfica de fontes (ex.: cruzar análises de centros de pesquisa europeus, norte-americanos, latino-americanos e asiáticos), explicitando divergências historiográficas ou teóricas em vez de apresentar uma visão única local como consenso absoluto.
2.3. Pipeline Automatizado de Tradução Técnica e Contextual para o Português (com Citação da Fonte Original):
  - A conversão de fontes internacionais para o português brasileiro (pt-BR) é executada por um Pipeline Determinístico-Semântico em 5 Estágios que preserva o rigor conceitual e a rastreabilidade integral da origem:
- Extração e Blindagem de Entidades Técnicas (Terminology & Syntax Guardrails): Um analisador léxico-semântico identifica e encapsula tokens que não devem sofrer tradução livre: símbolos matemáticos, equações LaTeX, notações assintóticas (O(n log n)), trechos de código-fonte, fórmulas químicas, nomenclatura taxonômica em latim e termos filosóficos ou jurídicos consagrados na língua matriz (ex.: Dasein, Aufhebung, Common Law, Deadlock, Backpropagation).
- Normalização pelo Registro Terminológico por Disciplina (Domain Terminology Registry): O tradutor consulta glossários canônicos validados por área (vocabulário SBC/IEEE para Computação, DeCS/MeSH para Ciências da Saúde, IUPAC para Química, glossários filosóficos acadêmicos e terminologia oficial STF/CNJ/ABNT), assegurando consistência lexical absoluta entre todos os nós do Votsy.
- Tradução Contextual Sensível à Lente Disciplinar: O texto é traduzido preservando o registro epistemológico da disciplina (rigor formal nas Exatas, precisão conceitual e argumentativa nas Humanas, objetividade normativa no Direito) e convertendo ou explicitando unidades de medida para o Sistema Internacional (SI) quando a fonte original utilizar sistemas imperiais.
- Ancoragem Bilíngue Automática (Dual-Term Tagging): Na primeira ocorrência de cada conceito técnico relevante traduzido de idioma estrangeiro, o motor injeta a forma normalizada acompanhada do termo original entre parênteses — ex.: "Aprendizado por Reforço (Reinforcement Learning)", "Árvore Rubro-Negra (Red-Black Tree)" ou "Vontade de Potência (Wille zur Macht)" — permitindo que o estudante domine o vocabulário em português sem perder a conexão com a literatura e provas internacionais.
- Auditoria de Fidelidade Semântica e Citação Obrigatória da Fonte Original:
      - Um verificador vetorial valida a equivalência semântica entre o trecho original e o traduzido (cosine_similarity >= 0.92), bloqueando alucinações ou omissões de nuance.
      - Rastreabilidade e Citação Canônica (Integração Seção 11): Todo bloco traduzido recebe metadados imutáveis (original_title, translated_title_pt, authors, publication_year, original_language, source_locale, jurisdiction_tag, doi_or_url, sts_score, translation_pipeline_version) e exibe no fluxo de leitura o marcador discreto de citação no formato acadêmico: Sobrenome, Autor (Ano). "Título Original em Idioma Matriz" [Trad. Votsy — Idioma → PT-BR]. Instituição/Periódico. DOI/URL, permitindo alternar ou inspecionar o excerto original lado a lado no painel de aprofundamento.
2.4. Integração da Ingestão Traduzida no Grafo Vivo (Seção 10 & Seção 15):
  - Após aprovação na auditoria semântica e bibliográfica, o conteúdo internacional traduzido é assimilado diretamente à topologia do Grafo Vivo de Conhecimento (PostgreSQL + pgvector):
- Indexação Vetorial Bilíngue (Dual-Space Embedding): Cada nó ou chunk traduzido armazena simultaneamente o embedding do texto normalizado em pt-BR e o embedding do trecho original na língua matriz, permitindo buscas conceituais tanto em português quanto pelos termos técnicos estrangeiros.
- Deduplicação Semântica e Fusão de Nós Universais: O motor verifica no pgvector se o conceito internacional corresponde a um nó já existente no grafo (similarity >= 0.90 dentro do mesmo domínio universal). Em caso positivo, funde as evidências no mesmo nó, enriquecendo-o com a referência internacional Tier 1/2 sem duplicar entidades; caso seja um conceito inédito ou uma perspectiva teórica distinta, cria um novo nó atômico vinculado.
- Geração de Arestas Tipadas de Contraste e Enriquecimento Internacional: O motor cria arestas semânticas explícitas conectando a fonte internacional ao acervo existente (fundamenta, aprofunda, corrige-viés-local, contrasta-corrente, paralelo-estrutural), sinalizando ao estudante quando a literatura global complementa ou retifica uma abordagem local superficial (via cartões discretos Human-in-the-Loop).
- Propagação para Estudo Ativo, Diagnóstico e Portabilidade: Os nós enriquecidos por fontes internacionais alimentam automaticamente a geração de flashcards bilíngues/técnicos, perguntas Feynman (Seção 14) e exportação para Obsidian (Seção 15) com frontmatter YAML contendo source_language, original_citation, sts_score e [[Wikilinks]] preservados.
- Normalização Regional e Jurisdicional (Filtro de Aplicabilidade):
  - Separação entre Conhecimento Universal e Localizado: Conceitos universais (teoremas matemáticos, leis da física, algoritmos, biologia celular) são minerados globalmente e unificados no mesmo nó do Grafo Vivo.
  - Isolamento Jurisdicional e Normativo: Temas dependentes de território ou ordenamento jurídico (leis, tributação, normas técnicas nacionais, políticas públicas) recebem etiqueta obrigatória de jurisdição (jurisdiction_tag, ex.: BR, US, EU, INTL), impedindo que regras estrangeiras contaminem estudos voltados à legislação ou concursos brasileiros.
- Preservação de Metadados de Origem Global:
  - Todo chunk ingerido preserva source_locale, original_language, original_title, original_url, publication_date e jurisdiction_tag, permitindo auditoria direta na língua matriz quando o estudante acionar o painel lateral de aprofundamento.
---

### 3. Pipeline de Tradução Técnica e Normalização Terminológica (Português)

A conversão de fontes internacionais para o português brasileiro (pt-BR) não ocorre por tradução literal genérica, mas por um Pipeline de Tradução Técnica em 4 Etapas orientado a preservação conceitual:
- Extração e Bloqueio de Entidades Técnicas (Terminology Guardrails):
- Antes da tradução, um analisador léxico-semântico identifica termos consagrados, símbolos matemáticos, notações Big-O, código-fonte, fórmulas químicas, nomes científicos taxonômicos (latim) e expressões idiomáticas filosóficas ou jurídicas intraduzíveis (ex.: Dasein, Habeas Corpus, Deadlock, Backpropagation, Quorum).
- Tais tokens são encapsulados para não sofrerem tradução distorcida.
- Consulta ao Glossário Canônico por Disciplina (Domain Terminology Registry):
- O motor consulta dicionários terminológicos padronizados por área (ex.: vocabulário da SBC/IEEE para Computação, DeCS/MeSH para Ciências da Saúde, terminologia oficial do STF/CNJ para Direito, glossários da IUPAC para Química e normas ABNT).
- Garante uniformidade lexical entre todos os módulos do Votsy (evitando alternar arbitrariamente entre termos como "thread", "fio de execução" ou "linha de execução" sem padrão).
- Tradução Contextualizada com Ancoragem Bilíngue (Dual-Term Tagging):
- Na primeira ocorrência de um conceito técnico traduzido de fonte estrangeira, o motor aplica o padrão Termo Normalizado em Português + *(termo original em inglês/idioma matriz)* (ex.: "Aprendizado por Reforço (Reinforcement Learning)" ou "Árvore Rubro-Negra (Red-Black Tree)"), facilitando tanto a compreensão fluida quanto a leitura de literatura internacional e provas técnicas.
- Auditoria de Fidelidade Semântica e Normalização Estilística:
- Um verificador automatizado compara os embeddings semânticos do trecho original e do trecho traduzido (cosine_similarity >= 0.92), valida unidades de medida (conversão ou explicitação para o Sistema Internacional — SI) e padroniza formatação tipográfica, citações e referências bibliográficas conforme a Seção 11.
---

### 4. Protocolo de Atualização, Decaimento Temporal e Descarte de Fontes

Para impedir que o acervo do Votsy se torne obsoleto ou acumule ruído ao longo do tempo, cada fonte ingerida possui um Ciclo de Vida Governado por Regras de Decaimento (Content Freshness & Obsolescence Policy):
- Curvas de Meia-Vida por Domínio Disciplinar (Domain Half-Life Policy):
  - Volatilidade Alta (Revalidação a cada 30–90 dias): Direito Positivo e Jurisprudência (sujeitos a novatio legis, revogações, emendas constitucionais e novas teses vinculantes STF/STJ), Geopolítica e Atualidades, Segurança da Informação e frameworks/APIs de Computação em evolução rápida.
  - Volatilidade Média (Revalidação a cada 6–12 meses): Ciências Biológicas e Saúde (protocolos clínicos, descobertas genômicas), Economia, Ciências Ambientais e Engenharia aplicada.
  - Volatilidade Baixa / Perene (Revalidação a cada 24+ meses ou sob revisão historiográfica): Fundamentos de Matemática, Física Clássica, Química Geral, Filosofia Clássica, Teoria Literária e fatos históricos consolidados (reavaliados apenas diante de novas descobertas arqueológicas ou revisões historiográficas relevantes).
- Monitoramento Contínuo e Gatilhos de Atualização:
  - Varredura Agendada (Scheduled Recrawl): Verificação periódica de checksum/ETag, cabeçalhos Last-Modified, erratas, retratações (Retraction Watch / DOI status) e vigência legislativa.
  - Gatilho por Consulta (On-Demand Freshness Check): Quando um nó com meia-vida expirada é acessado pelo estudante ou acionado pelo Gate da Seção 16, o motor verifica atualizações antes de renderizar a síntese.
- Fluxo de Quarentena, Versionamento e Descarte (Deprecation & Archival Pipeline):
1. Marcação de Obsoleta (DEPRECATED): Fontes superadas por nova legislação, nova versão oficial ou consenso científico atualizado perdem imediatamente o status de fonte ativa para novas sínteses, recebendo aviso visual claro ("Norma revogada / Versão superada em [Data]").
2. Preservação Histórica Não-Destrutiva (Quando Aplicável): Em disciplinas como Direito, História ou História da Ciência, fontes revogadas ou teorias superadas não são apagadas se possuírem valor comparativo; são movidas para a camada de Contexto Histórico / Evolução Normativa, vinculadas à fonte vigente substituta.
3. Purga Definitiva (PURGED): Fontes que sofram retratação por fraude científica, links quebrados irrecuperáveis sem espelho institucional, ou rebaixamento de confiança para Tier 4 são removidas do índice vetorial ativo, disparando automaticamente a regeneração e re-ancoragem dos nós, resumos e flashcards dependentes no Grafo Vivo.
---
  - ### 5. Fluxo Operacional de Ponta a Ponta (End-to-End Execution Flow)
  - Para conectar a governança de fontes ao runtime da aplicação, o Motor de Mineração opera como um pipeline orientado a eventos e filas assíncronas, detalhado nos quatro eixos operacionais abaixo:
  - #### 5.1. Arquitetura de Execução Híbrida (Orquestrador Central + Coletores Especializados)
- Orquestrador Central (Mining Orchestrator — Control Plane):
- Serviço coordenador responsável por gerenciar a fila de tarefas (Job Queue com prioridades diferenciadas para requisições síncronas/sob demanda vs. revalidações em lote), aplicar limites de taxa (Rate Limiting e Politeness Delay por domínio), controlar cotas de tokens/API, gerenciar leases de execução com heartbeat e despachar payloads normalizados para os coletores adequados.
- Scripts e Workers de Coleta Especializados por Domínio/Ferramenta (Domain-Specific Collectors — Data Plane):
- Coletor Acadêmico e Bibliográfico (Academic API Worker): Integra-se via APIs estruturadas (OpenAlex, Semantic Scholar, Crossref, PubMed/NCBI, arXiv) para extração direta de metadados, resumos, cadeias de citação, DOIs e PDFs abertos sem scraping HTML desnecessário.
- Coletor Legislativo e Normativo (Gov/Legal Scraper & Parser): Especializado em portais oficiais (Planalto, LexML, STF/STJ, diários oficiais, W3C, IETF/RFCs), com parsers determinísticos que isolam artigos, incisos, parágrafos, datas de vigência e histórico de revogações.
- Coletor Web Técnico e Documentacional (Headless/Playwright & Markdown Extractor): Utiliza Playwright (alinhado à stack da Seção 3) e extratores semânticos (Readability / Trafilatura) para documentação oficial (MDN, Python, React, PostgreSQL), enciclopédias acadêmicas e páginas dinâmicas que exigem renderização JavaScript, limpando menus, anúncios e boilerplate antes da ingestão.
  - #### 5.2. Gatilhos de Execução (Sob Demanda vs. Agendamento por Decaimento)
- Gatilho Sob Demanda (On-Demand / Reactive Trigger):
- Acionado em tempo real pelo Grafo Vivo (Seção 10) ou pelo Gate de Pesquisa Complementar (Seção 16) quando: (a) um estudante cria ou consulta um tópico inédito sem cobertura suficiente no índice vetorial (cosine_similarity < threshold); (b) ocorre uma lacuna detectada durante a síntese de um módulo; ou (c) um nó acessado possui etiqueta de meia-vida expirada (stale-while-revalidate). Recebe prioridade alta na fila para minimizar a latência percebida.
- Gatilho Agendado por Decaimento Temporal (Scheduled Decay & Freshness Trigger):
- Acionado proativamente por um scheduler periódico (Cron / Temporal Worker) que varre o catálogo de nós ativos conforme as curvas de meia-vida da Subseção 4 (30–90 dias para alta volatilidade como Direito/Frameworks; 6–12 meses para volatilidade média; 24+ meses para temas perenes). Enfileira jobs de prioridade baixa/background em janelas de menor carga para verificar ETags, vigência normativa e retratações antes que o usuário encontre informação defasada.
  - #### 5.3. Pipeline Sequencial de Ponta a Ponta
  - Fluxo: Gatilho (Sob Demanda ou Decaimento) → 1. Coleta Bruta → 2. Filtragem & Tradução Técnica → 3. Ancoragem no Grafo Vivo → 4. Gatilho de Atualização de UI (Next.js/React)
- Estágio 1 — Coleta Bruta (Raw Ingestion & Checksum):
- O Orquestrador aciona o coletor especializado correspondente, executa a expansão multilíngue (en, de, fr, es, pt-BR), recupera o payload bruto (JSON de API, XML legislativo, PDF ou DOM limpo), calcula hash SHA-256 para evitar reprocessamento idêntico e persiste o snapshot bruto em armazenamento imutável com metadados de origem (source_url, fetched_at, http_status).
- Estágio 2 — Filtragem, Pontuação e Tradução Técnica (Triage, STS/PUS & Translation):
- O conteúdo bruto passa pelo crivo Whitelist-First, cálculo de STS e PUS, segmentação semântica (chunking estrutural por seção/conceito) e, para fontes estrangeiras, atravessa o Pipeline de Tradução Técnica em 5 Estágios (Terminology Guardrails → Glossário Disciplinar → Tradução Contextual → Dual-Term Tagging → Auditoria Vetorial cosine_similarity >= 0.92 + Citação Canônica).
- Estágio 3 — Ancoragem no Grafo Vivo (Graph Anchoring & pgvector Indexing):
- Os chunks aprovados geram Dual-Space Embeddings (PT-BR + idioma matriz) e são gravados transacionalmente no PostgreSQL + pgvector: realiza-se deduplicação semântica (similarity >= 0.90 para fusão de evidências em nós existentes ou criação de novos nós atômicos), materialização de arestas tipadas (fundamenta, aprofunda, corrige-viés-local, contrasta-corrente) e atualização dos metadados de frescor (last_verified_at, expires_at).
- Estágio 4 — Gatilho de Atualização de UI (Next.js / React Reactive Propagation):
- Concluída a transação no banco, o motor publica um evento de domínio (node.enriched ou graph.updated) via barramento em tempo real (Server-Sent Events — SSE ou WebSocket conectado ao backend/Next.js Route Handlers), invalidando o cache da query no cliente React (React Query / SWR + React Flow) para re-renderizar progressivamente os novos nós, citações, alertas de atualização normativa e cartões Human-in-the-Loop sem exigir recarregamento manual da página.
  - #### 5.4. Protocolo de Contingência (Falhas de Rede, Bloqueios e Erros de Tradução)
- Falhas de Rede, Timeouts e Indisponibilidade Temporária (5xx / DNS / Timeout):
- Execução de retentativas com *Exponential Backoff + Jitter* (ex.: 3 tentativas em intervalos crescentes) e padrão *Circuit Breaker* por domínio instável (abrindo o circuito após falhas consecutivas para evitar esgotamento de workers).
- Roteamento de Fallback de Fonte: Em caso de indisponibilidade persistente do domínio primário, o Orquestrador consulta espelhos institucionais cadastrados (ex.: DOI resolver, PubMed Central, cache institucional ou fonte alternativa Tier 1/2 equivalente). Se o gatilho for sob demanda, a UI exibe imediatamente a síntese parcial disponível sinalizando "Buscando fontes complementares em segundo plano" em vez de travar a tela.
- Bloqueios de Acesso, Rate Limit (429) e Paywalls (401 / 403):
- Respeito estrito a Retry-After, robots.txt e políticas de uso; diante de HTTP 429, o Orquestrador reduz dinamicamente a concorrência (adaptive throttling) para aquele host.
- Diante de paywalls fechados ou HTTP 403 sem acesso aberto, o coletor nunca tenta burlar autenticação ou proteções; extrai apenas metadados públicos legítimos (título, resumo/abstract, DOI, autores) e redireciona a busca para repositórios Open Access (OpenAlex, Unpaywall, SciELO, arXiv) ou fontes abertas Tier 1/2 equivalentes.
- Erros de Tradução, Baixa Fidelidade Semântica ou Corrupção de Sintaxe:
- Reprovação no Gate Vetorial (cosine_similarity < 0.92) ou Quebra de Tokens Blindados: Se a auditoria detectar perda de nuance conceitual, alteração de fórmulas LaTeX/código ou falha no Dual-Term Tagging, o pipeline aciona automaticamente até 2 passes de re-tradução corretiva com janela de contexto ampliada e restrições léxicas estritas.
- Quarentena Segura e Preservação do Texto Matriz: Persistindo a falha na auditoria semântica, o trecho traduzido é bloqueado da ingestão automática e marcado com translation_status = QUARANTINED_REVIEW, mantendo disponível apenas a referência bibliográfica e o excerto original auditável no idioma matriz para não injetar alucinações ou distorções conceituais no Grafo Vivo.
---
  - Para conectar a governança de fontes ao runtime da aplicação, o Motor de Mineração opera como um pipeline orientado a eventos e filas assíncronas, detalhado nos quatro eixos operacionais abaixo:
  - #### 5.1. Arquitetura de Execução Híbrida (Orquestrador Central + Coletores Especializados)
- Orquestrador Central (Mining Orchestrator — Control Plane):
- Serviço coordenador responsável por gerenciar a fila de tarefas (Job Queue com prioridades diferenciadas para requisições síncronas/sob demanda vs. revalidações em lote), aplicar limites de taxa (Rate Limiting e Politeness Delay por domínio), controlar cotas de tokens/API, gerenciar leases de execução com heartbeat e despachar payloads normalizados para os coletores adequados.
- Scripts e Workers de Coleta Especializados por Domínio/Ferramenta (Domain-Specific Collectors — Data Plane):
- Coletor Acadêmico e Bibliográfico (Academic API Worker): Integra-se via APIs estruturadas (OpenAlex, Semantic Scholar, Crossref, PubMed/NCBI, arXiv) para extração direta de metadados, resumos, cadeias de citação, DOIs e PDFs abertos sem scraping HTML desnecessário.
- Coletor Legislativo e Normativo (Gov/Legal Scraper & Parser): Especializado em portais oficiais (Planalto, LexML, STF/STJ, diários oficiais, W3C, IETF/RFCs), com parsers determinísticos que isolam artigos, incisos, parágrafos, datas de vigência e histórico de revogações.
- Coletor Web Técnico e Documentacional (Headless/Playwright & Markdown Extractor): Utiliza Playwright (alinhado à stack da Seção 3) e extratores semânticos (Readability / Trafilatura) para documentação oficial (MDN, Python, React, PostgreSQL), enciclopédias acadêmicas e páginas dinâmicas que exigem renderização JavaScript, limpando menus, anúncios e boilerplate antes da ingestão.
  - #### 5.2. Gatilhos de Execução (Sob Demanda vs. Agendamento por Decaimento)
- Gatilho Sob Demanda (On-Demand / Reactive Trigger):
- Acionado em tempo real pelo Grafo Vivo (Seção 10) ou pelo Gate de Pesquisa Complementar (Seção 16) quando: (a) um estudante cria ou consulta um tópico inédito sem cobertura suficiente no índice vetorial (cosine_similarity < threshold); (b) ocorre uma lacuna detectada durante a síntese de um módulo; ou (c) um nó acessado possui etiqueta de meia-vida expirada (stale-while-revalidate). Recebe prioridade alta na fila para minimizar a latência percebida.
- Gatilho Agendado por Decaimento Temporal (Scheduled Decay & Freshness Trigger):
- Acionado proativamente por um scheduler periódico (Cron / Temporal Worker) que varre o catálogo de nós ativos conforme as curvas de meia-vida da Subseção 4 (30–90 dias para alta volatilidade como Direito/Frameworks; 6–12 meses para volatilidade média; 24+ meses para temas perenes). Enfileira jobs de prioridade baixa/background em janelas de menor carga para verificar ETags, vigência normativa e retratações antes que o usuário encontre informação defasada.
  - #### 5.3. Pipeline Sequencial de Ponta a Ponta
  - flowchart LR
  - A[Gatilho: Sob Demanda ou Decaimento] --> B[1. Coleta Bruta]
  - B --> C[2. Filtragem & Tradução Técnica]
  - C --> D[3. Ancoragem no Grafo Vivo]
  - D --> E[4. Gatilho de Atualização de UI]
  - `
1. **Estágio 1 — Coleta Bruta (*Raw Ingestion & Checksum*):**
- O Orquestrador aciona o coletor especializado correspondente, executa a expansão multilíngue (en, de, fr, es, pt-BR), recupera o payload bruto (JSON de API, XML legislativo, PDF ou DOM limpo), calcula hash SHA-256 para evitar reprocessamento idêntico e persiste o snapshot bruto em armazenamento imutável com metadados de origem (source_url, fetched_at, http_status).
2. **Estágio 2 — Filtragem, Pontuação e Tradução Técnica (*Triage, STS/PUS & Translation*):**
- O conteúdo bruto passa pelo crivo *Whitelist-First*, cálculo de **STS** e **PUS**, segmentação semântica (*chunking* estrutural por seção/conceito) e, para fontes estrangeiras, atravessa o **Pipeline de Tradução Técnica em 5 Estágios** (*Terminology Guardrails* → Glossário Disciplinar → Tradução Contextual → *Dual-Term Tagging* → Auditoria Vetorial cosine_similarity >= 0.92 + Citação Canônica).
3. **Estágio 3 — Ancoragem no Grafo Vivo (*Graph Anchoring & pgvector Indexing*):**
- Os *chunks* aprovados geram *Dual-Space Embeddings* (PT-BR + idioma matriz) e são gravados transacionalmente no **PostgreSQL + pgvector**: realiza-se deduplicação semântica (similarity >= 0.90 para fusão de evidências em nós existentes ou criação de novos nós atômicos), materialização de arestas tipadas (fundamenta, aprofunda, corrige-viés-local, contrasta-corrente) e atualização dos metadados de frescor (last_verified_at, expires_at).
4. **Estágio 4 — Gatilho de Atualização de UI (*Next.js / React Reactive Propagation*):**
- Concluída a transação no banco, o motor publica um evento de domínio (node.enriched ou graph.updated) via barramento em tempo real (*Server-Sent Events — SSE* ou *WebSocket* conectado ao backend/Next.js Route Handlers), invalidando o cache da query no cliente React (*React Query / SWR* + **React Flow**) para re-renderizar progressivamente os novos nós, citações, alertas de atualização normativa e cartões *Human-in-the-Loop* sem exigir recarregamento manual da página.
  - #### 5.4. Protocolo de Contingência (Falhas de Rede, Bloqueios e Erros de Tradução)
- **Falhas de Rede, Timeouts e Indisponibilidade Temporária (5xx / DNS / Timeout):**
- Execução de **retentativas com *Exponential Backoff + Jitter*** (ex.: 3 tentativas em intervalos crescentes) e padrão ***Circuit Breaker*** por domínio instável (abrindo o circuito após falhas consecutivas para evitar esgotamento de workers).
- **Roteamento de Fallback de Fonte:** Em caso de indisponibilidade persistente do domínio primário, o Orquestrador consulta espelhos institucionais cadastrados (ex.: DOI resolver, PubMed Central, cache institucional ou fonte alternativa **Tier 1/2** equivalente). Se o gatilho for sob demanda, a UI exibe imediatamente a síntese parcial disponível sinalizando *"Buscando fontes complementares em segundo plano"* em vez de travar a tela.
- **Bloqueios de Acesso, Rate Limit (429) e Paywalls (401 / 403):**
- Respeito estrito a Retry-After, robots.txt e políticas de uso; diante de HTTP 429, o Orquestrador reduz dinamicamente a concorrência (*adaptive throttling*) para aquele host.
- Diante de *paywalls* fechados ou HTTP 403 sem acesso aberto, o coletor **nunca tenta burlar autenticação ou proteções**; extrai apenas metadados públicos legítimos (título, resumo/abstract, DOI, autores) e redireciona a busca para repositórios *Open Access* (OpenAlex, Unpaywall, SciELO, arXiv) ou fontes abertas **Tier 1/2** equivalentes.
- **Erros de Tradução, Baixa Fidelidade Semântica ou Corrupção de Sintaxe:**
- **Reprovação no Gate Vetorial (cosine_similarity < 0.92) ou Quebra de Tokens Blindados:** Se a auditoria detectar perda de nuance conceitual, alteração de fórmulas LaTeX/código ou falha no *Dual-Term Tagging*, o pipeline aciona automaticamente até **2 passes de re-tradução corretiva** com janela de contexto ampliada e restrições léxicas estritas.
- **Quarentena Segura e Preservação do Texto Matriz:** Persistindo a falha na auditoria semântica, o trecho traduzido é bloqueado da ingestão automática e marcado com translation_status = QUARANTINED_REVIEW`, mantendo disponível apenas a referência bibliográfica e o excerto original auditável no idioma matriz para não injetar alucinações ou distorções conceituais no Grafo Vivo.
