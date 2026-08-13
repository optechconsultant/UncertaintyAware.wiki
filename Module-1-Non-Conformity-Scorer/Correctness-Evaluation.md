# Correctness Evaluation

Correctness evaluation is used **during calibration**.

It is required because conformal calibration needs to know how the model's score relates to actual correctness.

## Input

```text
Generated Answer
+
Reference Answer
```

## Output

```text
is_correct = true / false
```

### Why exact string matching is insufficient

Free-form LLM answers can be correct even when they:

* use different wording,
* paraphrase the reference,
* contain a partial but valid formulation,
* express the same concept differently.

Therefore, the correctness evaluation method must evaluate semantic correctness rather than relying solely on string equality.

The project explicitly requires the method to handle paraphrases, partial answers, and alternative valid formulations. 

### Current status

**Correctness evaluator: OPEN DESIGN DECISION**

The proposal requires the method to be documented and justified but does not prescribe one final implementation.
