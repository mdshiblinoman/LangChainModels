# LangChainModels

This repository contains demo scripts for using various Large Language Models (LLMs), Chat Models, and Embedding Models with [LangChain](https://python.langchain.com/) and popular providers (OpenAI, Anthropic, Google, HuggingFace, etc).

## Setup Instructions

1. **Clone the repository**
	```bash
	git clone <repo-url>
	cd langchain-models
	```

2. **Install dependencies**
	It is recommended to use a virtual environment:
	```bash
	python3 -m venv venv
	source venv/bin/activate
	pip install -r requirements.txt
	```

3. **Set up API keys**
	- Create a `.env` file in the root directory.
	- Add your API keys as needed (see provider documentation):
	  ```env
	  OPENAI_API_KEY=your_openai_key
	  ANTHROPIC_API_KEY=your_anthropic_key
	  GOOGLE_API_KEY=your_google_key
	  HUGGINGFACEHUB_API_TOKEN=your_huggingface_token
	  ```

## Usage

Each script demonstrates a different model or provider. Run any script directly:

```bash
python 1.LLMs/1_llm_demo.py
python 2.ChatModels/1_chatmodel_openai.py
python 2.ChatModels/2_chatmodel_anthropic.py
python 2.ChatModels/3_chatmodel_google.py
python 2.ChatModels/4_chatmodel_hf_api.py
python 2.ChatModels/5_chatmodel_hf_local.py
python 3.EmbeddingModels/1_embedding_openai_query.py
python 3.EmbeddingModels/2_embedding_openai_docs.py
python 3.EmbeddingModels/3_embedding_hf_local.py
python 3.EmbeddingModels/4_document_similarity.py
```

## Notes
- Some models require premium access or specific API keys.
- For local HuggingFace models, ensure you have sufficient resources and the required model files will be downloaded automatically.
- See each script for specific usage and model details.

## License
MIT
