# Planejamento — integração do classificador, agente e teste adversarial

**Projeto de Bloco - Análise e Segurança de Agentes de IA | TP4**

Este documento registra o que foi decidido e entregue no **TP4** — a **fase preditiva** (classificador de
intenções integrado à API), o **agente autônomo** e o **teste adversarial (pentest parcial)** contra a API de
outro grupo — e planeja os próximos passos para o **TP5**. Dá continuidade ao planejamento do TP3 (repositório
`infnet26-alberto-johanna-samuel-uendel/tp03`), onde o modelo candidato e o alvo foram definidos.

O problema de classificação, formalizado desde o TP3 ([eda_tp4.ipynb](../eda/eda_tp4.ipynb)):

> **Dado o texto de uma mensagem de atendimento ao cliente, qual é a intenção do usuário?**

| Elemento   | Definição                                                                                                   |
| ---------- | ----------------------------------------------------------------------------------------------------------- |
| Entrada X  | `Ticket Description` - texto livre da mensagem do cliente (em inglês)                                        |
| Alvo y     | `Ticket Type` - 5 classes: `Billing inquiry`, `Cancellation request`, `Product inquiry`, `Refund request`, `Technical issue` |
| Tipo       | Classificação supervisionada **multiclasse**                                                                 |

---

## 1. Fase preditiva — classificador integrado (TP4)

- **Pipeline:** `TF-IDF` + `LogisticRegression` (multinomial, L2), comparado com a baseline
  `DummyClassifier(most_frequent)`. Treino/teste estratificado 80/20.
- **Busca de hiperparâmetros:** `GridSearchCV` com `StratifiedKFold`, otimizando F1, documentada no notebook.
- **Avaliação:** matriz de confusão, precisão/recall/F1 por classe e ROC-AUC, sempre contra a baseline.
- **Serialização:** o pipeline é salvo com `joblib` ([eda/](../eda/)) e **carregado na inicialização da API**
  (nunca a partir de arquivo enviado por usuário — `joblib`/pickle executa código ao carregar).
- **Endpoint `POST /classify`:** recebe texto, **exige JWT**, passa pelo modelo e retorna `intent` +
  `probability`. Modelos Pydantic seguem com `extra='forbid'` e limite de tamanho de texto.

> **Limitação assumida com transparência:** o dataset é **sintético** e o rótulo não tem relação com o texto,
> então o classificador fica no nível do acaso (~20%, igual à baseline). Isso já era esperado desde os testes
> de hipótese do TP3 — a limitação é do dado, não do pipeline.

## 2. Agente autônomo (TP4)

- Construído com o **OpenAI Agents SDK** (modelo servido via **Groq**), com uma `@function_tool` que chama o
  `/classify` como ferramenta, executado com `Runner.run`.
- Demonstração documentada com uma conversa de **3 turnos** (ver [fastapi/agent.py](../fastapi/agent.py) e o
  README).
- **Segurança:** a chave `GROQ_API_KEY` fica em `.env` (fora do Git); o agente consome a própria API
  autenticada por JWT.

## 3. Teste adversarial — pentest parcial (TP4)

Diferente do TP3 (onde a **nossa** API era o alvo autorizado), no TP4 **atacamos a API de outro grupo**.

| Item | Valor |
| --- | --- |
| **Grupo alvo** | Diego, René, Yuri, William |
| **API alvo** | `https://diego-rene-yuri-william.onrender.com` (`/docs`, `/openapi.json`) |
| **Código-fonte do alvo** | `https://github.com/renefranciscofs/diego_rene_yuri_william` (público) |
| **Escopo** | Somente o host acima; testes não destrutivos; sem DoS/volumetria (há rate limit no login) |
| **Vetores** | JWT (None, Algorithm Confusion, crack HS256), recon ativo (Nmap/Gobuster/Kiterunner), BOLA/BFLA/IDOR, fuzzing, SQLi, mass assignment |

**Resultado resumido** (documentação completa em [pentest/relatorio_pentest_tp4.md](../pentest/relatorio_pentest_tp4.md)):
a API adversária está **bem endurecida** (WAF Cloudflare, rate limit, erro genérico, `extra='forbid'`, BOLA por
ownership, headers de segurança). O vetor de maior impacto foi **OSINT**: o repositório do alvo é **público**,
o que entregou credenciais de teste e o funcionamento interno (recon white-box). Mesmo assim, JWT (None/alg
confusion/crack), SQLi, BFLA e mass assignment resultaram **mitigados** no deploy.

## 4. Planejamento do TP5

1. **Fechar a fase autenticada** com evidência ao vivo: re-execução do A-B testing de BOLA e varredura
   completa de wordlist (rockyou) no crack HS256, anexando as saídas ao relatório de pentest.
2. **Ataques ao modelo** (adversarial ML): mensagens construídas para forçar uma intenção errada e
   **prompt injection** no campo de texto do `/classify` e via agente.
3. **Correção dos findings** recebidos da equipe atacante da nossa própria API e nova auditoria (OWASP ZAP).
4. **Hardening do agente:** validação da saída da ferramenta, limites de tokens/turnos e tratamento de
   entradas maliciosas no loop do `Runner`.

---

> Regras de engajamento e janela seguem as do TP3, agora aplicadas à API adversária. Findings devem ser
> reportados à equipe alvo ao fim das atividades.
