<img src="https://raw.githubusercontent.com/vigszz/vigszz/main/assets/genai-orbit.svg" width="100%" alt="Vighnesh Sarmalkar · Generative AI Engineer · Language models, voice AI and applied ML" />

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=26&duration=3000&pause=1400&color=38BACC&center=true&vCenter=true&width=900&height=56&lines=I+build+AI+apps+for+text+and+voice.;I+run+language+models+locally+with+Ollama.;Now+exploring+how+AI+agents+choose+tools." width="100%" alt="I build AI apps for text and voice. Now exploring tool-using agents." />
</p>

<p align="center">
  <a href="https://bhavana-ai.vercel.app/"><strong>Try Bhavana 2.0 ↗</strong></a>　 /　 <a href="#engineering-projects">Engineering projects</a>　 /　 <a href="#toolkit">Toolkit</a>　 /　 <a href="https://github.com/vigszz/vigszz/tree/main/deep-learning">Notebooks</a>
</p>

I'm a final-year mechanical engineering student building **generative AI applications** in Python. I first used machine learning to predict how much noise an automotive muffler could reduce. Now I’m interested in what a model can pick up from someone’s words and voice, and how it can show the evidence behind its answer.

**Open to internships in Generative AI, NLP and machine learning.**

## Bhavana 2.0  ·  From classification to conversation

[**Live demo ↗**](https://bhavana-ai.vercel.app/)　 ·　 [Source code](https://github.com/vigszz/Bhavana-AI)　 ·　 [LangChain pipeline](https://github.com/vigszz/Bhavana-AI/blob/main/intelligence.py)　 ·　 [Model evaluation](https://github.com/vigszz/Bhavana-AI#model-results)

My first version of Bhavana predicted one of six emotions. In **Bhavana 2.0**, you can tell a story by voice or text, see where the feeling changes and ask for a rewrite in one of nine tones.

[![Bhavana 2.0 home screen with listening modes, voice recording and text input](https://raw.githubusercontent.com/vigszz/Bhavana-AI/main/docs/preview.png)](https://bhavana-ai.vercel.app/)

> **Try this with GPT enabled**  
> “I spent all morning worrying about the interview. When they called back, I couldn’t stop smiling.”  
> Look for the shift from worry to relief and check which words Bhavana highlights.

| Inside the app | How I built it |
| :--- | :--- |
| **Voice and language** | Users can review a transcript before analysis and listen to a reflection in English, Hindi, Marathi or Hinglish. |
| **Grounded responses** | LangChain splits the story into passages. Pydantic validates GPT’s structured output, and the pipeline checks quoted phrases against the original text. |
| **Local fallback** | When GPT is unavailable, a fine-tuned multilingual MiniLM model runs on CPU through ONNX Runtime and returns six emotion scores. |

**How the classifier improved**　On a 350-example synthetic challenge set, MiniLM reached **74.86% accuracy** compared with **52.57%** for my original BiGRU. This comparison covers the classifiers only.

## Engineering projects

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

## Toolkit

![OpenAI API](https://img.shields.io/badge/OpenAI%20API-147966?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-27272A?style=flat-square&logo=ollama&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-885408?style=flat-square&logo=huggingface&logoColor=white)

| Area | Tools and methods |
| :--- | :--- |
| **Generative AI** | Prompt design, structured outputs, retrieval-augmented generation (RAG), embeddings and vector stores |
| **Language and speech** | Transformers, MiniLM, ONNX Runtime, librosa, Praat Parselmouth |
| **Modeling** | Python, PyTorch, TensorFlow, Keras, scikit-learn, XGBoost |
| **APIs and deployment** | FastAPI, Pydantic, Upstash Redis, Vercel, Render, GitHub Actions |
| **Data and experiments** | NumPy, pandas, MySQL, Jupyter, Google Colab |

**Currently exploring**　How agents choose a tool, inspect its output and decide whether they have enough evidence to answer.

<details>
<summary><strong>Deep learning foundations · Five notebooks and results</strong></summary>

| Notebook | What I tested | Recorded result |
| :--- | :--- | :--- |
| [CIFAR-10](https://github.com/vigszz/vigszz/tree/main/deep-learning/cifar10) | Three CNNs with test-time augmentation | **92.93%** test accuracy |
| [Sentiment140](https://github.com/vigszz/vigszz/tree/main/deep-learning/sentiment140) | Soft voting across sentiment models | **0.7956** validation F1 |
| [Text generation](https://github.com/vigszz/vigszz/tree/main/deep-learning/character-generation) | Character-level LSTM vs. GRU | **4.913** LSTM validation perplexity |
| [MNIST](https://github.com/vigszz/vigszz/tree/main/deep-learning/mnist-autoencoders) | Denoising at Gaussian noise level 0.3 | **+7.12 dB** PSNR |
| [Customer segmentation](https://github.com/vigszz/vigszz/tree/main/deep-learning/customer-segmentation) | Self-organizing map and K-means | **8,950** customers mapped |

[Explore all five notebooks, plots and setup guides →](https://github.com/vigszz/vigszz/tree/main/deep-learning)

</details>

## GitHub activity

<p align="center">
  <a href="https://github.com/vigszz?tab=repositories"><img src="https://img.shields.io/github/stars/vigszz?style=flat-square&amp;logo=github&amp;label=Stars&amp;color=077C91" alt="GitHub stars"/></a>
  <a href="https://github.com/vigszz?tab=followers"><img src="https://img.shields.io/github/followers/vigszz?style=flat-square&amp;logo=github&amp;label=Followers&amp;color=6951BC" alt="GitHub followers"/></a>
  <a href="https://github.com/vigszz/Bhavana-AI/commits/main/"><img src="https://img.shields.io/github/last-commit/vigszz/Bhavana-AI?style=flat-square&amp;label=Bhavana%20updated&amp;color=077C91" alt="Last Bhavana commit"/></a>
</p>

<img src="https://raw.githubusercontent.com/vigszz/vigszz/output/snake-cyberpunk.svg" width="100%" alt="Animated snake tracing my GitHub contributions"/>

<p align="center"><a href="https://github.com/vigszz?tab=repositories"><strong>Browse my repositories ↗</strong></a></p>
