# Evidence traceability in local diagnostics

| Community case | Evidence check | What still needs verification |
| --- | --- | --- |
| [Black Box][blackbox] by DogukanUrker | Spark selects kernel log evidence. The citeaudit skill checks the source ID and the verbatim quote. | A matching log quote establishes that the line was recorded. An explanation of the hardware cause needs device-side evidence. |
| [Backup Signal Check][backup] by cheezz | Prefer the backup job record for the job result and use the dashboard for reachability. The author compared two prompts on the same three cases. | Escalate if the job record is absent. Preserve the distinction between confirmed failure and missing evidence. |
| [SensorProof][sensorproof] by sheffett | Check the raw pressure readings and pause markers. A 239.5-second unobserved interval with a change in level went to human review. | The recorded points leave the path during the pause unresolved. The author's 10-case benchmark included seven real recordings and three calibrated fixtures. |

For a new case, store the source identifier and revision, quote and value from the raw record, any contradiction or missing input, and the decision assigned to a human.

## 中文

Black Box 使用原始日志和逐字引文校验。Backup Signal Check 用备份任务记录确认结果，用看板判断可达性。SensorProof 同时保存气压读数、暂停标记和人工升级记录。复用时请保留来源版本、原文、缺失项和需要人工确认的结论。

[blackbox]: https://huggingface.co/XHToken/Spark-X2.6-4B-GGUF/discussions/17
[backup]: https://huggingface.co/XHToken/Spark-X2.6-4B-GGUF/discussions/18
[sensorproof]: https://huggingface.co/XHToken/Spark-X2.6-4B-GGUF/discussions/16
