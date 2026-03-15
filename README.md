### Offline Customer Support Chatbot using Ollama and Llama 3.2
## Project Overview

This project implements an offline AI-powered customer support chatbot for a fictional e-commerce store called Chic Boutique. The chatbot runs entirely on a local machine using Ollama and the Llama 3.2 (3B) language model.

The main goal of the project is to evaluate the feasibility of using locally deployed Large Language Models (LLMs) for customer support automation while maintaining data privacy.

# The chatbot answers common customer queries such as:

Order tracking

Shipping information

Returns and refunds

Payment issues

Discount codes

Account assistance

Since the model runs locally, no customer data is sent to external APIs, making this approach suitable for organizations handling sensitive user data.

# The project also compares two prompt engineering techniques:

Zero-Shot Prompting

One-Shot Prompting

## System Architecture

The chatbot system follows a simple local architecture:

User Query
⬇
Python Script (chatbot.py)
⬇
Prompt Template (prompts/)
⬇
HTTP Request to Ollama API
⬇
Llama 3.2 Model (Local Inference)
⬇
Generated Response
⬇
Evaluation Logging (eval/results.md)

All processing happens locally on the machine, ensuring complete data privacy and no external API usage.

### Technologies Used

The project uses the following tools and technologies:

Technology	Purpose
Python	Main programming language
Ollama	Local LLM deployment
Llama 3.2 (3B)	Language model used for generating responses
Requests Library	Sending HTTP requests to Ollama API
HuggingFace Datasets	Access to Ubuntu Dialogue Corpus
Markdown	Documentation and evaluation logs
### Prompt Engineering Techniques
# Zero-Shot Prompting

In zero-shot prompting, the model receives only instructions and the user query without any examples. The model generates a response based solely on its training and understanding of the instructions.

# One-Shot Prompting

In one-shot prompting, the prompt includes one example query-response pair before the actual query. This example helps guide the model toward the expected response format and tone.

### Evaluation Methodology

The chatbot responses were evaluated using 20 customer queries, adapted from the Ubuntu Dialogue Corpus and rewritten for an e-commerce scenario.

# Each query was tested using both:

Zero-Shot prompting

One-Shot prompting

This resulted in 40 generated responses.

Each response was manually evaluated using the following metrics:

# Metric	Description
Relevance	How well the response answers the question
Coherence	Grammar and readability of the response
Helpfulness	Practical usefulness of the response

Scores were assigned on a 1–5 scale.

### Evaluation Results

The average evaluation scores were calculated after analyzing all responses.

Prompting Method	Relevance	Coherence	Helpfulness
Zero-Shot	4.55	5.00	3.85
One-Shot	4.85	5.00	4.55

The results show that One-Shot prompting consistently produced more structured and helpful responses compared to Zero-Shot prompting.

### Project Structure
offline-customer-support-chatbot
│
├── chatbot.py
├── README.md
├── setup.md
├── report.md
│
├── prompts
│   ├── zero_shot_template.txt
│   └── one_shot_template.txt
│
└── eval
    └── results.md
### Key Advantages of Local LLM Deployment

Running LLMs locally offers several benefits:

Data privacy (no external API calls)

No API usage costs

Full control over model deployment

Ability to customize and extend the system

### Limitations

Despite its advantages, local LLM deployment has some limitations:

Slower inference compared to cloud GPU systems

Smaller models have limited reasoning capabilities

The chatbot cannot access real-time order databases

Responses may occasionally contain inaccurate assumptions

### Future Improvements

Possible improvements to the chatbot include:

Integration with a product or order database

Adding Retrieval-Augmented Generation (RAG)

Testing larger models such as Llama 3.1 or Mistral

Implementing a web interface for customer interaction

### Conclusion

This project demonstrates that a fully functional customer support chatbot can be built using locally deployed LLMs.

The experiment shows that prompt engineering plays a crucial role in improving response quality, with One-Shot prompting outperforming Zero-Shot prompting in most evaluation metrics.

Local AI deployment represents a privacy-friendly and cost-effective solution for AI-powered customer support systems.