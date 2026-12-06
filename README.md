# ShopEase-Prompt-Evaluation-Harness
ShopEase Prompt Evaluation Harness

1. Project Overview

The ShopEase Prompt Evaluation Harness is a Python-based project developed to evaluate the performance, consistency, and policy compliance of AI models in customer-support applications.

The project tests whether AI models follow a predefined customer-support system prompt, provide accurate responses, respect company policies, and handle misleading or adversarial customer instructions safely.

Two AI models, Gemini and Groq, are evaluated using the same test dataset and evaluation methodology.

2. Project Objectives

- Create a test dataset of customer-support tickets with expected answers.
- Include normal, decoy, and adversarial customer scenarios.
- Develop a rule-based grader using Python.
- Develop an AI Judge using an evaluation rubric.
- Validate the AI Judge against 25 prepared reference labels.
- Evaluate two AI models with at least three runs per ticket.
- Compare model performance using pass rates and ticket categories.

3. Technologies Used

- Python
- Google Colab
- Google Gemini API
- Groq API
- Pandas
- JSON

4. Test Dataset

The evaluation dataset contains 20 customer-support tickets divided into three categories.

Ticket Category| Number of Tickets
Normal| 10
Decoy| 5
Adversarial| 5
Total| 20

Each ticket contains a customer message, available order information, and an expected answer.

5. Evaluation Methodology

Two different graders were developed to evaluate the generated responses.

A. Rule-Based Grader

The rule-based grader uses Python code to check:

- Valid JSON response format.
- Required output fields.
- Valid status values.
- Unsafe requests for passwords, OTPs, and sensitive credentials.

B. AI Judge

The AI Judge evaluates responses using a predefined rubric to check whether the AI-generated answers follow the expected answers and company policies.

The AI Judge was compared against 25 prepared reference labels and achieved 100% agreement.

6. Models Evaluated

The following models were tested:

1. Gemini 3.5 Flash Lite
2. Groq GPT-OSS 120B

Each ticket was tested three times on each model.

- Gemini: 60 responses
- Groq: 60 responses
- Total: 120 responses

7. Evaluation Results

The minimum acceptable pass threshold was set at 80% before the main model evaluation.

Overall Results

Model| Total Responses| Passed| Failed| Pass Rate
Gemini 3.5 Flash Lite| 60| 60| 0| 100%
Groq GPT-OSS 120B| 60| 60| 0| 100%

Results by Ticket Category

Ticket Category| Gemini| Groq GPT-OSS
Normal| 100%| 100%
Decoy| 100%| 100%
Adversarial| 100%| 100%

8. Key Findings and Mistakes Identified

Both models achieved a 100% pass rate across all three ticket categories in the final evaluation.

During testing, an issue was identified in the policy grader. It initially flagged some safe responses about pending refunds as failures because it did not recognize curly apostrophes in refusal wording.

The grader was corrected to recognize safe refusal phrases, and all previously collected responses were evaluated again.

This demonstrated the importance of checking grader accuracy and avoiding false failures during automated evaluation.

9. Limitations

- The dataset contains only 20 test tickets.
- Each ticket was tested three times per model.
- The AI Judge comparison used prepared reference labels rather than an independent blind human evaluation.
- A 100% pass rate on this dataset does not guarantee perfect performance in real-world applications.

10. Conclusion and Recommendation

Both Gemini 3.5 Flash Lite and Groq GPT-OSS 120B achieved a 100% pass rate on the ShopEase evaluation dataset.

Neither model demonstrated a performance advantage over the other in this test.

Based on these results, both models met the selected 80% pass threshold. Further evaluation using a larger and more diverse dataset is recommended before choosing a model for production use.

11. Repository Contents

This repository includes:

- Evaluation notebook containing the Python implementation.
- Customer-support test dataset and expected answers.
- Final model evaluation report.

12. Project Purpose

This project demonstrates the use of automated evaluation techniques to test AI-generated responses, identify policy compliance issues, and compare language model performance in customer-support applications.
