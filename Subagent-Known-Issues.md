# Known subagent issues

Users have reported three patterns on Spark-X2.6-4B: reasoning consumes the output budget, reasoning revisits the same decision, and the final response cites a nonexistent source or claims completion without a successful check.

Require all of the evidence the task calls for before accepting a result:

- A nonempty, parseable final response and the expected artifact.
- A successful exit code from an independently run validator. Record the original validation process's exit code and its unfiltered output.
- Each cited file or source ID resolves to the expected version. Check quoted words against the source and independently validate claims such as game rules or a device diagnosis.

In the public countdown example, the saved brief supported a start at 3, and the cited `howtoplay.ts` countdown entry was absent. The filtered compiler command returned exit code 1. This should be treated as unverified even when the model says the task was completed.

[Original INT8/vLLM evidence][report] · [Runner checks and public fixtures][known] · [Thinking and output budgets](Thinking-Budget) · [Community cases](Evidence-Traceability-Cases)

## 中文

已报告的三类失败为思考耗尽输出额度、同一判断反复重审，以及引用不存在或在缺少验证结果时宣称完成。验收时检查最终正文和产物，独立执行校验器并保留原始退出码与未过滤输出，再逐条确认引用文件、版本及原文支持的内容。

倒计时案例的简报只支持从 3 开始，`howtoplay.ts` 缺少对应条目，过滤后的编译命令返回退出码 1。此时应将任务标为待验证。

[原始 INT8/vLLM 报告][report] · [验收检查与公开夹具][known] · [思考与输出预算](Thinking-Budget)

[report]: https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/29#6b173a88edbea5398d304d2c
[known]: https://huggingface.co/XHToken/Spark-X2.6-4B-GGUF/blob/main/SUBAGENT-KNOWN-ISSUES.md
