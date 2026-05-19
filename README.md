Link NotebookLM: https://notebooklm.google.com/notebook/40533012-ff51-4faa-85b1-82a731c8c8d6/preview

# 🧠 Caderno Temático: Entendendo a Fibromialgia com AI (NotebookLM)

Este repositório contém o projeto prático desenvolvido para o desafio da DIO, focando no uso da Inteligência Artificial (NotebookLM do Google) como ferramenta de aprendizagem ativa e organização do conhecimento.

---

## 🎯 1. Contexto e Objetivos

**Tema Escolhido:** Fibromialgia.
**Contexto:** A fibromialgia é uma síndrome clínica que se manifesta com dor no corpo todo, principalmente na musculatura, acompanhada de sintomas de fadiga e alterações no sono, memória e humor. Por ser uma condição complexa e muitas vezes invisibilizada, escolhi este tema para aplicar técnicas de sumarização e extração de dados via IA.

**Objetivos de Estudo:**
* Compreender a definição clínica, os sintomas e os critérios diagnósticos da fibromialgia.
* Mapear as opções de tratamentos (farmacológicos e não farmacológicos).
* Utilizar o NotebookLM para extrair informações precisas de fontes confiáveis, evitando alucinações da IA.
* Desenvolver habilidades em Engenharia de Prompts documentando a evolução das requisições ("cicatrizes").

---

## 📚 2. Curadoria de Fontes

Para garantir que a IA gerasse respostas baseadas em evidências médicas sólidas, os seguintes documentos (abertos) foram selecionados e carregados no NotebookLM:

1. **Cartilha sobre Fibromialgia - Sociedade Brasileira de Reumatologia (SBR)**
   * *Descrição:* Documento oficial voltado para pacientes, explicando a doença de forma acessível.
   * *Link:* Fibromialgia - Sociedade Brasileira de Reumatologia 
2. **Artigo: "Diretrizes para o Tratamento da Fibromialgia" (Scielo/Revista Brasileira de Reumatologia)**
   * *Descrição:* Artigo científico detalhando abordagens terapêuticas baseadas em evidências.
   * *Link:*Brasil - Consenso brasileiro do tratamento da fibromialgia Consenso brasileiro do tratamento da fibromialgia 
3. **Manual MSD (Versão Saúde para a Família) - Fibromialgia**
   * *Descrição:* Visão geral sobre fisiopatologia, diagnóstico e prognóstico.
   * *Link:* Fibromialgia - Distúrbios ósseos, articulares e musculares - Manual MSD Versão Saúde para a Família 
4. **Caderno de Atenção Básica - Ministério da Saúde**
   * *Descrição:* Como o sistema público de saúde aborda pacientes com dores crônicas.
   * *Link:*Cadernos de Atenção Básica, n.28, v.I : Acolhimento à demanda espontânea 

---

## 🛠️ 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Nesta etapa, documento o processo de tentativa e erro para extrair as melhores respostas da IA. 

### Tentativa 1: O Prompt Genérico
> **Prompt:** "O que é fibromialgia e como tratar?"
* **Resultado:** A IA deu uma resposta muito superficial, parecida com uma pesquisa básica do Google, sem citar especificamente os autores dos documentos carregados.
* **Cicatriz/Dificuldade:** Percebi que precisava forçar a IA a olhar *apenas* para as fontes carregadas e a estruturar a resposta.

### Tentativa 2: Especificando a Fonte e o Formato
> **Prompt:** "Com base na Cartilha da SBR e no artigo do Scielo carregados, liste os 5 principais sintomas da fibromialgia em formato de bullet points."
* **Resultado:** Muito melhor. A IA extraiu os sintomas corretamente, mas ainda misturou conceitos de diagnóstico com tratamento.

### Tentativa 3: O Prompt "Nota 10" (Aprimorado)
> **Prompt:** "Atue como um reumatologista professor. Com base estritamente nos documentos fornecidos neste caderno, crie um resumo estruturado sobre a fibromialgia contendo: 1) Definição clínica, 2) Critérios de diagnóstico atuais, e 3) Crie uma tabela comparando tratamentos farmacológicos e não farmacológicos. Ao final, cite o documento de onde a informação foi retirada."
* **Resultado:** Excelente! A IA criou a tabela perfeitamente, evitou alucinações e referenciou os PDFs específicos que eu havia subido no NotebookLM.

---

## 📖 4. Miniguia de Estudo (Entrega Final)

### 📌 Resumo Estruturado
* **O que é:** A fibromialgia é uma síndrome de dor crônica generalizada, de etiologia ainda desconhecida, caracterizada por uma alteração no processamento da dor pelo sistema nervoso central.
* **Sintomas Principais:** Dor musculoesquelética difusa, fadiga extrema, distúrbios do sono (sono não reparador), névoa mental ("fibrofog") e rigidez matinal.
* **Diagnóstico:** É eminentemente clínico. Diferente do passado (onde se usava apenas a contagem de "tender points"), hoje o diagnóstico avalia o Índice de Dor Generalizada (WPI) e a Escala de Gravidade dos Sintomas (SS). Não há exames de laboratório ou imagem que confirmem a doença; eles servem para descartar outras condições.
* **Tratamento:** Exige uma abordagem multidisciplinar. O pilar do tratamento não farmacológico são os exercícios físicos aeróbicos. O tratamento farmacológico atua na regulação dos neurotransmissores da dor (antidepressivos, neuromoduladores, analgésicos).

### 📓 Glossário
| Termo | Definição |
|-------|-----------|
| **Dor Crônica** | Dor que persiste ou recorre por mais de 3 meses. |
| **Tender Points** | Pontos dolorosos específicos no corpo, outrora muito usados para o diagnóstico da fibromialgia. |
| **Fibrofog** | Termo em inglês usado para descrever o declínio cognitivo leve, como problemas de memória e concentração, comum na fibromialgia. |
| **Abordagem Multidisciplinar** | Tratamento que envolve múltiplos profissionais de saúde (reumatologista, fisioterapeuta, psicólogo, etc.). |
| **Sono Não Reparador** | Quando o paciente dorme várias horas, mas acorda sentindo que não descansou. |

### 🔄 Prompts Reutilizáveis para Revisão
Para futuras revisões no NotebookLM utilizando as mesmas fontes, utilize os seguintes prompts:

1. > "Gere um quiz de 5 perguntas de múltipla escolha sobre os critérios de diagnóstico da fibromialgia com base nos documentos carregados, fornecendo o gabarito ao final."
2. > "Faça um resumo de 1 parágrafo explicando a importância do exercício físico aeróbico no tratamento da fibromialgia, citando a fonte."
3. > "Quais são os mitos mais comuns sobre a fibromialgia que são desmentidos pelas fontes fornecidas neste caderno?"


