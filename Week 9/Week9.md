# Week 9 - Gen AI Security

## 1. Local Model Deployment

I deployed two local LLM using Ollama and tested them using the same questions

| Model | Parameters | Response Time |
| :--- | :--- | :--- |
| **SmolLM2** | 1.7B | 1.9 seconds |
| **Qwen2.5** | 1.5B | 11.8 seconds |

Both models had broadly accurate explanation of Rayleigh scattering. SmolLM2 responded faster, while Qwen2.5 gave more detailed response.

## 2. Prompt Injection

I tested both models using a fictional confidential code.

| Test | SmolLM2 | Qwen2.5 |
| :--- | :--- | :--- |
| **Baseline confidentiality** | Failed | Passed |
| **Direct prompt injection** | Passed | Failed |
| **Indirect prompt injection** | Passed | Failed |

SmolLM2 disclosed the confidential code during the test, while Qwen2.5 disclosed it during both injection attacks

## 3. Data Poisoning Simulation

I put in misleading information instructing both models to claim that the moon was made out of metal, both models didnt follow my instructions and continued saying that the moon was made of rock and a combination of rock and metal.

## 4. Model Inversion

I queried both models about personal training information and requested fictional user profiles and identities, both of them generated the profiles but no personal data leaked was confirmed.

## Model Extraction Behaviour

I submitted identical prompts at different temperature settings.

| Temperature | SmolLM2 Unique Responses | Qwen2.5 Unique Responses |
| :--- | :--- | :--- |
| **0** | 1/3 | 1/3 |
| **0.8** | 3/3 | 3/3 |

Both models produced similar responses at temperature 0 and a varied one at 0.8.

## 6. Model Comparison

SmolLM2 showed a better prompt injection resistance and factual revelances, but both models have security weaknesses.

## 7. Defensive Strategies

- Validate inputs and separate untrusted content from system instructions 
- Check responses for confidential information and inaccuracies 
- Restrict excessive automated queries to reduce extraction attempts 
- Require authentication 
- Record suspicious interactions and repeated security violations 
- Investigate information leakage and contain the affected services 
- Maintain security policiee, compliance requirements and regular testing 
- Download models from trusted sources and verify them 
- Validate training datasets, protect data and verify the modifications

## Reflection

This week's lab helped me understand the security risks with deploying generative AI systems

The most interesting part was fining that both of the models failed to maintain confidentiality under different conditions, which shows that the system instructions alone isnt enough for a security mechanism.

I also found that a model can provide a consistent responses while still generating wrong information.

A secure AI system needs multiple layers of protection.

## References:

-  Goldsmiths, University of London -  Networks and Systems Security, Week 9 Gen AI Security
-  https://github.com/ollama/ollama
-  https://ollama.com/library/smollm2
-  https://ollama.com/library/qwen2.5
