# 🤖 Multi-Agent RAG-SQL Intelligence System

An advanced LLM-powered agentic system that seamlessly combines Retrieval-Augmented Generation (RAG) with SQL agents to create an intelligent chatbot capable of querying both structured and unstructured data sources.

![Project Architecture](link-to-your-architecture-diagram)

## 🌟 Overview

This project demonstrates a production-ready implementation of an AI agent system that automatically routes queries to the appropriate data source—whether that's a vector database for semantic search, a SQL database for structured queries, or web search for real-time information.

## ✨ Key Features

- **🎯 Intelligent Routing**: Automatically selects the optimal tool (RAG, SQL Agent, or Web Search) based on query intent
- **📊 Dual Database Support**: 
  - Vector databases (Chroma) for unstructured data and semantic search
  - SQL databases (SQLite/PostgreSQL) for structured data and complex analytics
- **🔍 Web Search Integration**: Falls back to internet search when local data is insufficient
- **🏗️ Agentic Architecture**: Built with LangGraph for robust state management and decision-making
- **⚡ Scalable Design**: Handles large databases efficiently with optimized query execution
- **🔌 Multi-Database Connectivity**: Easily connect to multiple data sources simultaneously
- **💬 Natural Language Interface**: Query databases using conversational language

## 🏛️ Architecture

### System Components

1. **Primary Agent (Orchestrator)**
   - Analyzes user queries
   - Routes to appropriate specialized agent
   - Manages conversation flow and memory

2. **RAG Tool**
   - Processes unstructured documents (PDF, Word, Markdown)
   - Embeddings stored in Chroma vector database
   - Semantic similarity search for relevant context

3. **SQL Agent Tool**
   - Translates natural language to SQL queries
   - Executes queries on structured databases
   - Returns formatted results with explanations

4. **Internet Search Tool**
   - Web search capability via Tavily/SerpAPI
   - Retrieves real-time information
   - Supplements local knowledge base

### Data Flow

```
User Query → Primary Agent → Tool Selection → Execution → Response Generation
                 ↓
         [Memory & Context]
                 ↓
    RAG Tool / SQL Agent / Web Search
```

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.9+
pip install -r requirements.txt
```

### Installation

*To insert after*

### Configuration

*To insert after*

## 📖 Usage

### Basic Example

*To insert after*

### Interactive Mode

*To insert after*

### API Server

*To insert after*

## 📁 Project Structure

*To insert after*

## 🎯 Use Cases

### E-commerce Analytics
- "Show me customers who purchased electronics but haven't bought in 3 months"
- "Find products with negative reviews mentioning 'quality issues'"
- "What's the average order value by customer segment?"

### Business Intelligence
- "Compare Q3 vs Q4 revenue across all regions"
- "Summarize customer feedback from last month's product launch"
- "Which products are frequently bought together?"

### Research & Documentation
- "Find all documents mentioning 'machine learning best practices'"
- "What are the system requirements in the technical specifications?"

## 🔧 Advanced Configuration

### Adding Custom Data Sources

```python
# Add new SQL database
agent.add_sql_database(
    name="inventory",
    uri="postgresql://user:pass@localhost/inventory"
)

# Add document collection
agent.add_document_collection(
    name="technical_docs",
    path="./tech_docs",
    metadata={"department": "engineering"}
)
```

### Customizing Agents

```python
# Modify SQL agent behavior
agent.configure_sql_agent(
    max_query_complexity=5,
    allowed_tables=["orders", "customers", "products"],
    timeout=30
)

# Adjust RAG parameters
agent.configure_rag(
    chunk_size=1000,
    chunk_overlap=200,
    top_k=5
)
```


## 🛠️ Technology Stack

- **LLM Framework**: LangChain, LangGraph
- **Vector Database**: Chroma
- **SQL Databases**: *To insert after*
- **Embeddings**: *To insert after*
- **LLMs**: *To insert after*
- **Web Framework**: *To insert after*

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with [LangChain](https://langchain.com/) and [LangGraph](https://langchain-ai.github.io/langgraph/)
- Vector storage powered by [Chroma](https://www.trychroma.com/)
- Inspired by production AI systems at leading tech companies

## 📧 Contact

Your Name - [@my LinkedIn](https://www.linkedin.com/in/othman-bibi/) - Othman.BIBI@emines.um6p.ma

---

