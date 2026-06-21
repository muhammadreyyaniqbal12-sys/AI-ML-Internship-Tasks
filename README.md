# AI-ML-Internship-Tasks (Phase 2)

## Task 1: News Topic Classifier Using BERT
- **Objective:** Fine-tune BERT to classify AG News headlines.
- **Methodology:** Tokenization, fine-tuning with Hugging Face Transformers, evaluation with accuracy/F1.
- **Results:** (Add your accuracy/F1 here)
- **Insights:** Transformer-based models outperform traditional baselines.
- [Notebook Link](phase2_task1.ipynb)

## Task 3: Multimodal Housing Price Prediction
- **Objective:** Predict housing prices using structured + image data.
- **Methodology:** CNN feature extraction, feature fusion, regression modeling.
- **Results:** (Add your MAE/RMSE here)
- **Insights:** Combining modalities improved performance.
- [Notebook Link](phase2_task3.ipynb)

## Task 4: Context-Aware Chatbot
- **Objective:** Build chatbot with context memory and RAG.
- **Methodology:** Corpus preparation, embeddings, FAISS vector store, LangChain pipeline.
- **Results:** (Add chatbot evaluation results here)
- **Insights:** Context memory significantly improves user experience.
- [Notebook Link](phase2_task4.ipynb)




# For Task 1 (BERT Classifier)
pip install transformers datasets torch scikit-learn gradio accelerate -q

# For Task 3 (Multimodal Data Fusion)
pip install torch torchvision scikit-learn pandas numpy matplotlib seaborn -q

# For Task 4 (RAG Chatbot)
pip install langchain langchain-community langchain-huggingface faiss-cpu sentence-transformers huggingface_hub -q