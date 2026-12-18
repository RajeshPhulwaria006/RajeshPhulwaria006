<div align="center">

<h1>Rajesh Phulwaria</h1>
<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=7B56F7&width=525&lines=Building+AI+systems.+Exploring+how+they+work" alt="Typing SVG" /></a>

</div>

**AI/ML Developer in Progress • AI Systems Engineering • Deep Learning & Research • Open-Source Contributor**

I'm a BCA student working toward becoming an AI/ML engineer. I'm interested in understanding how intelligent systems work—not just using models, but learning the mathematics behind them and the engineering needed to put them into practice.

I learn best by building things: implementing algorithms, experimenting with neural networks, developing API-driven applications, and exploring how to make software more reliable and scalable.

## 🚀 What I'm Working On

- **Deep Learning:** Neural networks, optimization, PyTorch, and model training
- **AI Engineering:** LLM applications, NLP, retrieval-augmented generation (RAG), and AI-powered tools
- **Backend Engineering:** REST APIs, FastAPI, Go, databases, and authentication
- **Systems Engineering:** Docker, Linux, deployment, API reliability, and system design fundamentals
- **AI Research:** Exploring model behavior, testing architectures, and investigating research questions
- **Open Source:** Learning through collaboration and contributing to real-world projects

## 🧰 Technologies I Use

<details>
<summary>💻 <b>Languages</b></summary>
<br>
<a href="https://www.python.org/"><img src="https://skillicons.dev/icons?i=python" height="40" alt="Python" /></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img src="https://skillicons.dev/icons?i=javascript" height="40" alt="JavaScript" /></a>
<a href="https://isocpp.org/"><img src="https://skillicons.dev/icons?i=cpp" height="40" alt="C++" /></a>
</details>

<details>
<summary>🤖 <b>AI / Machine Learning</b></summary>
<br>
<a href="https://pytorch.org/"><img src="https://skillicons.dev/icons?i=pytorch" height="40" alt="PyTorch" /></a>
<a href="https://www.tensorflow.org/"><img src="https://skillicons.dev/icons?i=tensorflow" height="40" alt="TensorFlow" /></a>
<a href="https://scikit-learn.org/"><img src="https://skillicons.dev/icons?i=sklearn" height="40" alt="scikit-learn" /></a>

<a href="https://numpy.org/">
  <img src="https://cdn.simpleicons.org/numpy/013243" height="40" alt="NumPy" />
</a>
<a href="https://pandas.pydata.org/">
  <img src="https://cdn.simpleicons.org/pandas/150458" height="40" alt="Pandas" />
</a>

</details>

<details>
<summary>⚙️ <b>Backend & Development Tools</b></summary>
<br>
<a href="https://fastapi.tiangolo.com/"><img src="https://skillicons.dev/icons?i=fastapi" height="40" alt="FastAPI" /></a>
<a href="https://expressjs.com/"><img src="https://skillicons.dev/icons?i=express" height="40" alt="Express.js" /></a>
<a href="https://www.mongodb.com/"><img src="https://skillicons.dev/icons?i=mongodb" height="40" alt="MongoDB" /></a>
<a href="https://git-scm.com/"><img src="https://skillicons.dev/icons?i=git" height="40" alt="Git" /></a>
<a href="https://github.com/"><img src="https://skillicons.dev/icons?i=github" height="40" alt="GitHub" /></a>
<a href="https://www.docker.com/"><img src="https://skillicons.dev/icons?i=docker" height="40" alt="Docker" /></a>
</details>

## 📌 Featured Projects
### 🧠 ADAM — Artificially Designed Autonomous Mind
Built a Transformer-based language model from scratch in PyTorch to explore autoregressive next-token prediction, attention mechanisms, and language-model training

- Architecture: Decoder-only Transformer with causal self-attention, multi-head attention, feed-forward layers, residual connections, and LayerNorm.
- Model Configuration: 1.134M parameters, 2 Transformer layers, 4 attention heads, embedding dimension of 64, context length of 32 tokens, and dropout of 0.1.
- Training Pipeline: PyTorch-based training using AdamW optimization, cross-entropy loss, gradient clipping, and train/validation splits on a word-and-punctuation-tokenized Tiny Shakespeare corpus.
- Autoregressive Generation: Generates text sequentially using learned next-token probabilities, with a saved model checkpoint and configurable training settings.

### 🏢 N.P associates
Developed a finance website for N.P Associates to showcase financial and loan-related services.

- Built a responsive user interface using modern web technologies.
- Organized services into categories like home loans, business loans, personal loans, and vehicle loans.
- Implemented backend APIs to manage and retrieve service information.
- Designed a bilingual interface supporting both English and Hindi for better accessibility.

### 🩺 Triage — Smart OPD Patient Prioritisation 
Developed a healthcare triage prototype during a hackathon to prioritise OPD patients by urgency rather than relying solely on first-come, first-served tokens.

- Built an explainable, rule-based triage engine that classifies patients into Immediate, Soon, and Routine priority levels using reported symptoms and available vital signs.
- Implemented a live staff dashboard for patient registration, priority-based queue management, and consultation status tracking.
- Added nurse-controlled priority overrides with mandatory clinical justifications, along with an audit trail and CSV export for accountability.
- Integrated PostgreSQL persistence with a local write-ahead-log storage fallback, using Next.js 16, React 19, TypeScript, and Tailwind CSS.

### 🏥 Patient Data Management API
A patient-record management application with a FastAPI backend and a lightweight Streamlit interface.

- Built REST endpoints to create, retrieve, update, and delete patient records.
- Used Pydantic for request and response validation.
- Containerized the application with Docker.
- Deployed the backend on AWS EC2 and connected it to the Streamlit frontend.
- Gained practical experience with Linux, networking, ports, and deployment workflows.

### ⚖️ Niyamit — Packaged Commodities Compliance System
A team project developed for **Smart India Hackathon problem statement 26034**, focused on packaged-commodity compliance.

- Built an OCR pipeline to extract declarations from product labels and images.
- Used structured extraction and NLP-based processing to organize important package information.
- Developed a rule-based compliance engine aligned with the Legal Metrology (Packaged Commodities) Rules, 2011.
- Added checks for declarations such as MRP, net quantity, and manufacturer/packer details.
- Contributed to OCR, NLP, rule-engine, structured-extraction, and system-evaluation work.

### 🤖 Jarvis AI Assistant
A Python-based personal AI assistant integrating **LangChain, Groq-hosted LLMs, and practical desktop automation** with persistent conversation history and voice responses.

- Integrates a LangChain agent with a Groq-hosted language model for conversational AI and tool-assisted requests.
- Retrieves recent news through a custom WorldNewsAPI tool.
- Automates website opening and playlist-based music selection using predefined Python commands.
- Stores and retrieves recent conversations using SQLite for contextual interactions across runs.
- Converts assistant responses into speech using `pyttsx3`.
- Uses environment variables to manage API credentials and maintains a modular structure for extensibility.

### 🧠 LSTM Language Model
A next-word prediction model implemented in PyTorch to explore sequence modelling and language generation.

- Builds a vocabulary and preprocessing pipeline.
- Includes tokenization and an embedding layer.
- Uses an LSTM architecture to predict the next word.
- Covers the training and evaluation workflow.

### 🧪 Foundational AI Lab
A learning and experimentation repository for exploring AI concepts from the ground up.

Topics include machine learning, deep learning, neural networks, CNNs, optimization, mathematical intuition, PyTorch implementations, and experimental notebooks.

**My learning loop:** Theory → Mathematics → Implementation → Experimentation → Intuition

### 🌐 Personal Portfolio
A lightweight website for sharing my projects, technical interests, and learning journey.

### 🎮 Snake Game
A classic Snake game built with Python and Pygame. It helped me practise game loops, rendering, collision detection, and event-driven programming.

## 📄 Research

### Experimental Study on the Controlled Gradient-Flow Ablation
An empirical investigation of controlled gradient-flow interventions in deep neural network training, examining their effects on gradient propagation and optimization behavior..

The work explores:
- Sigmoid, Tanh and ReLU activations
- He, Xavier initialization
- 4, 8, 16, 32 depth of networks
- Gradient flow ablation

**Publication:** [![DOI](https://zenodo.org/badge/DOI/10.5281//zenodo.24053276.svg)](https://doi.org/10.5281/zenodo.24053276)

### Experimental Study on the Vanishing Gradient Problem
An experimental study using PyTorch to investigate vanishing gradients in deep neural networks.

The work explores:
- Sigmoid and ReLU activations
- SGD and Adam optimizers
- Weight initialization
- Gradient flow and training stability

**Publication:** [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19351203.svg)](https://doi.org/10.5281/zenodo.19351203)

## 🌱 Currently Learning

- Transformers and self-attention
- Vision Transformers (ViTs)
- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- Agentic AI systems
- AI system design

## 🎯 Interests and Goals

I'm interested in machine learning, deep learning, NLP, LLMs, AI agents, and open-source AI. Over time, I'd like to build useful AI applications, contribute to open-source projects, publish machine-learning research, and pursue research opportunities in deep learning and LLMs.

## 🌐 Connect With Me

- **Portfolio:** [![Portfolio](https://img.shields.io/badge/portfolio-8A2BE2)](https://rajeshphulwaria-portfolio.netlify.app/)
- **LinkedIn:** [![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rajesh-phulwaria-b61093315/)
- **Instagram:** [![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://instagram.com/rajesh_phulwaria1.5/)
- **Email:** [![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:phulwariarajesh152@gmail.com)

---

## 💻 Tech Stack

![C++](https://img.shields.io/badge/C++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens)
![Next.js](https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-%23white.svg?style=for-the-badge&logo=opencv&logoColor=white)
![React](https://img.shields.io/badge/React-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![SQLite](https://img.shields.io/badge/SQLite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=for-the-badge&logo=keras&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=matplotlib&logoColor=black)
![NumPy](https://img.shields.io/badge/NumPy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit-learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-%230C55A5.svg?style=for-the-badge&logo=scipy&logoColor=white)
![Git](https://img.shields.io/badge/Git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

## 📊 GitHub Stats

![](https://github-readme-stats.shion.dev/api?username=RajeshPhulwaria006&theme=dark&hide_border=false&include_all_commits=false&count_private=false)
![](https://streak-stats.demolab.com/?user=RajeshPhulwaria006&theme=dark&hide_border=false)
![](https://github-readme-stats.shion.dev/api/top-langs/?username=RajeshPhulwaria006&theme=dark&hide_border=false&include_all_commits=false&count_private=false&layout=compact)

### ✍️ A Bit of Developer Inspiration

![](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=dark)
