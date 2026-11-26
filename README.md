# Roteador de Triagem Inteligente (`roteador-triagem-inteligente`)

API REST desenvolvida em **Python (FastAPI)** e **SQLite** para classificação de intenções, roteamento automatizado de atendimento conversacional, aplicação de *fallback* seguro por limiar de confiança e geração de contexto estruturado de transbordo (*handoff*) para atendimento humano.

---

## Problema e Objetivo

Em fluxos conversacionais automatizados, respostas imprecisas ou sem contexto geram atrito para o usuário e retrabalho para a operação humana. Este projeto resolve esse gargalo por meio de uma camada de decisão previsível e auditável que:

1. **Classifica a intenção** da mensagem recebida em um canal digital (ex.: WhatsApp).
2. **Aplica um limiar de confiança (`0.65`)** para evitar decisões arriscadas em mensagens ambíguas.
3. **Executa fallback seguro** e gera um **resumo estruturado de *handoff*** (com canal, motivo, prioridade e contexto) sempre que o atendimento precisa ser assumido por um especialista humano.
4. **Persiste o histórico em banco relacional (SQL)** para auditoria, rastreabilidade e análise de métricas operacionais.

---

## Arquitetura do Projeto

```text
roteador-triagem-inteligente/
├── app/
│   ├── __init__.py
│   ├── main.py            # Endpoints FastAPI (/triagem, /historico, /health)
│   ├── schemas.py         # Contratos de entrada e saída (Pydantic)
│   ├── router_service.py  # Motor de classificação, limiar de confiança, fallback e handoff
│   └── storage.py         # Persistência e consulta de logs de triagem em SQLite (SQL)
├── tests/
│   └── test_triagem.py    # Testes automatizados com pytest (em evolução)
├── requirements.txt
└── README.md
