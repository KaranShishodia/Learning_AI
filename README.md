1. The Interactive Curriculums (Structured Learning)If you thrive on organized modules, 
reading materials, quizzes, and bite-sized coding labs, 
start here.
microsoft/Generative-AI-for-beginnersThe Pitch: A 21-lesson crash course built specifically to teach you how to think,
design, and build with Large Language Models (LLMs).
How it teaches you: Every single lesson has a short introductory video, 
a beautifully written README textbook chapter, 
and a corresponding code assignment in both Python and TypeScript. 
Deep Dive inside the code: You don't need an expensive computer.
The entire repo is configured for GitHub Codespaces,
meaning you can run the whole environment for free in your browser.
It teaches you:  Prompt Engineering: Structuring system instructions for reliable AI output.
RAG (Retrieval-Augmented Generation): Connecting an AI model to an external database (like private company docs)
so it can answer questions using custom data without hallucinating. 
AI Agents: Building programs where the AI can make decisions, 
plan multi-step actions, and run actual code to solve problems.
microsoft/AI-For-BeginnersThe Pitch: A massive, 12-week,
24-lesson curriculum covering the foundational math, code, 
and computer science underneath the broader AI umbrella.
How it teaches you: It relies heavily on "Sketchnotes" (visual, hand-drawn infographic summaries) alongside traditional text. 
The labs are split between PyTorch and TensorFlow, 
letting you pick your favorite framework.
Deep Dive inside the code: This is a classic academic-style syllabus.
It transitions you chronologically from "Symbolic AI" (traditional logic-based rules) 
straight into modern Deep Learning:Neural Networks: Building custom layers, 
learning backpropagation, and adjusting weights.
Computer Vision: Code labs for training Convolutional Neural Networks (CNNs) to read handwriting, 
detect objects in images, and apply artistic styles.
Natural Language Processing (NLP): Understanding tokenization and text processing long before transformers existed.
2. The "From Scratch" Architectural Masters (Deep Theory)
If you are frustrated by simply calling API commands like openai.
ChatCompletion.create() and want to understand the profound "magic" happening behind the scenes,
these repos are gold.
rasbt/LLMs-from-scratchThe Pitch: 
The official repository for Sebastian Raschka’s masterwork on building 
a GPT-like model using nothing but raw Python and PyTorch matrices. 
How it teaches you: It is a chapter-by-chapter progression. 
You do not use external wrapper libraries (no Hugging Face, no LangChain). 
You write the math components block by block.
Deep Dive inside the code: You will write the architecture from scratch,
which looks exactly like the actual systems deployed by major tech labs:
Chapter 2:
Write a Byte-Pair Encoding (BPE) text tokenizer to turn strings into numbers.  
Chapter 3: 
Program the raw attention mechanisms ($Attention(Q,K,V)$ matrices) to allow the model to track context across text.  
Chapter 5:
Set up the pre-training loops on unlabeled data so the network learns how to predict the next token.
Chapter 6 & 7:
Apply instruction-tuning and alignment (like Direct Preference Optimization) so the raw text predictor transforms into an obedient assistant like ChatGPT.
karpathy/nn-zero-to-heroThe Pitch: Code repositories tracking OpenAI co-founder Andrej Karpathy's video lectures. 
Widely considered the finest technical explanation of neural networks ever produced.How it teaches you:
Pure Jupyter Notebooks filled with code comments and blank spaces meant for you to type along with his lectures.
Deep Dive inside the code: You begin in a repository called micrograd,
writing a tiny, 100-line scalar autograd engine.
You manually calculate derivatives and gradients for single math equations,
slowly accumulating them into multi-layer perceptrons,
before expanding that exact logic out to create nanoGPT—a scaled-down version of the historic GPT-2 architecture.
3. The Engineering & Application Layer (Practical Coding)
If you already know how to write software and just want to know how to engineer production-ready apps, 
manage data pipelines, or orchestrate agent swarms.DataTalksClub/llm-zoomcampThe Pitch: A hyper-focused, 
free 10-week technical bootcamp repository dedicated exclusively to the application layer.How it teaches you: Project-based execution. 
Rather than focusing on model training, it focuses on the data systems surrounding the model. 
Deep Dive inside the code:
You will learn real-world architecture:Orchestrating vector databases (like Elasticsearch, Qdrant, or Pinecone)
to perform lightning-fast semantic search.
Evaluating AI answers utilizing frameworks like RAGAS to verify if your application's output is truthful and accurate.
Containerizing your entire AI app using Docker and tracking operations using monitoring tools.Shubhamsaboo/awesome-llm-appsThe Pitch: 
A massive cookbook of small, production-ready, cloneable application scripts.How it teaches you: Reverse-engineering.
If you want to know how to build a voice assistant,
a local document analyzer,
or an agent that scrapes the web and writes a newsletter,
you find the project folder, 
clone it, 
and run it locally.
Deep Dive inside the code: It primarily focuses on lightweight,
modern integration frameworks like Streamlit (for building front-end UIs rapidly using pure Python), 
Ollama (for running open-weight open-source models completely locally on your computer), 
and tool-use routers.

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/3ad8c51a-b9fa-4192-b306-1134340b34af" />


Created by : KARAN SHISHODIA
Software Engineer
