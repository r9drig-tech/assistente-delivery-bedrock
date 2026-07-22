# 🛵 Assistente de Delivery com AWS Step Functions e Amazon Bedrock

Máquina de estados (Step Functions) que atua como um assistente de atendimento de delivery:
classifica a intenção do cliente, extrai dados de pedido, consulta/atualiza status no DynamoDB
e gera respostas em linguagem natural — tudo com **integrações nativas** (sem Lambda), usando
os conectores otimizados do Step Functions para Bedrock, DynamoDB e SNS.

Projeto desenvolvido para a trilha **AWS - Agentes de IA em Campo (DIO)**.

## 🧠 Arquitetura

```
                         ┌─────────────────────┐
 mensagem do cliente ───▶│ ClassificarIntencao   │  (Bedrock)
                         └──────────┬───────────┘
                                    ▼
                         ┌─────────────────────┐
                         │   RotearIntencao      │  (Choice)
                         └───┬─────┬─────┬──────┘
              ┌──────────────┘     │     └──────────────┐
              ▼                    ▼                     ▼
      NOVO_PEDIDO           STATUS_PEDIDO          CANCELAMENTO / RECLAMAÇÃO
   Extrai dados (Bedrock)   Consulta (DynamoDB)    Atualiza (DynamoDB) + Notifica (SNS)
   Salva (DynamoDB)         Gera resposta (Bedrock) Gera resposta (Bedrock)
   Gera confirmação (Bedrock)
              └──────────────┬─────┴─────────────────────┘
                              ▼
                          Sucesso (resposta final ao cliente)
```

Todas as chamadas de IA usam a **integração otimizada** `arn:aws:states:::bedrock:invokeModel`
diretamente no Step Functions — o modelo sempre responde em JSON estrito quando precisa
alimentar uma decisão (`Choice`) ou um registro no DynamoDB, e em linguagem natural quando a
resposta é para o cliente final.

## 📁 Estrutura do projeto

```
assistente-delivery-bedrock/
├── statemachine/
│   └── assistente-delivery.asl.json   # máquina de estados (Amazon States Language)
├── eventos-exemplo/                   # inputs prontos para testar cada fluxo
│   ├── novo_pedido.json
│   ├── status_pedido.json
│   ├── cancelamento.json
│   └── reclamacao.json
└── template.yaml                      # SAM: State Machine + DynamoDB + SNS + IAM
```

## 🔀 Fluxos suportados

| Intenção | O que acontece |
|---|---|
| `NOVO_PEDIDO` | Extrai itens/endereço → valida → salva no DynamoDB → gera confirmação com nº do pedido |
| `STATUS_PEDIDO` | Consulta o `pedido_id` no DynamoDB → gera resposta amigável com o status |
| `CANCELAMENTO` | Atualiza `status = CANCELADO` no DynamoDB → gera confirmação |
| `RECLAMACAO` | Registra a reclamação → publica no SNS (e-mail ao atendente) → gera resposta empática |
| Não reconhecida | Pede para o cliente esclarecer a intenção |

## 🚀 Deploy (AWS SAM)

### 1. Pré-requisitos
- [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) instalado
- Credenciais AWS configuradas (`aws configure`)
- Modelo habilitado em **Bedrock → Model access** na região do deploy

### 2. Deploy
```bash
sam build
sam deploy --guided
```
No modo guiado, informe:
- `BedrockModelId` (padrão já vem preenchido com Claude 3.5 Sonnet)
- `EmailAtendente` (e-mail que vai confirmar a inscrição no SNS)

> ⚠️ Confirme a inscrição do SNS clicando no link recebido por e-mail antes de testar reclamações.

### 3. Testar cada fluxo
Pelo console do Step Functions ("Iniciar execução") ou via CLI:
```bash
aws stepfunctions start-execution \
  --state-machine-arn <StateMachineArn do output> \
  --input file://eventos-exemplo/novo_pedido.json
```

Repita trocando o arquivo (`status_pedido.json`, `cancelamento.json`, `reclamacao.json`) —
lembre de colar o `pedido_id` retornado na etapa `GerarConfirmacaoPedido` da primeira execução.

## 🔐 Permissões IAM (já incluídas no `template.yaml`)
- `bedrock:InvokeModel` no modelo escolhido
- CRUD no DynamoDB (tabelas `Pedidos` e `Reclamacoes`)
- `sns:Publish` no tópico de reclamações

## 📈 Como estender
- **Novo canal de entrada**: exponha a máquina de estados via API Gateway ou Lambda (ex: webhook do WhatsApp Business API), passando `mensagem`/`cliente_id` como input.
- **Histórico de conversa**: adicione uma tabela `Conversas` e passe o histórico no `messages` do Bedrock para manter contexto entre mensagens.
- **Rastreamento de entrega**: crie uma etapa adicional que atualiza o `status` (`EM_PREPARO`, `A_CAMINHO`, `ENTREGUE`) via um segundo fluxo (ex: acionado pelo restaurante/entregador).

## 🛠️ Stack
AWS Step Functions (Amazon States Language) · Amazon Bedrock (integração nativa) · Amazon DynamoDB · Amazon SNS · AWS SAM

---
Projeto de portfólio — [github.com/r9drig-tech](https://github.com/r9drig-tech)
