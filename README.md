# 📘 NotebookLM — Apache Kafka: Fundamentos e Arquitetura de Event Streaming

## 🧠 Contexto e Objetivos

Apache Kafka é uma plataforma distribuída de **event streaming** amplamente utilizada para construção de sistemas escaláveis, resilientes e orientados a eventos. É uma tecnologia essencial em arquiteturas modernas, como **microservices**, **data pipelines** e **stream processing**.

Este projeto utiliza o **NotebookLM** como ferramenta de apoio para estudo, análise e consolidação dos principais conceitos do Apache Kafka, combinando curadoria de fontes, experimentação com prompts e geração de um miniguia prático de estudo.

### 🎯 Objetivos de Estudo
- Compreender os fundamentos do Apache Kafka e sua proposta;
- Estudar a arquitetura interna (brokers, tópicos, partições, producer e consumer);
- Explorar casos de uso reais e boas práticas;
- Testar estratégias de prompts no NotebookLM para estudo de conteúdo técnico;
- Consolidar o aprendizado em um guia reutilizável.

---

## 📚 Curadoria de Fontes

As seguintes fontes abertas (artigos e PDFs) foram selecionadas e carregadas no **NotebookLM**:

1. 📄 **Apache Kafka Documentation (Official)**  
   https://kafka.apache.org/documentation/

2. 📄 **Confluent — Apache Kafka Fundamentals**  
   https://docs.confluent.io/platform/current/kafka/introduction.html

3. 📄 **Designing Event-Driven Systems (Ben Stopford – PDF)**  
   https://www.confluent.io/resources/designing-event-driven-systems/

4. 📄 **Kafka: The Definitive Guide (Preview Chapters)**  
   https://www.oreilly.com/library/view/kafka-the-definitive/9781492043072/

---

## 🧪 Engenharia de Prompts e Cicatrizes (Testes e Aprendizados)

Nesta etapa, foram realizados testes de prompts no NotebookLM para extrair conhecimento técnico, identificar limitações e refinar perguntas.

### 🔹 Prompt 1 — Conceito Geral
**Prompt:**  
> “Explique o que é Apache Kafka e qual problema ele resolve.”

✅ **Resultado:**  
Resposta clara, com foco em mensageria distribuída e event streaming.

⚠️ **Limitação:**  
Pouco detalhamento técnico da arquitetura.

📌 **Aprendizado:**  
Prompts introdutórios são bons para visão geral, mas insuficientes para estudo aprofundado.

---

### 🔹 Prompt 2 — Arquitetura
**Prompt:**  
> “Explique a arquitetura do Apache Kafka, detalhando brokers, tópicos, partições, producers e consumers.”

✅ **Resultado:**  
Resposta bem estruturada, baseada diretamente na documentação oficial.

📚 **Referências utilizadas pelo NotebookLM:**  
- Apache Kafka Documentation  
- Confluent Kafka Fundamentals

---

### 🔹 Prompt 3 — Casos de Uso
**Prompt:**  
> “Quais são os principais casos de uso do Apache Kafka em arquiteturas modernas?”

✅ **Resultado:**  
Listagem clara: event-driven architecture, data integration, log aggregation.

⚠️ **Dificuldade Encontrada:**  
Respostas muito conceituais.

🔧 **Ajuste do Prompt:**  
> “Explique cada caso de uso do Apache Kafka com um exemplo prático.”

✅ **Resultado Final:**  
Respostas aplicáveis a cenários reais de mercado.

🩹 **Cicatriz Aprendida:**  
Prompts técnicos precisam **pedir explicitamente exemplos** para evitar respostas abstratas.

---

### 🔹 Prompt 4 — Problemas e Limitações
**Prompt:**  
> “Quais são os principais desafios e limitações do Apache Kafka?”

✅ **Resultado:**  
Abordou complexidade operacional, tuning e curva de aprendizado.

📌 **Observação Importante:**  
O NotebookLM responde melhor quando o prompt limita o escopo (operacional, arquitetural ou de uso).

---

## ✅ Miniguia de Estudo

### 📌 Resumo Estruturado — Apache Kafka

Apache Kafka é uma plataforma distribuída para **processamento de fluxos de eventos em alta escala**, permitindo publicar, armazenar, processar e consumir dados de forma durável e resiliente.

**Componentes principais:**
- **Broker:** Servidor Kafka responsável por armazenar e distribuir os eventos;
- **Topic:** Canal lógico onde os eventos são publicados;
- **Partition:** Subdivisão de um tópico que garante paralelismo e escalabilidade;
- **Producer:** Aplicação responsável por enviar eventos ao Kafka;
- **Consumer:** Aplicação que consome eventos de um ou mais tópicos;
- **Consumer Group:** Conjunto de consumers que compartilham a leitura das partições.

---

### 📘 Glossário de Conceitos

- **Event Streaming:** Processamento contínuo de eventos em tempo real;
- **Offset:** Posição do evento lido dentro de uma partição;
- **Replication Factor:** Número de cópias de uma partição;
- **Leader / Follower:** Funções das réplicas dentro de uma partição;
- **Exactly-once Semantics:** Garantia de processamento único de mensagens.

---

### ♻️ Prompts Reutilizáveis para Revisão de Kafka

- **Revisão Conceitual:**  
  > “Explique o conceito de [componente do Kafka] de forma simples e técnica.”

- **Arquitetura:**  
  > “Como funciona a comunicação entre producers, brokers e consumers no Kafka?”

- **Casos Práticos:**  
  > “Dê um exemplo real de uso do Apache Kafka em sistemas distribuídos.”

- **Boas Práticas:**  
  > “Quais são as melhores práticas para configurar tópicos e partições no Kafka?”

- **Troubleshooting:**  
  > “Quais problemas comuns ocorrem em clusters Kafka e como resolvê-los?”
