# Shivam Goyal

**AI & Machine Learning · Data Science · Software Engineering**

I'm an MSc graduate in Artificial Intelligence and Data Science with research experience at the German Aerospace Center (DLR) and over four years of enterprise software development experience at Infosys.

My work has taken me from Java-based payment and government applications to Python tools for explainable AI and remote-sensing research. I like building things, but I'm equally interested in whether the results hold up: how a model is evaluated, what its explanations mean, and where it falls short.

This page brings together my public projects. Some are recent experiments; others are from my studies and are kept here to show the range of problems I've worked on.

**Based in Germany · Open to relocation**  
[LinkedIn](https://www.linkedin.com/in/shivam-goyal-850ba611a/) · [GitHub](https://github.com/Maverick0708) · [Email](mailto:gshivam0708@gmail.com)

## Featured projects

### [Explainable clustering in remote sensing — MSc thesis](https://elib.dlr.de/223968/)

**Python · Explainable AI · Remote sensing · Decision trees · Topic modelling**

Why do two pixels end up in the same cluster? In my MSc thesis with the German Aerospace Center (DLR), I used decision trees to express k-means assignments as rules about brightness, texture and edge orientation. On the UC Merced airplane subset, the greedy tree agreed with k-means on 92.78% of pixel assignments, averaged across three cross-validation folds.

I then used Latent Dirichlet Allocation (LDA) to find visual patterns that recurred across images. In one example, I traced a topic back to rules for very dark pixels with strong diagonal or vertical edges. Those rules helped me interpret the topic as shadows and dark surfaces around aircraft. I also proposed two metrics for assessing how consistently the visual words were associated with the inferred topics.

### [EdgeDocs Copilot — retrieval-augmented generation for ML documentation](https://github.com/Maverick0708/EdgeDocs-Copilot-RAG-system)

**Python · Qdrant · BM25 · Dense retrieval · Cross-encoder reranking · Ollama · Qwen 2.5**

I designed a Jupyter notebook that answers questions across the PyTorch, ONNX, ONNX Runtime, OpenCV and OpenVINO documentation. I compared keyword, dense and hybrid search, then checked whether the passages a local Qwen model cited supported each claim. One test asked whether ONNX Runtime requires an explicit execution provider. The first draft missed the CPU exception. The notebook rejected it, and the revised answer included the exception.

In the saved Colab evaluation with Qwen 2.5 7B, **6 of 8 answerable questions** produced answers that passed the automatic checks. The other two returned source excerpts, and the system declined both questions outside the indexed documentation. Each accepted answer contained just one claim, so completeness remains an open question.

[Explore the notebook and its saved results](https://github.com/Maverick0708/EdgeDocs-Copilot-RAG-system/blob/main/EdgeDocsCopilotRAG.ipynb)

### [Transformer latent-space clustering and analysis](https://github.com/Maverick0708/Transformer-Latent-Space-clustering-Analysis)

**Python · BERT · K-means · NLP**

I used BERT representations of scientific publications to explore connections between researchers who work on similar topics but have not co-authored papers. The analysis compares papers in the embedding space, groups them with k-means, and examines keywords associated with the clusters.

## Other projects

### [Stock-market time-series analysis](https://github.com/Maverick0708/Stocks-prediction-time-series-and-analysis)

**Python · Bidirectional LSTM · Time series**

An experiment in modelling stock-price sequences with a bidirectional LSTM. The repository contains the notebook and data, along with the model's reported results. It's an exploration of sequence modelling, not a trading system.

### [Image compression with autoencoders](https://github.com/Maverick0708/AutoEncoders)

**Python · TensorFlow · Keras**

I built an autoencoder to compress and reconstruct 28 × 28 images, then compared what happened as the compressed representation became smaller. At moderate compression the images remain fairly recognisable; aggressive compression introduces much more noise and detail loss.

### [US infectious-disease surveillance analysis](https://github.com/Maverick0708/Analysis-of-the-US-weekly-Nationally-Notifiable-Disease-Surveillance-Data)

**R · Data analysis · Visualisation**

An analysis of historical US disease-surveillance data from Project Tycho, with closer attention to tuberculosis and state-level patterns. I compiled historical state population figures to support comparisons relative to population size. The code, supporting data and written report are included in the repository.

### [Bioinformatics clustering — gene-based species analysis](https://github.com/Maverick0708/Visualizing-RNA-Protein-Interactions)

**Python · Clustering · Bioinformatics**

This project compares clustering approaches and groups of gene features for finding similarities between species. The repository contains two analysis notebooks and a detailed report. The repository name reflects the original project title; the linked analysis focuses on gene-based clustering.

## Research and professional experience

**German Aerospace Center (DLR) — Research Intern and Working Student (2024–2025)**  
I worked on explainable image analysis and remote-sensing research, including image preprocessing, clustering and interpretable models. I also developed **ULearn**, a Python/PyQt5 desktop tool for exploring explainable, uncertainty-aware unsupervised analysis. I co-authored the [IEEE IGARSS 2025 paper on ULearn](https://doi.org/10.1109/IGARSS55030.2025.11242525).

**Infosys — Enterprise Software Development (2017–2022)**  
I developed and maintained software for banking, payments and government workflows. My work involved Java applications, REST APIs, relational databases, Power BI, troubleshooting and Jenkins-based automation. It gave me experience working with existing systems where reliability and maintainability matter.

## Technical skills

- **Programming:** Python, Java, SQL, JavaScript, C
- **AI and data science:** scikit-learn, PyTorch, TensorFlow/Keras, clustering, computer vision, NLP, explainable AI, retrieval-augmented generation (RAG), hybrid search, reranking
- **Data and visualisation:** pandas, NumPy, Matplotlib, Power BI, Oracle, DB2
- **Software development:** Spring Boot, REST APIs, Git, Jenkins, PyQt5, Linux/Unix
- **Remote sensing:** Sentinel-2 imagery, Rasterio, GDAL, image preprocessing

## Education

**MSc, Artificial Intelligence and Data Science** — Deggendorf Institute of Technology / University of South Bohemia (2026)  
**B.Tech in CSE** — Guru Gobind Singh Indraprastha University (2017)

## Contact

I'm interested in AI/ML engineering, data science, computer vision, remote sensing and software engineering roles.

[LinkedIn](https://www.linkedin.com/in/shivam-goyal-850ba611a/) · [Email](mailto:gshivam0708@gmail.com)
