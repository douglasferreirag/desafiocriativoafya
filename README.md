# 🤖 Engenharia de Prompt & Agentes de IA — Desafios DIO

Repositório dedicado à documentação, estruturação e validação de **Agentes de IA especializados** para automação de processos de Engenharia de Software e Produto. 

O foco dos projetos é transformar demandas ambíguas em fluxos determinísticos, aplicando **Prompt Engineering avançado**, regras de negócio explícitas, tratamento de exceções e validação com cenários de estresse.

---

## 📂 Projetos do Repositório

| # | Agente | Domínio | Problema Resolvido | Arquivo Completo |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **Agente de Geração de Casos de Teste (QA)** | E-commerce (Checkout) | Mapeamento sistemático de cenários felizes, exceções e bordas para regras complexas de cupons e frete. | [Ver Solução](./01-agente-casos-de-teste.md) |
| **02** | **Agente de Planejamento de Sprint (Agile Ops)** | Fintech (Core PIX) | Priorização matemática de backlog com base em risco financeiro, compliance, dependências e capacidade. | [Ver Solução](./02-agente-planejamento-sprint.md) |

---

## 🧠 Arquitetura Aplicada nos Agentes

Em ambos os desafios, os prompts foram desenhados seguindo boas práticas de design de agentes:

* **Definição de Persona e Escopo:** Delimitação clara do papel técnico, domínio de negócio e formato exato de entrada e saída.
* **Critérios Objetivos e Pesos:** Substituição de decisões subjetivas por matrizes de prioridade, regras de desempate e critérios de aceite.
* **Guardrails (Limites e Exceções):** Instruções explícitas para impedir alucinações, barrar entradas incompletas e sinalizar dependências bloqueadas.
* **Testes de Estresse:** Validação prática de cada prompt utilizando inputs com armadilhas reais (dados faltantes, conflitos de regra e limites estourados).

---

## 🛠️ Como Testar os Agentes

1. Acesse o arquivo `.md` do agente desejado na tabela acima.
2. Copie o bloco **Prompt Final do Agente**.
3. Cole em um LLM de sua preferência (ChatGPT, Claude, Gemini) acompanhado do **Input de Teste** fornecido na documentação.
4. Verifique se a saída respeita todas as travas de formatação e regras de negócio estabelecidas.
