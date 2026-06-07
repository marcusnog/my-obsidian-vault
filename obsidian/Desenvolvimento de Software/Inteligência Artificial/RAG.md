# RAG (Retrieval-Augmented Generation)

RAG é uma técnica que melhora a precisão e confiabilidade dos LLMs, fornecendo a eles fatos recuperados de fontes externas antes que eles gerem uma resposta. Isso evita "alucinações" e permite que o modelo responda com base em dados privados ou atualizados.

## Como funciona?
1. **Ingestão de Dados**: Seus documentos (PDFs, banco de dados, wikis) são fragmentados em pequenos pedaços (Chunks).
2. **Embeddings**: Cada chunk é transformado em um vetor numérico (embedding) que representa o significado semântico do texto.
3. **Armazenamento**: Esses vetores são armazenados em um **Vector Database** (Banco de dados vetorial).
4. **Recuperação (Retrieval)**: Quando o usuário faz uma pergunta, a pergunta é transformada em vetor. O sistema busca no Vector Database os chunks mais "próximos" semanticamente à pergunta.
5. **Geração (Generation)**: O LLM recebe a pergunta original junto com os chunks recuperados como contexto, e gera uma resposta baseada unicamente naquele contexto.

## Bancos de Dados Vetoriais Comuns
- Pinecone
- Milvus
- Qdrant
- ChromaDB
- pgvector (Extensão para PostgreSQL)

## Estratégias Avançadas
- **Semantic Routing**: Roteamento da pergunta para diferentes bancos de dados ou agentes dependendo do seu significado.
- **Reranking**: Recuperar muitos chunks inicialmente (ex: 50) e usar um modelo menor para re-ordená-los do mais relevante para o menos relevante antes de passar ao LLM.
- **Graph RAG**: Mistura bancos de dados de grafos (Knowledge Graphs) com busca vetorial para entender as relações entre entidades antes de gerar a resposta.
