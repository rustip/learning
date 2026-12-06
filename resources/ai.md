# Building AI Agents

**Notes**:

- Switch to vscode.
- Use jupyter/marimo notebooks(can use from vscode too).
- Don't use old python idioms.
- Use async python everywhere.
- Prefer generators, comprehensions. Avoid lambda expressions and loops where possible.
- Always use strict mode in your python typechecker.
- Use with statement for resources(both sync and async).

## Python

**Topics to cover**: static typing, error handling, generators, asyncio, async generators, structured concurrency

- [Fluent Python](https://www.amazon.com/Fluent-Python-Concise-Effective-Programming/dp/1492056359)
- [High Performance Python](https://www.amazon.com/dp/1098165969)
- [Pydantic Validation](https://pydantic.dev/docs/validation/latest/get-started/)

### Typing

- [Python Types Intro](https://fastapi.tiangolo.com/python-types/#list)
- [Python Type Checking (Guide)](https://realpython.com/python-type-checking/)
- [Generics](https://typing.python.org/en/latest/reference/generics.html)
- [Protocols](https://typing.python.org/en/latest/reference/protocols.html)
- [typing](https://docs.python.org/3/library/typing.html)
- [mypy docs](https://mypy.readthedocs.io/en/stable/index.html)
- [Stanford Seminar - Optional Static Typing for Python](https://www.youtube.com/watch?v=GiZKuyLKvAA)

### Async IO

- [import asyncio: Learn Python's AsyncIO](https://youtube.com/playlist?list=PLhNSoGM2ik6SIkVGXWBwerucXjgP1rHmB)
- [Concurrency and async / await](https://fastapi.tiangolo.com/async)
- [Async Programming in Python: From Generators to asyncio](https://realpython.com/python-async-features/)
- [Python's asyncio: A Hands-On Walkthrough](https://realpython.com/async-io-python/)
- High level APis section from [asyncio docs](https://docs.python.org/3/library/asyncio.html)

### devtools

- [uv](https://docs.astral.sh/uv/)
- [ruff](https://astral.sh/ruff)
- [pyright](https://microsoft.github.io/pyright/#/) or [ty](https://docs.astral.sh/ty/) or [pyrefly](https://pyrefly.org/)

## AI agents

### Recommended Path

Most resources on building AI agents assume familiarity with data analysis, machine learning, deep learning, large language models and mathematics. Start with the following course to understand basic terms used. Note that this course won't be enough, it's just a good start.

- At least chapters 1 to 3 from [AI-Assisted Statistics for Data Scientists](https://www.amazon.com/AI-Assisted-Statistics-Data-Scientists-Essential-dp-B0GK713BRM/dp/B0GK713BRM)
- Chapters 5 to 10 and 13 from [Python for Data Analysis](https://www.amazon.com/Python-Data-Analysis-Wrangling-Jupyter/dp/109810403X)
- [Neural Networks](https://www.youtube.com/watch?v=aircAruvnKk)
- [LLMs Explained: Tokens, Embeddings, Transformers and More](https://www.youtube.com/watch?v=YmLp8qe87A0)

I would highly recommend completing the following course as it covers fundamentals well. It assumes familiarity with math and deep learning. use ChatGPT to understand any math or deep learning concepts that you don't understand.

- [Stanford CS336 Language Modeling from Scratch](https://youtube.com/playlist?list=PLoROMvodv4rMqXOcazWaTUHhq-yembLCV)

Lastly, read the following book. Again some knowledge of machine learning, data analysis and mathematics will be assumed. This is the best compilation of topics on evals. Use ChatGPT to understand parts that you don't understand. This too won't be an easy book.

- [Evals for AI Engineers](https://www.amazon.com/Evals-Engineers-Systematically-Measuring-Applications/dp/B0GTYQTYDP)

### Lab

Follow it up with the following book, read and implement all of the code in this book. Use idomatic python with static typing learned above. This covers all fundamental topics, by implementing each of them from scratch, without using any frameworks like langchain.

- [Build an AI Agent (From Scratch)](https://www.amazon.com/dp/1633434613)

### Alternate Path

If  courses/books in above section are too difficult, you could use the following courses.

Following is a good starting point

- [Agentic AI - Andrew Ng](https://www.deeplearning.ai/courses/agentic-ai)

 Following cover practical aspects of building AI agents and AI evals. These are decent courses. One caveat is these use typescript instead of python.

- [Practical AI Agent Workflows](https://master.dev/courses/ai-agent-workflows/)
- [AI Agents Fundamentals, v2](https://master.dev/courses/ai-agents-v2/)

Either use ChatGPT or the following books to refer to typescript syntax/concepts

- [Programming TypeScript](https://www.amazon.com/Programming-TypeScript-Making-JavaScript-Applications/dp/1492037656)
- [Total Typescript](https://www.amazon.com/Total-Typescript-Matt-Pocock/dp/1718504160)

### Common Path

Irrespective of the path you chose above, use the following.

#### Langchain

Langchain is very popular, though not the only one. I would recommend learning langchain based tooling understrand practical aspects of building AI agents. Similar approach could be used with other frameworks too, concepts will still apply 

- [Introduction to LangChain - Python](https://academy.langchain.com/courses/foundation-introduction-to-langchain-python)
- [Introduction to LangGraph - Python](https://academy.langchain.com/courses/intro-to-langgraph)
- [Introduction to Deep Agents](https://academy.langchain.com/courses/foundation-introduction-to-deepagents)

### Courses
- [Stanford CS146S: How always-on agents work](https://www.youtube.com/watch?v=L1OBRtfPS34)
- [Stanford CS329Z Engineering AI Agents](https://youtube.com/playlist?list=PLPRcF5HR02_U)
- [CS329A Self-Improving AI Agents](https://www.youtube.com/playlist?list=PLangBM27OtEA)
- [NLP with Deep Learning](https://www.youtube.com/watch?v=DzpHeXVSC5I)

### Alternate Frameworks

- [Pydantic AI](https://pydantic.dev/docs/ai/overview/)
- [Pydantic Monty: you probably don't need a full sandbox](https://pydantic.dev/articles/pydantic-monty)
- [Building AI Applications the Pydantic Way](https://www.youtube.com/watch?v=zJm5ou6tSxk)
- [Pydantic Monty: Wild LLMs, from tool calling to computer use](https://www.youtube.com/watch?v=47PmS-AqUS4)

### Machine Learning, Deep Learning and Mathematics

#### Machine Learning

- [The Hundred-Page Machine Learning Book](https://www.amazon.com/Hundred-Page-Machine-Learning-Book/dp/1777005477)

#### Deep Learning

- [Hands-On Machine Learning with Scikit-Learn and PyTorch](https://www.amazon.com/Hands-Machine-Learning-Scikit-Learn-PyTorch/dp/B0F2SG98Q9)
- [The Hundred-Page Language Models Book](https://www.amazon.com/Hundred-Page-Language-Models-Book-hands/dp/1778042724)
- [Deep Learning with Python](https://www.amazon.com/Learning-Python-Third-Francois-Chollet/dp/1633436586)

#### Mathematics

- [Mathematics for Machine Learning](https://www.amazon.com/Mathematics-Machine-Learning-Peter-Deisenroth/dp/110845514X)
- [Essential Math for AI](https://www.amazon.com/Essential-Math-Next-Level-Mathematics-Successful/dp/1098107632)
- [Deep Learning with Python](https://www.amazon.com/Learning-Python-Third-Francois-Chollet/dp/1633436586)

### Lower level 

- [Build an AI Agent (From Scratch)](https://www.amazon.com/Build-Agent-Scratch-Jungjun-Hur/dp/1633434613)
- [An Illustrated Guide to AI Agents](https://www.amazon.com/Illustrated-Guide-AI-Agents-Concepts/dp/B0GTYL2QSJ)
- [Build a Large Language Model (From Scratch)](https://www.amazon.com/dp/1633437167)
