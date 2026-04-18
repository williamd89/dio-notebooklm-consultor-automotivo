# 🚗 DIO | NotebookLM - Consultor Automotivo com IA

## 📌 Contexto

A escolha de um veículo envolve múltiplos fatores como custo, consumo, desempenho, espaço interno e preferências pessoais. Muitas decisões são tomadas com base em percepções superficiais ou influência externa, sem uma análise estruturada.

Este projeto utiliza o **NotebookLM** como ferramenta de aprendizagem ativa para construção de um **agente consultor automotivo**, capaz de interpretar o perfil do usuário e recomendar veículos de forma personalizada e fundamentada em dados.

---

## 🎯 Objetivo

Desenvolver um caderno temático com apoio de Inteligência Artificial para:

* Estruturar o processo de decisão na escolha de veículos
* Aplicar conceitos de engenharia de prompts
* Organizar conhecimento a partir de múltiplas fontes
* Criar um modelo de recomendação baseado no perfil do usuário

---

## 📚 Curadoria de Fontes

As fontes foram selecionadas com base em **confiabilidade, acessibilidade e relevância para o mercado automotivo brasileiro**.

1. https://quatrorodas.abril.com.br/
   → Avaliações especializadas e testes práticos

2. https://autoesporte.globo.com/
   → Notícias, comparativos e tendências do setor

3. https://www.mobiauto.com.br/
   → Análises de mercado e comparações

4. https://www.gov.br/inmetro/pt-br/assuntos/avaliacao-da-conformidade/programa-brasileiro-de-etiquetagem/pbe-veicular
   → Dados oficiais de consumo energético (Inmetro)

5. https://veiculos.fipe.org.br/
   → Referência oficial de preços de veículos no Brasil (FIPE)

6. Vrum – https://www.vrum.com.br/
   → Conteúdo editorial com avaliações, comparativos e opiniões especializadas

7. Carros na Web – https://www.carrosnaweb.com.br/
   → Base de dados técnicos detalhados de veículos

📌 Observação:
As fontes 6 e 7 foram utilizadas como **apoio complementar**, sendo consideradas com senso crítico devido a possíveis limitações de atualização ou acesso.

---

## 🚗 Montadoras (Referência Oficial)

Os sites oficiais das montadoras foram utilizados como fonte complementar para validação de informações técnicas, versões e tecnologias:

* https://www.chevrolet.com.br/
* https://www.vw.com.br/
* https://www.fiat.com.br/
* https://www.toyota.com.br/
* https://www.honda.com.br/automoveis
* https://www.hyundai.com/br/pt
* https://www.jeep.com.br/
* https://www.renault.com.br/
* https://www.nissan.com.br/
* https://www.peugeot.com.br/

---

## 🤖 Uso do NotebookLM

O NotebookLM foi utilizado como ferramenta central para:

* Organização e análise das fontes
* Geração de insights com base em dados reais
* Testes iterativos de prompts
* Consolidação do conhecimento em formato estruturado

As respostas foram analisadas criticamente e refinadas para aplicação prática.

---

## 🧪 Engenharia de Prompts e Aprendizados

### 🔹 Prompt 1 – Coleta de perfil

"Você é um consultor automotivo. Faça perguntas para entender o perfil do usuário antes de recomendar um carro."

📌 Problema: perguntas genéricas
✅ Ajuste: perguntas objetivas (orçamento, uso, preferências)

---

### 🔹 Prompt 2 – Recomendação

"Com base nas respostas, recomende 3 carros ideais."

📌 Problema: respostas superficiais
✅ Ajuste: exigir justificativa técnica + prós e contras

---

### 🔹 Prompt 3 – Análise crítica

"Explique por que cada carro pode NÃO ser ideal."

💡 Insight: melhora a qualidade e reduz vieses

---

### 🔹 Prompt 4 – Simulação de custo

"Estime custo mensal de uso."

📌 Dificuldade: valores imprecisos
✅ Solução: trabalhar com médias e deixar claro que são estimativas

---

## 📘 Miniguia de Estudo

### 🚗 Como escolher um carro de forma inteligente

A decisão pode ser estruturada em 5 pilares:

1. Uso (cidade, estrada, família)
2. Orçamento (compra + manutenção)
3. Consumo
4. Confiabilidade
5. Preferências pessoais

A IA atua organizando e cruzando essas variáveis.

---

### 📖 Glossário

* Motor aspirado: sem turbina, mais simples
* Motor turbo: mais desempenho e eficiência
* Câmbio CVT: foco em conforto e economia
* Torque: força do motor
* Consumo real: uso cotidiano
* Desvalorização: perda de valor ao longo do tempo

---

### 🔁 Prompts Reutilizáveis

"Você é um consultor automotivo no Brasil.

1. Faça perguntas para entender o usuário
2. Analise o perfil
3. Recomende até 3 carros
4. Apresente prós, contras e custo-benefício
5. Finalize com a melhor recomendação"

---

## 📊 Comparativo de Veículos (Exemplo)

Os dados apresentados são estimativas baseadas em médias de mercado e podem variar conforme versão e condições de uso.

| Modelo              | Tipo  | Motor         | Consumo (km/l) | Pontos Fortes                                            | Pontos de Atenção         |
| ------------------- | ----- | ------------- | -------------- | -------------------------------------------------------- | ------------------------- |
| Chevrolet Onix Plus | Sedan | 1.0 turbo     | 12–16          | Excelente consumo, custo-benefício, manutenção acessível | Acabamento simples        |
| Nissan Kicks        | SUV   | 1.6 aspirado  | 11–14          | Conforto, posição de dirigir, economia                   | Desempenho limitado       |
| Toyota Corolla      | Sedan | 2.0 / híbrido | 10–18          | Confiabilidade, conforto, revenda forte                  | Preço e seguro mais altos |

---

## 🧠 Fluxo do Agente Consultor

Usuário → responde perguntas
↓
Perfil definido
↓
Critérios técnicos
↓
Filtragem de veículos
↓
Comparação
↓
Recomendação final

Este fluxo transforma preferências subjetivas em decisão estruturada.

---

## 🔍 Exemplo de Aplicação

Perfil:

* Orçamento: até R$ 150.000
* Uso: familiar (urbano + viagens ocasionais)
* Prioridade: conforto, economia e espaço interno
* Preferência implícita: veículos com bom porta-malas
* Abertura para: veículos seminovos

Recomendação:

* Chevrolet Onix Plus → Excelente consumo, custo-benefício, manutenção acessível
* Nissan Kicks → Confiabilidade, conforto, revenda
* Toyota Corolla → Confiabilidade, conforto, revenda 

## 📸 Demonstração Prática no NotebookLM

O exemplo abaixo demonstram a aplicação real do agente, incluindo coleta de perfil, análise e recomendação personalizada de veículos.
![Interação](./images/exemploInteracao.png)
---

## 🔍 Diferencial em relação a portais automotivos

Portais como Vrum oferecem conteúdo informativo (avaliações, notícias e comparativos), porém não realizam recomendações personalizadas.

Este projeto se diferencia por:

* Coleta ativa de informações do usuário
* Personalização das recomendações
* Análise baseada em critérios técnicos
* Apoio à decisão

---

## 🧠 Aplicação Prática

O agente desenvolvido é capaz de:

* Interpretar necessidades do usuário
* Traduzir preferências em critérios técnicos
* Gerar recomendações personalizadas
* Apoiar decisões com base em dados

---

## 🚀 Aprendizados

* A qualidade da IA depende do prompt
* Iteração é essencial
* Contexto melhora resultados
* IA é apoio à decisão

---

## 📎 Entrega

Projeto desenvolvido como parte do desafio da DIO utilizando o NotebookLM para organização do conhecimento e aplicação de IA.
