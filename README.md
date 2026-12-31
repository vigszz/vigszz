<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=30&duration=3000&pause=1000&color=00F5FF&width=900&height=60&lines=Hey%2C+I'm+Vighnesh+%F0%9F%91%8B;AI+Engineer+%E2%9A%A1;I+build+models+for+text+and+images;From+Python+notebooks+to+live+AI+apps;Now+learning+Agentic+AI+%F0%9F%A4%96" alt="Hey, I'm Vighnesh 👋 · AI Engineer" width="100%" />

<img width="100%" src="https://raw.githubusercontent.com/vigszz/vigszz/main/assets/profile-wave.svg" alt="Vighnesh Sarmalkar · AI Engineer · Machine learning, NLP and computer vision" />

<p align="center">
  <a href="#featured-apps"><strong>Live apps</strong></a>　 /　 <a href="#tech-stack"><strong>Tech stack</strong></a>　 /　 <a href="https://github.com/vigszz/vigszz/tree/main/deep-learning"><strong>Deep learning notebooks</strong></a>　 /　 <a href="#github-activity"><strong>GitHub activity</strong></a>
</p>

I'm **Vighnesh**, a mechanical engineering student building AI applications in Python. My latest project, **[Bhavana 2.0](https://bhavana-ai.vercel.app/)**, explores how emotion changes across a story told through text or voice. I’ve also used simulation data to model noise reduction in automotive mufflers.

**Currently learning**　Agentic AI, with a focus on how agents choose tools and carry out multi-step tasks.  
**Completed**　Generative AI and retrieval-augmented generation (RAG).  
**Open to**　AI engineering and machine learning internships.

## Featured apps

### Bhavana 2.0 · Emotion analysis for text and voice

[**Try the live demo ↗**](https://bhavana-ai.vercel.app/)　·　[Source code](https://github.com/vigszz/Bhavana-AI)　·　[Model comparison](https://github.com/vigszz/Bhavana-AI#model-results)

[![Bhavana 2.0, a voice and text reflection app](https://raw.githubusercontent.com/vigszz/Bhavana-AI/main/docs/preview.png)](https://bhavana-ai.vercel.app/)

Choose **A small win**, enable **Use GPT**, and see how nervousness can turn into pride. Explore the phrases behind each emotion, listen to a reflection or rewrite a message in a different tone.

I built the GPT workflow with LangChain and FastAPI. When GPT is unavailable, a fine-tuned MiniLM model runs on CPU. On a 350-example synthetic challenge set, the deployed MiniLM classifier reached **74.86% accuracy**, up from **52.57%** for my original BiGRU.

`OpenAI` `LangChain` `FastAPI` `ONNX Runtime` `Redis` `Vercel`

### More projects

<table>
<tr>
<td valign="top" width="50%">
<a href="https://thermooptima-lakshya.vercel.app/"><img src="https://raw.githubusercontent.com/vigszz/vigszz/main/assets/thermooptima.svg" width="100%" alt="ThermoOptima · Steam optimisation"/></a>
<p>Explore how reusing heat cuts steam demand. In the 6 m² simulation, two preheaters used <strong>30.36% less fresh steam</strong> than flash recovery alone.</p>
<p><code>SciPy</code> <code>scikit-learn</code> <code>FastAPI</code></p>
<a href="https://thermooptima-lakshya.vercel.app/"><strong>Try ThermoOptima ↗</strong></a>　·　<a href="https://github.com/vigszz/ThermoOptima">Source code</a>
</td>
<td valign="top" width="50%">
<a href="https://mansik-3.onrender.com/"><img src="https://raw.githubusercontent.com/vigszz/vigszz/main/assets/mansik.svg" width="100%" alt="Mansik · Student survey regression"/></a>
<p>Explore predicted well-being scores from student survey data. My random forest reached a test R² of <strong>0.878</strong> versus 0.745 for linear regression.</p>
<p><code>scikit-learn</code> <code>pandas</code> <code>FastAPI</code></p>
<a href="https://mansik-3.onrender.com/"><strong>Try Mansik ↗</strong></a>　·　<a href="https://github.com/vigszz/Mansik">Source code</a>
</td>
</tr>
</table>

## Tech stack

**Generative AI & retrieval**

![OpenAI API](https://img.shields.io/badge/OpenAI%20API-147966?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-27272A?style=flat-square&logo=ollama&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-885408?style=flat-square&logo=huggingface&logoColor=white)

Retrieval-augmented generation (RAG) · Local LLM inference with Ollama · Structured outputs with Pydantic

**Text & speech**

![Transformers](https://img.shields.io/badge/Transformers-514999?style=flat-square) ![MiniLM](https://img.shields.io/badge/MiniLM-443880?style=flat-square) ![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-215C85?style=flat-square) ![librosa](https://img.shields.io/badge/librosa-226A72?style=flat-square) ![Praat Parselmouth](https://img.shields.io/badge/Praat%20Parselmouth-55516B?style=flat-square)

**Machine learning & deep learning**

![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-C03924?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-B95000?style=flat-square&logo=tensorflow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-B51B2B?style=flat-square&logo=keras&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-225D81?style=flat-square&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-334155?style=flat-square&logo=python&logoColor=white)

**Data & experimentation**

![NumPy](https://img.shields.io/badge/NumPy-174C76?style=flat-square&logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-401B70?style=flat-square&logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-B84916?style=flat-square&logo=jupyter&logoColor=white) ![Google Colab](https://img.shields.io/badge/Google%20Colab-86530A?style=flat-square&logo=googlecolab&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-176686?style=flat-square&logo=mysql&logoColor=white)

**APIs & deployment**

![FastAPI](https://img.shields.io/badge/FastAPI-00786F?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-B51D57?style=flat-square&logo=pydantic&logoColor=white) ![Git](https://img.shields.io/badge/Git-BB3820?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-195ECC?style=flat-square&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-161622?style=flat-square&logo=vercel&logoColor=white) ![Upstash Redis](https://img.shields.io/badge/Upstash%20Redis-18695A?style=flat-square&logo=upstash&logoColor=white) ![Render](https://img.shields.io/badge/Render-162238?style=flat-square&logo=render&logoColor=white)

## Deep learning experiments

| Notebook | What I tested | Recorded result |
| :--- | :--- | :--- |
| [CIFAR-10](https://github.com/vigszz/vigszz/tree/main/deep-learning/cifar10) | Three CNNs with test-time augmentation | **92.93%** test accuracy |
| [Sentiment140](https://github.com/vigszz/vigszz/tree/main/deep-learning/sentiment140) | Soft voting across sentiment models | **0.7956** validation F1 |
| [Text generation](https://github.com/vigszz/vigszz/tree/main/deep-learning/character-generation) | Character-level LSTM vs. GRU | **4.913** LSTM validation perplexity |
| [MNIST](https://github.com/vigszz/vigszz/tree/main/deep-learning/mnist-autoencoders) | Denoising at Gaussian noise level 0.3 | **+7.12 dB** PSNR |
| [Customer segmentation](https://github.com/vigszz/vigszz/tree/main/deep-learning/customer-segmentation) | Self-organizing map and K-means | **8,950** customers mapped |

[Explore all five notebooks, plots and setup guides →](https://github.com/vigszz/vigszz/tree/main/deep-learning)

## GitHub activity

<p align="center">
  <a href="https://github.com/vigszz?tab=repositories"><img src="https://img.shields.io/github/stars/vigszz?style=flat-square&amp;logo=github&amp;label=Stars&amp;color=077C91" alt="GitHub stars"/></a>
  <a href="https://github.com/vigszz?tab=followers"><img src="https://img.shields.io/github/followers/vigszz?style=flat-square&amp;logo=github&amp;label=Followers&amp;color=6951BC" alt="GitHub followers"/></a>
  <a href="https://github.com/vigszz/Bhavana-AI/commits/main/"><img src="https://img.shields.io/github/last-commit/vigszz/Bhavana-AI?style=flat-square&amp;label=Bhavana%20updated&amp;color=077C91" alt="Last Bhavana commit"/></a>
</p>

<img src="https://raw.githubusercontent.com/vigszz/vigszz/output/snake-cyberpunk.svg" width="100%" alt="Animated snake tracing my GitHub contributions"/>

<p align="center"><a href="https://github.com/vigszz?tab=repositories"><strong>Browse my repositories ↗</strong></a></p>
