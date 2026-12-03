# Prompt-Driven Customer Support Chatbot & LLM-as-a-Judge Evaluation

A stateful customer support agent built on **Amazon Bedrock AgentCore**, integrating **AWS Lambda** and **Amazon DynamoDB** via an **AgentCore Gateway**, with automated **LLM-as-a-judge** accuracy evaluations.

## Key Features & Architecture

- **Deterministic Prompt Routing (`system_prompt.txt`):** Classifies incoming customer turns into three mutually exclusive paths—multi-turn bug reporting, grounded FAQ answering, or human hand-off—without brittle external classifiers.
- **Serverless Tool Use via AgentCore Gateway:** Exposes `create_bug_report.py` (AWS Lambda) through an AgentCore Gateway to persist structured bug tickets into **Amazon DynamoDB** once all required fields are collected across conversation turns.
- **Grounded Knowledge Answering:** Answers order, shipping, returns, and payment questions strictly from embedded reference documentation (`online_shop_faq.md`) while safely deflecting out-of-scope queries.
- **Automated LLM-as-a-Judge Evaluation:** Uses `generate-eval-dataset.py` and `harness-tests.json` to run batch evaluations against **Amazon Bedrock Evaluations** (`Builtin.Correctness`), with full error analysis documented in `OBSERVATIONS.md`.

## Repository Structure

```text
├── system_prompt.txt            # Core routing rules, slot-filling checklist, and grounding guardrails
├── online_shop_faq.md           # Reference FAQ document for grounded customer support responses
├── create_harness.py            # Provisions the Amazon Bedrock AgentCore managed harness
├── setup_gateway.py             # Configures the AgentCore Gateway and registers the Lambda target
├── create_bug_report.py         # AWS Lambda function storing structured bug tickets in DynamoDB
├── chat.py                      # Interactive multi-turn terminal client for live testing
├── cleanup_agentcore.py         # Teardown utility for AgentCore runtime and gateway resources
├── cloudformation-tool.yaml     # IaC template for DynamoDB table, Lambda, and IAM execution roles
├── cloudformation-testing.yaml  # IaC template for S3 evaluation bucket and Bedrock Evaluation roles
├── generate-eval-dataset.py     # Automated test runner generating JSONL datasets for evaluation
├── harness-tests.json           # Multi-category test suite (bug reports, FAQs, out-of-scope cases)
├── OBSERVATIONS.md              # Post-evaluation analysis and prompt refinement findings
└── requirements.txt             # Python dependencies (boto3, bedrock-agentcore)
```

## Quickstart

1. **Deploy Infrastructure:** Deploy `cloudformation-tool.yaml` and `cloudformation-testing.yaml` in `us-east-1`.
2. **Provision Gateway & Harness:** Run `python setup_gateway.py` followed by `python create_harness.py`.
3. **Test Interactively:** Run `python chat.py` to test multi-turn bug ticket creation and FAQ lookups.
4. **Run Evaluations:** Execute `python generate-eval-dataset.py` and submit the output JSONL to Amazon Bedrock Evaluations.
