# Evaluation

## 1. Overview

This project evaluates three approaches to programming error correction:

1. **Non-Agentic Baseline:** Uses a single LLM call to identify and correct programming errors.
2. **Single-Agent with Testing:** Uses three LLM calls for code correction, test generation, and revision based on testing feedback.
3. **Multi-Agent System:** Uses specialized roles in a sequential workflow: Reviewer, Debugger, Fixer, Tester, and a final Fixer revision.

All approaches use the **Qwen2.5-Coder 7B** model locally through Ollama.

## 2. Experimental Setup

The experiments were conducted using:

- **LLM:** Qwen2.5-Coder 7B
- **Runtime:** Ollama
- **Programming Language:** Python
- **Benchmark:** QuixBugs
- **Temperature:** 0
- **Random Seeds:** 42, 123, and 200

Each approach was evaluated across three runs to examine its performance and consistency.

QuixBugs was used as the primary benchmark for evaluating the correctness of the generated code through its provided tests.

## 3. Evaluation Metrics

The following metrics were used:

| Metric | Description |
|---|---|
| Mean Pass Rate | Average percentage of successfully corrected problems across all runs. |
| Pass@1 | Percentage of problems successfully corrected in the first run. |
| Pass@3 | Percentage of problems successfully corrected in at least one of the three runs. |
| Pass³ | Percentage of problems successfully corrected in all three runs. |
| Execution Time | Average time required to process an example. |
| Token Usage | Number of tokens consumed during LLM calls. |

**Note:** Pass@3 and Pass³ represent different measurements. Pass@3 measures success in at least one run, while Pass³ measures success in every run.

## 4. Main Results

The following table presents the results obtained from the three approaches.

| Metric | Non-Agentic | Single-Agent | Multi-Agent |
|---|---:|---:|---:|
| Mean Pass Rate | 79.65% | 71.14% | **89.82%** |
| Pass@1 | 78.95% | 68.42% | **89.47%** |
| Pass@3 | 80.00% | 75.00% | **95.00%** |
| Pass³ | 80.00% | 65.00% | 80.00% |
| Execution Time | 5.31 s | 28.69 s | 39.75 s |

### Key Observations

- The Multi-Agent System achieved the highest observed Mean Pass Rate, Pass@1, and Pass@3.
- The Non-Agentic Baseline was the fastest approach.
- The Multi-Agent System required more execution time due to its multiple LLM calls.
- The Single-Agent with Testing approach did not outperform the Non-Agentic Baseline in these experiments.

## 5. Computational Cost

The three approaches differ in the number of LLM calls required for each example.

| Approach | LLM Calls per Run | Average Tokens per Run |
|---|---:|---:|
| Non-Agentic | 1 | 403.27 |
| Single-Agent with Testing | 3 | 1,941.83 |
| Multi-Agent | 5 | 4,021.67 |

The Multi-Agent System required more tokens because each specialized role performed a separate task. The Single-Agent token figures are based on 84 complete logged sequences.

## 6. Agent Role Analysis

To examine the contribution of individual roles, additional experiments were conducted by removing specific roles from the Multi-Agent workflow.

| Configuration | Pass@1 |
|---|---:|
| Full Multi-Agent System | 89.47% |
| Without Reviewer | 90% |
| Without Debugger | 85% |
| Without Tester | 50% |

### Observations

- Removing the Reviewer resulted in a similar observed performance.
- Removing the Debugger resulted in a small decrease.
- Removing the Tester resulted in the largest observed decrease in performance.

These results suggest that testing and validation play an important role in the correction workflow.

## 7. Statistical Analysis

Statistical tests were conducted to examine whether the observed differences between approaches were significant.

The paired comparisons did not show statistically significant differences after multiple-comparison correction at the 0.05 significance level.

Therefore, although the Multi-Agent System achieved higher observed performance, the results do not establish statistically significant superiority over the other approaches.

## 8. Conclusion

The evaluation showed that the Multi-Agent System achieved the highest observed code correction performance among the three approaches. However, this came at the cost of increased execution time and token consumption.

The role analysis also highlighted the importance of testing within the correction workflow, as removing the Tester was associated with a substantial decrease in observed performance.

Overall, the experiments demonstrate the potential of specialized AI agents for programming error correction while highlighting the trade-off between performance and computational cost.
