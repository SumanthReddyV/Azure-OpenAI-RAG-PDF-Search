# Azure-OpenAI-RAG-PDF-Search

## Description
A generative AI app that uses custom data (travel brochures) to ground responses using the Retrieval-Augmented Generation (RAG) pattern.

## Prerequisites & Setup

### Foundry Hub & Project
- Create a project in "East US 2" or "Sweden Central".

### Models
- **Embedding Model**: `text-embedding-ada-002` (Version: Default, Deployment Type: Global Standard, TPM: 50K).
- **Chat Model**: `gpt-4o` (Version: Latest, Deployment Type: Global Standard, TPM: 50K).

### Data
1. Download brochures from: [Brochures ZIP](https://github.com/MicrosoftLearning/mslearn-ai-studio/raw/main/data/brochures.zip).
2. Upload to Foundry Project > Data + indexes > Upload folder.

### Index
1. Create a new index named `brochures-index`.
2. Configure the following:
   - **Search Service**: Create a new Azure AI Search resource (Basic tier).
   - **Vector Settings**: Add vector search, select the `text-embedding-ada-002` deployment.
   - **Index Jobs**: Crack, chunk, embed, and register.

## Application Configuration

### File Structure
```
mslearn-ai-foundry/
└── labfiles/
    └── rag-app/
        └── python/
            ├── .env
            ├── rag-app.py
            └── requirements.txt
```

### Environment Variables (.env)
Update these placeholders with values from your Foundry project Overview and Management Center:
```
AZURE_OPENAI_ENDPOINT=demo_openai_endpoint
AZURE_OPENAI_API_KEY=demo_openai_api_key
AZURE_OPENAI_CHAT_DEPLOYMENT=gpt-4o
AZURE_OPENAI_EMBEDDING_DEPLOYMENT=text-embedding-ada-002
AZURE_AI_SEARCH_ENDPOINT=demo_search_endpoint
AZURE_AI_SEARCH_KEY=demo_search_api_key
AZURE_AI_SEARCH_INDEX=brochures-index
```

## Installation & Execution

### Clone Repo
```bash
rm -r mslearn-ai-foundry -f
git clone https://github.com/microsoftlearning/mslearn-ai-studio mslearn-ai-foundry
cd mslearn-ai-foundry/labfiles/rag-app/python
```

### Install Dependencies
```bash
python -m venv labenv
./labenv/bin/Activate.ps1
pip install -r requirements.txt openai
```

### Run Application
```bash
python rag-app.py
```

## Usage
1. Enter a query: `Where should I go on vacation to see architecture?`
   - **Result**: Response grounded in data with citations.
2. Follow up: `Where can I stay there?`
3. Type `quit` to exit.