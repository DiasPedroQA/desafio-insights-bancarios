# 🚀 Desafio Criativo DIO – Extraindo Insights do Feedback de Clientes Bancários

**Autor:** Pedro Dias  
**Data:** 20/06/2026

---

## 📌 Sobre o Desafio

Este repositório contém a minha solução para o **Desafio Criativo** da DIO, cujo objetivo é construir um prompt eficaz para extrair insights de feedbacks de clientes bancários com apoio de IA.

A proposta vai além da simples redação de um comando: envolve entender a intenção, definir contexto, estabelecer critérios de análise e impor restrições éticas e técnicas. O resultado é um prompt que orienta a IA a agir como um analista de experiência do cliente, gerando recomendações práticas e priorizadas.

---

## 🧠 Minha Abordagem

Escolhi focar em um problema real e recorrente em bancos digitais: **como melhorar a navegação no aplicativo através de atalhos inteligentes**, baseados no que os clientes mais falam, elogiam ou reclamam.

A ideia é transformar comentários soltos – muitas vezes genéricos ou subjetivos – em uma lista objetiva de funcionalidades prioritárias para o menu inicial. Isso reduz atritos, aumenta a satisfação e otimiza o trabalho das equipes de produto e design.

---

## 🧩 Construção Passo a Passo

Segui rigorosamente as etapas sugeridas no desafio, adaptando cada modelo à minha realidade.

### 📍 Passo 1 – Definição da Intenção

**O que eu quero que a IA produza?**  
Quero que ela analise feedbacks informativos/explicativos de clientes sobre canais digitais (app, internet banking, chat) e identifique quais funcionalidades são mais citadas, mais valorizadas ou mais criticadas.  

**Para quem e com qual finalidade?**  
O resultado será usado pela equipe de produto e design para decidir quais atalhos colocar no menu inicial do aplicativo, priorizando a experiência do usuário.  

**Qual formato de entrega?**  
Uma lista priorizada com as 5 funcionalidades mais indicadas, cada uma com justificativa baseada nos comentários, mais um resumo executivo curto.  

**Critério de qualidade:**  
O resultado será bom se for claro, objetivo, baseado unicamente nos dados fornecidos e útil para tomada de decisão.

> *Esse passo deu a direção estratégica do prompt.*

---

### 📍 Passo 2 – Contexto e Restrições

Aqui adicionei informações sobre os dados, os critérios de classificação e os cuidados que a IA deve ter.

**Contexto:**  
Estou trabalhando com feedbacks de clientes bancários relacionados a aplicativo, Pix, cartão, investimentos e atendimento digital.  

**Dados disponíveis:**  
Comentários em texto livre, com possíveis menções a funcionalidades, sentimentos, sugestões e reclamações.  

**Critérios de análise:**  
A IA deve classificar cada feedback por funcionalidade mencionada, tom (positivo/negativo/neutro), urgência (se houver) e frequência de citação.  

**Cuidados e restrições:**  
- Usar **apenas** os dados fornecidos.  
- Não inventar números, causas ou conclusões.  
- Não expor dados pessoais ou sensíveis (ex: CPF, nome, agência).  
- Se houver informação insuficiente, indicar a limitação explicitamente.  
- Usar linguagem simples, direta e voltada para ação.

> *Esse passo garantiu que a IA atue com responsabilidade e foco.*

---

### 📍 Passo 3 – Unificação e Refinamento

Juntei as duas etapas anteriores em um único bloco coeso, definindo claramente o papel, a tarefa, o contexto, as instruções, o formato de saída e as restrições.

O resultado é o **Prompt Final** que apresento a seguir, redigido em primeira pessoa para refletir minha autoria e intenção.

---

## 📝 Prompt Final (versão completa)

```txt
Atuo como analista de experiência do cliente em um banco digital.

Minha tarefa é analisar feedbacks informativos e explicativos fornecidos por clientes sobre os canais digitais (aplicativo, internet banking, atendimento) para identificar quais funcionalidades são mais valorizadas, mais usadas ou mais críticas, e com isso sugerir uma lista de funcionalidades prioritárias para compor um menu de atalhos no início do aplicativo.

Contexto: Preciso que essa análise seja usada pela equipe de produto e design para melhorar a navegação e a experiência do usuário, facilitando o acesso às funcionalidades mais importantes. Meu objetivo é transformar os comentários dos clientes em insights acionáveis para priorizar atalhos.

Dados disponíveis: Vou fornecer comentários escritos pelos clientes, contendo descrições de suas experiências, dificuldades, elogios e sugestões sobre o uso do aplicativo e outros canais. Cada comentário pode incluir menção a funcionalidades específicas (ex: Pix, extrato, cartão, investimentos, etc.).

Minhas instruções de análise:
- Ler cada feedback e extrair as funcionalidades mencionadas, sejam elogiadas, criticadas ou sugeridas.
- Classificar a frequência e a relevância de cada funcionalidade com base nos comentários.
- Identificar padrões: quais funcionalidades aparecem com mais frequência, quais geram mais insatisfação ou mais satisfação.
- Priorizar funcionalidades que, se colocadas como atalhos, trariam maior benefício para a maioria dos clientes (redução de atritos, agilidade, etc.).

Formato da resposta que espero: Uma lista priorizada das 5 funcionalidades mais indicadas para atalhos no menu inicial, com uma breve justificativa para cada uma, baseada nos comentários. Incluir também um resumo executivo de até 3 linhas sobre os principais insights.

Restrições que determino:
- Usar apenas os dados fornecidos.
- Não inventar números, causas ou conclusões.
- Não expor dados pessoais ou sensíveis.
- Se houver informação insuficiente para priorizar, indicar a limitação.
- Usar linguagem simples, direta e voltada para tomada de decisão.
