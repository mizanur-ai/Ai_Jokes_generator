# AI Jokes Generator

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)

Type a topic, get an original joke in Bangla. A small n8n project about prompt design: how to give an AI a clear voice, a culture and limits.

## How it works

```mermaid
flowchart LR
  A[Form: name + topic] --> B[AI agent, gpt-4o-mini]
  B --> C[Styled result page]
```

The system prompt makes the model a Bangla comedy writer:

- **Setting:** tea stalls, college life, families, teachers and students
- **Characters:** familiar ones such as Boltu and Gopal Bhar
- **Form:** short dialogue with a punchline, 6 to 8 lines at most
- **Limits:** nothing offensive, political or religious

## Setup

1. In n8n, open **Workflows → Import from File** and choose [`workflow.json`](workflow.json).
2. Add your OpenAI credential to the **OpenAI Chat Model** node.
3. Activate the workflow and open the form URL.

## Author

**Mizanur Rahman**, AI automation developer, Dhaka, Bangladesh
[mizanurai.com](https://mizanurai.com) · [LinkedIn](https://www.linkedin.com/in/mizanurai-automation/) · [More projects](https://github.com/mizanur-ai)
