# TP3 — RAG Multi Modal Agentique

Pipeline : PDF (PyMuPDF) → texte + images → CLIP ViT-B-32 (espace latent commun) → ChromaDB →
recherche cosinus texte/image → `retriever_tool` → agent ReAct LangGraph (MIND = LLM, BODY = outil).

## Installation
```bash
pip install uv            # si besoin
uv sync                   # crée .venv et installe les dépendances
```

Installer Ollama (version 0.12.7 ou ultérieure), puis télécharger le modèle :
```bash
ollama pull qwen3-vl:4b
```
Démarrer Ollama avant d’exécuter le notebook. Le modèle génératif
`qwen3-vl:4b` s’exécute localement : aucune clé API ni facturation OpenAI n’est
nécessaire. Dans VS Code, ouvrir `rag_multimodal_agentique.ipynb`, choisir le
noyau `.venv`, redémarrer le noyau, puis « Run All ».

## Contenu
- `pdfs/` : document source
- `resultats_pdf/` (généré) : textes par page et images extraites
- `chroma_pdf/` (généré) : base vectorielle persistante
- Notebook : étapes 1 à 7 de l'énoncé
