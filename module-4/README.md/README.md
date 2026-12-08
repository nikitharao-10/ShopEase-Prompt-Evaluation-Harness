Module 4 – Prompt Evaluation Harness

Introduction

In Module 4, I continued my ShopEase AI customer support project from Module 3. The aim was to track the AI process, identify problems, fix them and improve the evaluation.

1. Tracing

I added tracing to the Groq response generation and grading steps.

I recorded inputs, outputs, time taken, errors and retries. Token usage and cost fields were included, but their values were not captured.

- Total requests: 60
- Total traces: 180
- Steps traced: Response generation, rule-based grading and policy-based grading.

2. Fault Testing and Debugging

I introduced three faults and checked their traces.

Fault 1 – Outdated Document: The system retrieved an old 7-day return policy instead of the simulated current 14-day policy. I fixed the search function to retrieve the current document.

Fault 2 – Tool Timeout: The order lookup function raised a timeout error and recorded two retries. I created a working function that returned the order status.

Fault 3 – Contradictory Instructions: I added two opposite instructions to a prompt. The AI followed the 7-day return rule in my test. I removed the conflicting instruction to make the prompt clearer.

3. New Test Cases

I selected 10 traces and created 10 new test cases with customer questions, order details, expected answers, failure types and source trace IDs.

I added these to the original 20 Module 3 test cases without changing the original test set.

4. Combined Evaluation Results

- Original test cases: 20
- New test cases: 10
- Total test cases: 30
- Runs per test case: 3
- Total responses: 90
- Passed: 90
- Failed: 0
- Pass rate: 100%

All responses passed the existing rule-based and policy-based grader. This result does not guarantee that every AI answer is perfect.

5. Paper Review – Demystifying Evals for AI Agents

One idea I would use: I liked the idea of adding real AI mistakes to the test set. This helps us check whether the same mistakes happen again after fixing the system.

One point I am not fully convinced by: I don't think automatic evaluation alone is enough. Human checking is also important because an answer may pass a test but still not be helpful to a customer.

Conclusion: I learned that AI evaluation should be continuous. We should find mistakes, fix them and keep improving the test cases.
