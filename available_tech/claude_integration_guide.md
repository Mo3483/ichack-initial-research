# Claude Integration Guide for ICHack

Since you confirmed Claude credits are available, here's a comprehensive guide based on how winning projects used Claude at ICHack 25.

## Basic Setup

```python
# Install the SDK
# pip install anthropic

from anthropic import Anthropic

client = Anthropic(api_key="your-api-key")

# Basic message
response = client.messages.create(
    model="claude-3-5-sonnet-20241022",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Your prompt here"}
    ]
)

print(response.content[0].text)
```

## Winning Patterns from ICHack 25

### 1. Multi-Agent Architecture (WebSynth - Winner)

WebSynth used 3 agents that evaluate each other:

```python
class AgentOrchestrator:
    def __init__(self, client):
        self.client = client

    def project_manager(self, task):
        """Plan and coordinate the task"""
        response = self.client.messages.create(
            model="claude-3-5-sonnet-20241022",
            system="You are a project manager. Break down the task and assign to team.",
            messages=[{"role": "user", "content": task}]
        )
        return response.content[0].text

    def programmer(self, spec):
        """Generate code from specification"""
        response = self.client.messages.create(
            model="claude-3-5-sonnet-20241022",
            system="You are an expert programmer. Write clean, working code.",
            messages=[{"role": "user", "content": spec}]
        )
        return response.content[0].text

    def tester(self, code):
        """Review and test the code"""
        response = self.client.messages.create(
            model="claude-3-5-sonnet-20241022",
            system="You are a code reviewer. Find bugs and suggest improvements.",
            messages=[{"role": "user", "content": f"Review this code:\n{code}"}]
        )
        return response.content[0].text
```

### 2. Natural Language to Structured Data (SimCQC)

Convert plain English to simulation parameters:

```python
def natural_language_to_params(description):
    """Convert user description to JSON parameters"""
    response = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        system="""Convert the user's scenario description into a structured JSON format.
        Output ONLY valid JSON with these fields:
        - walls: array of {x, y, width, height}
        - goals: array of {x, y}
        - attackers: number
        - defenders: number""",
        messages=[{"role": "user", "content": description}]
    )
    return json.loads(response.content[0].text)

# Usage
params = natural_language_to_params(
    "A room with a wall in the middle, 3 defenders near the exit, 2 attackers entering from the left"
)
```

### 3. Imputation/Error Correction (Braille Reader)

Use Claude to fix errors in other systems' output:

```python
def impute_missing_characters(ocr_output):
    """Fix OCR errors using Claude"""
    response = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        system="""You are an expert at fixing OCR errors.
        The input contains Braille text converted to Roman letters with some errors.
        Fix obvious mistakes and fill in missing characters based on context.
        Return only the corrected text.""",
        messages=[{"role": "user", "content": ocr_output}]
    )
    return response.content[0].text
```

### 4. RAG with Vector Search (Cascade, WebSynth)

Combine Claude with InterSystems IRIS for grounded responses:

```python
def rag_query(user_question, vector_db):
    """RAG pattern: retrieve context, then generate"""

    # 1. Get relevant documents from vector DB
    relevant_docs = vector_db.similarity_search(user_question, k=5)
    context = "\n".join([doc.content for doc in relevant_docs])

    # 2. Generate response with context
    response = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        system="""Answer the user's question based ONLY on the provided context.
        If the context doesn't contain the answer, say so.""",
        messages=[{
            "role": "user",
            "content": f"Context:\n{context}\n\nQuestion: {user_question}"
        }]
    )
    return response.content[0].text
```

### 5. Content Generation with Critique Loop (VisuMath)

Multi-stage generation with self-improvement:

```python
def generate_with_critique(prompt, max_iterations=3):
    """Generate content, critique it, improve it"""

    # Initial generation
    content = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        messages=[{"role": "user", "content": prompt}]
    ).content[0].text

    for i in range(max_iterations):
        # Critique the content
        critique = client.messages.create(
            model="claude-3-5-sonnet-20241022",
            system="You are a harsh critic. Find problems with this content.",
            messages=[{"role": "user", "content": content}]
        ).content[0].text

        # If no significant issues, return
        if "no major issues" in critique.lower():
            break

        # Improve based on critique
        content = client.messages.create(
            model="claude-3-5-sonnet-20241022",
            messages=[{
                "role": "user",
                "content": f"Original:\n{content}\n\nCritique:\n{critique}\n\nImprove the original based on the critique."
            }]
        ).content[0].text

    return content
```

## Cost Optimization Tips

1. **Use claude-3-5-haiku for simple tasks** - Much cheaper, still capable
2. **Cache responses** - Don't re-call for identical prompts
3. **Batch similar requests** - Process multiple items in one call
4. **Set appropriate max_tokens** - Don't request more than needed
5. **Use system prompts** - More efficient than repeating instructions

## Model Selection

| Model | Best For | Cost |
|-------|----------|------|
| claude-3-5-sonnet | Complex reasoning, code generation | Medium |
| claude-3-5-haiku | Simple tasks, classification | Low |
| claude-3-opus | Research-grade analysis | High |

## Quick Start Template

```python
from anthropic import Anthropic
import os

client = Anthropic(api_key=os.environ.get("ANTHROPIC_API_KEY"))

def quick_response(prompt, system_prompt="You are a helpful assistant."):
    return client.messages.create(
        model="claude-3-5-sonnet-20241022",
        max_tokens=1024,
        system=system_prompt,
        messages=[{"role": "user", "content": prompt}]
    ).content[0].text

# Usage
result = quick_response(
    "Explain quantum computing in one paragraph",
    "You are a physics professor explaining to beginners."
)
```
