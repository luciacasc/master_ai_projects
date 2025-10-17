# Projects from Master's in Applied Artificial Intelligence

Welcome to my repository of projects from my Master's in AI. These exercises demonstrate the application of various machine learning algorithms to solve scientific problems, with a specific focus on computational chemistry.

The core of these projects involves predicting molecular toxicity from the SMILES dataset, exploring different methods for data representation and classification.

### Projects Overview:

1.  **Feature-Based Classification:**
    *   Utilizes the RDKit library to extract a wide range of molecular features (atomic properties, bond characteristics, functional groups).
    *   A Random Forest model is trained on these features to classify toxicity.

2.  **NLP-inspired Sequence Analysis:**
    *   Investigates tokenization techniques like **k-mers** and **SMILES Pair Encoding (SPE)**.
    *   Transforms SMILES strings into numerical vectors using **TF-IDF** for similarity analysis and classification with Random Forest and SVCs.

3.  **Graph Representation:**
    *   Uses **PyTorch Geometric (PyG)** to convert SMILES strings into graph structures, preparing the data for analysis with Graph Neural Networks.

