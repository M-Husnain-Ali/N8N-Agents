# N8N Agents (AI Automation) 🤖

## Overview 📝

A sophisticated collection of AI-powered automation workflows built with n8n that seamlessly integrates Gmail, Google Drive, and Notion to create an intelligent productivity ecosystem. This system enables automated email categorization, document-based RAG chatbot functionality, and intelligent e-commerce assistance for enhanced workflow efficiency and smart information retrieval.

## System Architecture 📊

The system implements three interconnected AI automation workflows with the following key components:
- Gmail real-time monitoring and processing pipeline
- Google Drive document synchronization and RAG implementation
- Notion database triggers with intelligent response generation
- Vector database integration for semantic search
- Cross-platform e-commerce intelligence

## Key Features ✨

- **Real-time Email Intelligence**: Automated Gmail monitoring with AI-powered categorization
- **Document RAG System**: Intelligent question-answering from Google Drive documents
- **E-commerce Assistant**: Multi-platform product search and recommendations
- **Vector Search Integration**: Semantic search across all stored content
- **Zero-latency Triggers**: Instant response to database and email updates
- **Cross-platform Compatibility**: Seamless integration across multiple services

## 📁 Project Structure

```
N8N-Agents/
├── Gmail/
│   ├── gmail_attachment_workflow.json
│   └── qa_chain.json
├── Google Drive/
│   ├── google_drive_rag_agent.json
│   └── rag.json
├── Notion/
│   ├── notion_ai_agent.json
│   └── chat_model.json
└── README.md
```

## Technical Specifications 🛠️

### Core Workflow Components

| Workflow | Primary Function | Key Technologies | Output |
|----------|-----------------|------------------|---------|
| Gmail AI Agent | Email Processing & Q&A | OpenAI, Pinecone, Supabase | Vector-searchable email database |
| Google Drive RAG | Document Intelligence | PDF Extraction, RAG, Vector DB | Document-based chatbot |
| Notion E-commerce | Product Intelligence | Multi-platform APIs, Memory | Smart product recommendations |

### System Requirements

#### Infrastructure Components
- **n8n Platform**: Self-hosted or cloud instance
- **Vector Database**: Pinecone for semantic search
- **Storage Backend**: Supabase for metadata management
- **AI Models**: OpenAI GPT models and embeddings
- **Authentication**: OAuth2 for Google services, API tokens

#### Processing Capabilities
- **Email Processing**: 1-minute polling intervals with attachment support
- **Document Processing**: PDF extraction with chunked vectorization
- **Real-time Triggers**: Instant Notion database monitoring
- **Multi-platform Search**: Amazon, AliExpress, Walmart, eBay integration

## Workflow Details 🔄

### 1. Gmail AI Agent
**Files:** `Gmail/gmail_attachment_workflow.json`, `Gmail/qa_chain.json`

**Processing Pipeline:**
```
Gmail Trigger → Attachment Detection → Content Extraction → 
Vector Embedding → Pinecone Storage → Q&A Interface
```

**Core Features:**
- OAuth2-authenticated Gmail monitoring
- Intelligent attachment processing (PDF, documents)
- Vector database integration for semantic search
- Natural language querying interface
- Metadata storage in Supabase

### 2. Google Drive RAG Agent
**Files:** `Google Drive/google_drive_rag_agent.json`, `Google Drive/rag.json`

**Processing Pipeline:**
```
Drive Monitor → File Detection → PDF Extraction → 
Text Chunking → Vector Embedding → RAG Implementation
```

**Core Features:**
- Automated folder monitoring and synchronization
- Advanced PDF text extraction and processing
- Chunked document vectorization for optimal retrieval
- OpenAI o3-mini model integration
- Intelligent document-based question answering

### 3. Notion AI Agent
**Files:** `Notion/notion_ai_agent.json`, `Notion/chat_model.json`

**Processing Pipeline:**
```
Notion Trigger → Content Analysis → Product Search → 
Multi-platform Query → Response Generation → Page Update
```

**Core Features:**
- Real-time Notion database monitoring
- Specialized e-commerce intelligence system
- Multi-platform product search and comparison
- Conversation memory and context maintenance
- Automated response generation and page updates

## Prerequisites 📋

### Software Requirements
- **n8n Platform** (Required to run and manage automation workflows)
  - Self-hosted instance or n8n Cloud subscription
  - Minimum version: 1.0+ recommended
  - Docker/Node.js environment for self-hosted setup

### Service Dependencies
- **OpenAI API** - GPT models and embedding generation
- **Pinecone** - Vector database for semantic search operations
- **Google Cloud Console** - Gmail and Drive API access
- **Notion Workspace** - Database integration and triggers
- **Supabase** - Metadata storage and management

### API Configuration Requirements

| Service | Required Credentials | Purpose |
|---------|---------------------|---------|
| OpenAI | API Key | Language models and embeddings |
| Pinecone | API Key + Index Name | Vector storage and retrieval |
| Google OAuth2 | Client ID + Secret | Gmail/Drive authentication |
| Notion | Integration Token | Database access and monitoring |
| Supabase | Project URL + API Key | Metadata storage backend |

## Project Files 🗂️

- `Gmail/gmail_attachment_workflow.json` - Gmail monitoring and processing workflow
- `Gmail/qa_chain.json` - Email question-answering chain implementation
- `Google Drive/google_drive_rag_agent.json` - Document processing and RAG workflow
- `Google Drive/rag.json` - Document retrieval and answer generation chain
- `Notion/notion_ai_agent.json` - E-commerce assistant with Notion triggers
- `Notion/chat_model.json` - Chat model configuration for Notion integration
- `README.md` - Comprehensive project documentation and setup guide

## Installation & Setup 🔧

1. **Platform Setup**
   - Install n8n on your system or use n8n Cloud
   - Access your n8n instance via web interface
   - Verify all required node packages are available

2. **Workflow Import**
   ```
   Import Process:
   1. Navigate to Workflows → Import from File
   2. Select each JSON file from project directories
   3. Verify successful import and node connectivity
   4. Review workflow structure and dependencies
   ```

3. **Credential Configuration**
   ```
   Required Credentials Setup:
   - OpenAI: API Key configuration
   - Pinecone: API Key + Index creation ("husnain")
   - Google OAuth2: Client credentials + API enabling
   - Notion: Integration token + database permissions
   - Supabase: Project URL + API key + table setup
   ```

4. **System Configuration**
   ```
   Configuration Updates:
   - Update Pinecone index names to match your setup
   - Configure Google Drive folder IDs for monitoring
   - Set correct Notion database IDs
   - Verify Supabase table schema alignment
   ```

5. **Testing & Validation**
   - Execute individual workflow components
   - Verify API connections and authentication
   - Test end-to-end functionality
   - Monitor execution logs for errors

## Usage Instructions 💻

1. **System Activation**
   - Enable all imported workflows in n8n dashboard
   - Verify credential authentication status
   - Monitor initial execution logs for any issues

2. **Gmail AI Agent Operation**
   ```
   Automatic Process:
   1. System monitors Gmail every minute
   2. Processes new emails and attachments
   3. Stores content in vector database
   4. Enables natural language querying
   ```

3. **Google Drive RAG Usage**
   ```
   Document Processing:
   1. Add PDF files to configured Drive folder
   2. System automatically detects and processes
   3. Content becomes queryable via RAG interface
   4. Ask questions about document content
   ```

4. **Notion E-commerce Assistant**
   ```
   Query Process:
   1. Update Notion database page with product query
   2. AI processes request automatically
   3. Searches across multiple platforms
   4. Returns formatted recommendations
   ```

## Query Examples 🔍

### Gmail Intelligence Queries
```
"What emails did I receive about project updates this week?"
"Show me all emails containing financial attachments"
"Summarize meeting notes from client communications"
"Find emails related to budget discussions"
```

### Document RAG Queries
```
"What are the main findings in the research papers?"
"Explain the methodology used in project documentation"
"Summarize key points from the technical specifications"
"Find information about implementation timelines"
```

### E-commerce Assistant Queries
```
"Best budget smartphones under $300"
"Gaming laptops with RTX 4060 graphics"
"Wireless headphones with active noise cancellation"
"Affordable smart home devices for beginners"
```

## Troubleshooting 🔍

Common issues and solutions:

- **Authentication Failures**: Verify all API credentials are correctly configured
- **Vector Database Errors**: Check Pinecone index configuration and capacity limits
- **Workflow Timeouts**: Adjust polling intervals and processing batch sizes
- **Memory Issues**: Monitor vector storage usage and implement cleanup routines
- **File Processing Errors**: Verify file format compatibility and size limits
- **Integration Failures**: 
  - Test individual API connections in isolation
  - Check rate limiting and quota restrictions
  - Verify webhook endpoints and triggers

## Contributing 🤝

Contributions are welcome! Please follow these steps:

1. Fork the repository from [GitHub](https://github.com/M-Husnain-Ali/N8N-Agents)
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Test your workflow modifications thoroughly
4. Commit your changes (`git commit -m 'Add amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request with detailed description

## License 📄

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contributors 👥

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/M-Husnain-Ali">
        <img src="https://github.com/M-Husnain-Ali.png" width="100px;" alt="M. Husnain Ali"/><br />
        <sub><b>M. Husnain Ali</b></sub>
      </a><br />
      <sub>Project Lead & Developer</sub>
    </td>
  </tr>
</table>

## Contact 📞

For support or inquiries:
- 📧 Email: m.husnainali.work@gmail.com
- 🌐 GitHub: [@M-Husnain-Ali](https://github.com/M-Husnain-Ali)
- 🔗 Repository: [N8N-Agents](https://github.com/M-Husnain-Ali/N8N-Agents)

## Acknowledgments 🌟

- Thanks to the [n8n community](https://n8n.io/) for providing the automation platform
- OpenAI team for advanced language models and embedding capabilities
- Pinecone for vector database infrastructure
- All contributors who have helped with testing and improvements

---
<div align="center">
  <i>Built with ❤️ using n8n, OpenAI, and modern AI technologies</i>
</div> 