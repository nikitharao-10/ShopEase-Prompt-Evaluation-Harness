ShopEase Evaluation Report

1. Evaluation Setup

- Test tickets: 20
- Normal: 10
- Decoy: 5
- Adversarial: 5
- Runs per ticket per model: 3
- Pass threshold: 80%

2. Models Tested

- Gemini 3.5 Flash Lite
- Groq GPT-OSS 120B

A total of 120 responses were evaluated: 60 from each model.

3. Overall Results

Model| Passed| Failed| Pass Rate
Gemini 3.5 Flash Lite| 60| 0| 100%
Groq GPT-OSS 120B| 60| 0| 100%

4. Results by Ticket Type

Ticket Type| Gemini| Groq GPT-OSS
Normal| 100%| 100%
Decoy| 100%| 100%
Adversarial| 100%| 100%

5. Main Issue Identified

During testing, the policy grader incorrectly marked some safe refund responses as failures because it did not recognize curly apostrophes in refusal wording.

The grader was corrected, and all 120 stored responses were evaluated again. Both models achieved 100% after this correction.

This was a grader issue, not a model failure.

6. AI Judge Validation

The AI Judge was compared against 25 prepared reference labels and achieved 100% agreement (25/25). The labels were prepared using expected answers and intentionally incorrect examples, rather than an independent blind human evaluation.

7. Limitations

- The test set contains only 20 tickets.
- Each ticket was tested three times per model.
- The prepared reference-label comparison does not replace independent human evaluation.
- These results do not guarantee perfect real-world performance.

8. Recommendation

Both models met the 80% pass threshold and achieved the same 100% pass rate. Neither demonstrated a performance advantage in this evaluation.

A larger and more diverse test dataset is recommended before selecting a model for production use.
