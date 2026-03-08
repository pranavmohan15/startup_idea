# 🚀 AI Startup Idea Generator

A simple AI-powered startup idea generator built using the OpenAI API and Pydantic structured outputs.

Given an industry or field, the system generates a structured startup idea including the startup name, problem, solution, and target users.

## 🚀 Features

- Generate startup ideas using AI  
- Structured JSON output  
- Type validation using Pydantic  
- Clean and simple Python implementation  
- Easy to extend into a startup idea generation API or app  

## 🧰 Tech Stack

- Python  
- OpenAI API  
- Pydantic  
- Jupyter Notebook  

## ⚙️ Setup

Install dependencies:

```bash
pip install openai pydantic python-dotenv
```

Create a `.env` file:

```
OPENAI_API_KEY=your_api_key_here
```

## ▶️ Usage

Run the notebook and call:

```python
print(startupGenerator("AI Field"))
```

This will generate a structured startup idea including the problem, solution, and target users.
