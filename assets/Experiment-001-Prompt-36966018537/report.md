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
mutacoes do experimento. Use confirm="I_CONFIRM" nas tools mutaveis depois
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
