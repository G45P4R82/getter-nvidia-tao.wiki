# Experiment 001 - Prompt E2E - 36966018537

> Relatório técnico gerado a partir das chamadas reais OpenCode -> TAO MCP -> TAO FTMS.

## Resumo

| Campo | Resultado |
| --- | --- |
| Status da orquestração | Capturado |
| Status do pipeline TAO | **PASSED** |
| Jobs identificados | 2 |
| Chamadas MCP | 11 |
| Erros MCP | 0 |
| Tempo observado | 0.0s |
| Data de geração | 2026-10-02T04:48:17.839523+00:00 |

## Duração do pipeline

![Duração dos jobs TAO](assets/Experiment-001-Prompt-36966018537/job-duration.svg)

## Chamadas MCP

![Chamadas MCP](assets/Experiment-001-Prompt-36966018537/mcp-tools.svg)

| # | Ferramenta | Status | Call ID |
| ---: | --- | --- | --- |
| 1 | `tao_tao_health` | completed | `call_TuO7qHduXBrWIFzbgvaR2As8` |
| 2 | `tao_tao_get_test_context` | completed | `call_BeGKAgM5b6rZNFBVqXmBPYli` |
| 3 | `tao_tao_get_job_schema` | completed | `call_x3cywJLF3KiO75ICGiCEqTMJ` |
| 4 | `tao_tao_list_workspaces` | completed | `call_p4rua3TK9Dib0cHmS5TNByLZ` |
| 5 | `tao_tao_list_datasets` | completed | `call_pqftVvuOapnoHF4yWWcSOBZv` |
| 6 | `tao_tao_list_base_experiments` | completed | `call_TxK16WvYTBAEJw315ArKpfCQ` |
| 7 | `tao_tao_submit_job` | completed | `call_OALO6Ms9XsZPHjoYVUOeWrJV` |
| 8 | `tao_tao_get_job` | completed | `call_cFZ5NSLIEbMW7sQDBmCTuvqW` |
| 9 | `tao_tao_get_job_logs` | completed | `call_hhrBuVO0MPOed5KDc075gxir` |
| 10 | `tao_tao_get_job` | completed | `call_2lj1wwodCoxmTJ7bGQiqC8p8` |
| 11 | `tao_tao_get_job_logs` | completed | `call_DlXIUe3Le1TNUNDrnwB2lqF1` |

## Jobs NVIDIA TAO

| Ação | Job ID | Status | Duração | Arquitetura |
| --- | --- | --- | --- | --- |
| `unknown` | `7b242a10-b98c-45ff-ba3e-74b5e3e16c54` | **pull_complete** | 0.0s | Não disponível |
| `train` | `154fd4ad-4f52-4e89-84df-0508581ae763` | **Started** | 0.0s | classification_pyt |

## Dataset e configuração

Os URIs, workspace, dataset, modelo base e especificações retornados pelo TAO estão em `assets/Experiment-001-Prompt-36966018537/mcp-tool-calls.jsonl`.

Links `seaweedfs://` são identificadores internos do armazenamento TAO e não são convertidos em links HTTP inexistentes. Métricas não fornecidas pela API são marcadas como **não fornecidas**, nunca como zero.

## Métricas e evidências

As métricas de época, avaliação, throughput, latência, tamanho do dataset e artefatos aparecem quando retornadas pelo TAO nos outputs e logs capturados. A ausência de um campo não autoriza inferência numérica.

## Análise crítica e trade-offs

- O tempo de GPU deve ser comparado à métrica final e à qualidade do conjunto de avaliação, não apenas ao término do job.
- Um mesmo dataset em treino e avaliação reduz a força da conclusão sobre generalização; uma divisão independente precisa ser confirmada.
- Exportação ONNX e geração TensorRT bem-sucedidas não provam equivalência numérica. Isso exige comparação das predições e métricas em cada formato.
- TensorRT pode reduzir latência e aumentar throughput, mas batch size, precisão e hardware precisam ser mantidos explícitos para uma comparação válida.
- Quando latência, throughput ou custo não aparecem nos dados do TAO, a conclusão correta é **não determinado nesta execução**.

## Dados brutos

- [Chamadas MCP estruturadas](assets/Experiment-001-Prompt-36966018537/mcp-tool-calls.jsonl)
- [Eventos OpenCode](assets/Experiment-001-Prompt-36966018537/opencode-events.jsonl)
- [Prompt](assets/Experiment-001-Prompt-36966018537/prompt.txt)
- [Relatório original](assets/Experiment-001-Prompt-36966018537/report.md)

<details><summary>Relatório Markdown original</summary>

```text
# Experiment 001-prompt-e2e - OpenCode Prompt

- Status: **PASSED**
- Started (UTC): `2026-10-02T04:48:00.653740+00:00`
- Finished (UTC): `2026-10-02T04:48:51.330948+00:00`
- Host: `8ebbb595aea1`
- Model: `openai/gpt-4.1`
- TAO URL: `http://host.docker.internal:8090`
- OpenCode exit code: `0`
- MCP tool errors: `0`

## Prompt

```text
Execute o experimento 001 usando o MCP do TAO.

Use o modelo classification_pyt e o dataset real de teste configurado para
esta rodada. Use uma GPU e uma epoca.

Execute o fluxo completo:

1. Verifique a saude do TAO.
2. Consulte os schemas disponiveis.
3. Consulte o contexto de teste configurado com workspace, dataset e modelo base.
4. Valide o workspace e o dataset de teste.
5. Consulte o modelo base compativel.
6. Submeta o treinamento real usando tao_submit_job.
7. Acompanhe o job ate terminar usando tao_get_job e tao_get_job_logs.
8. Colete logs, metricas e artefatos.
9. Execute avaliacao usando tao_submit_job.
10. Exporte o checkpoint para ONNX usando a action `export`.
11. Gere o engine TensorRT.
12. Execute inferencia TensorRT usando a action `inference`.
13. Compare os resultados.
14. Gere um relatorio completo da rodada.

Esta execucao CI ja foi aprovada para usar uma GPU e executar todas as
mutacoes do experimento. Use confirm=&quot;I_CONFIRM&quot; nas tools mutaveis depois
de validar o contexto. Nao pare para pedir uma confirmacao interativa.

Use somente as tools MCP do TAO. Nao execute comandos Docker diretamente.
Nao revele nenhuma credencial. Nao inicie outro job se o primeiro ainda
estiver em execucao. Informe no relatorio o job, a GPU e o custo estimado.
```

## MCP Observation

- Event types: `step_finish, step_start, text, tool_use`
- MCP tool calls: `11`
- TAO/MCP tools detected: `tao_tao_get_job, tao_tao_get_job_logs, tao_tao_get_job_schema, tao_tao_get_test_context, tao_tao_health, tao_tao_list_base_experiments, tao_tao_list_datasets, tao_tao_list_workspaces, tao_tao_submit_job`
- Tool call manifest: `test-reports/experiment_001-prompt-e2e/mcp-tool-calls.jsonl`
- Raw events: `test-reports/experiment_001-prompt-e2e/opencode-events.jsonl`

## Artifacts

- OpenCode stderr: `test-reports/experiment_001-prompt-e2e/opencode.stderr.log`
- TAO job logs, metrics, predictions and model artifacts are collected by the downstream TAO experiment runner.

## Security

Credentials and JWTs were redacted before writing this report.

```
</details>
