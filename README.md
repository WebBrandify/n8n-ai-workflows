# 🔧 n8n AI Workflows

> Production-ready workflow templates for AI automation with n8n, OpenRouter, and Claude API

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![n8n](https://img.shields.io/badge/n8n-Workflow%20Templates-orange.svg)]()
[![Built with AI](https://img.shields.io/badge/Built%20with-AI-purple.svg)]()

**Created by:** [WebBrandify](https://webbrandify.com) | **Builder:** Rohit Sharma

---

## 🌟 Overview

This repository contains **battle-tested n8n workflow templates** for AI automation, extracted from production systems serving real business operations at WebBrandify.

These aren't theoretical examples — they're **proven workflows** that:
- ✅ Run in production environments
- ✅ Serve actual clients and business operations  
- ✅ Have been refined through real-world usage
- ✅ Handle edge cases and errors gracefully

---

## 📦 What's Inside

### **🎯 Lead Generation Workflows**
- Web scraping and data extraction
- AI-powered lead qualification
- Contact enrichment automation
- Intent signal detection

### **💬 Outreach Automation**
- Multi-channel message personalization
- AI-driven email generation
- Follow-up sequence automation
- Response classification and routing

### **📝 Content Generation**
- SEO content automation
- Social media post generation
- Blog article workflows
- Multi-language content creation

### **🤖 Multi-Agent Orchestration**
- Agent coordination patterns
- Task delegation workflows
- State management templates
- Error handling strategies

---

## 🏗️ Architecture Patterns

### **Pattern 1: AI-First Workflow**
```mermaid
flowchart LR
    A[Trigger] --> B[Data Collection]
    B --> C[AI Processing]
    C --> D[Result Validation]
    D --> E[Action/Output]
    
    style C fill:#9B59B6,color:#fff
    style D fill:#2ECC71,color:#fff
```

**Use for:** Content generation, personalization, classification

### **Pattern 2: Multi-Agent Coordination**
```mermaid
flowchart TD
    A[Main Workflow] --> B[Agent Router]
    B --> C[Research Agent]
    B --> D[Writing Agent]
    B --> E[QA Agent]
    C --> F[Result Aggregator]
    D --> F
    E --> F
    F --> G[Final Output]
    
    style B fill:#E74C3C,color:#fff
    style C fill:#9B59B6,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#E67E22,color:#fff
```

**Use for:** Complex tasks requiring specialized agents

### **Pattern 3: Human-in-the-Loop**
```mermaid
flowchart LR
    A[AI Processing] --> B{Confidence Check}
    B -->|High| C[Auto-Execute]
    B -->|Low| D[Human Review]
    D --> E[Manual Decision]
    E --> F[Execute]
    C --> G[Log Result]
    F --> G
    
    style A fill:#9B59B6,color:#fff
    style D fill:#F39C12,color:#fff
```

**Use for:** High-stakes decisions, quality control

---

## 🚀 Quick Start

### **Prerequisites:**
```bash
- n8n (v1.0.0+)
- OpenRouter API key
- Claude API key (optional)
- Node.js 18+
```

### **Installation:**

**1. Clone Repository:**
```bash
git clone https://github.com/WebBrandify/n8n-ai-workflows
cd n8n-ai-workflows
```

**2. Import Workflow:**
- Open n8n
- Go to **Workflows** → **Import from File**
- Select workflow JSON from `/workflows/` folder
- Configure credentials

**3. Configure API Keys:**
```bash
# Add to n8n credentials:
- OpenRouter API Key
- Claude API Key (if using direct integration)
- Google Sheets/Airtable credentials
```

**4. Test Workflow:**
- Click **Execute Workflow**
- Monitor execution in n8n UI
- Check output nodes for results

---

## 📚 Workflow Catalog

### **1. AI Lead Qualification Pipeline**

**File:** `workflows/lead-generation/ai-lead-qualifier.json`

**What it does:**
- Scrapes business websites
- Extracts key information
- AI scores lead quality (0-100)
- Enriches contact data
- Outputs qualified leads to Google Sheets

**AI Model:** Claude Sonnet 4  
**Average Runtime:** 45 seconds per lead  
**Accuracy:** 73% qualification accuracy  

**Key Nodes:**
- HTTP Request (web scraping)
- OpenRouter AI (qualification)
- Google Sheets (output)
- Error handling & retry logic

---

### **2. Personalized Outreach Generator**

**File:** `workflows/outreach-automation/personalized-outreach.json`

**What it does:**
- Reads lead data from Google Sheets
- Researches prospect context
- Generates personalized messages
- Outputs email/LinkedIn/WhatsApp versions
- Tracks generation in CRM

**AI Model:** Claude Sonnet 4  
**Output:** Multi-channel messages  
**Performance:** 40% higher response rate  

**Key Nodes:**
- Google Sheets Trigger
- AI Personalization Engine
- Message Template Builder
- Multi-channel Output Router

---

### **3. SEO Content Automation**

**File:** `workflows/content-generation/seo-content-pipeline.json`

**What it does:**
- Keyword research automation
- Content outline generation
- Full article writing
- On-page SEO optimization
- WordPress/CMS publishing

**AI Model:** Claude Sonnet 4 + GPT-4  
**Output:** 1500+ word SEO articles  
**Cost:** ~₹50 per article  

**Key Nodes:**
- Keyword Research API
- AI Content Generator
- SEO Analyzer
- WordPress Publisher

---

### **4. Multi-Agent Coordination System**

**File:** `workflows/multi-agent/agent-orchestrator.json`

**What it does:**
- Routes tasks to specialized agents
- Coordinates agent communication
- Manages state across agents
- Aggregates results
- Handles failures gracefully

**Agents:** OpenClaw + Paperclip + Codex  
**Pattern:** Task decomposition → Parallel execution → Result synthesis  

**Key Nodes:**
- Agent Router (task classification)
- Parallel Processing Branches
- Result Aggregator
- State Management Database

---

### **5. Website Analysis & Redesign Trigger**

**File:** `workflows/content-generation/website-analyzer.json`

**What it does:**
- Crawls client website
- AI analyzes design & content
- Generates improvement recommendations
- Creates redesign brief
- Triggers design workflow

**AI Model:** Claude Sonnet 4  
**Analysis Time:** ~2 minutes  
**Output:** Comprehensive redesign brief  

---

## 🛠️ n8n + AI Best Practices

### **1. Error Handling**
```javascript
// Always wrap AI calls in try-catch
try {
  const response = await openRouterCall();
  return response;
} catch (error) {
  // Fallback to simpler model or human review
  return { error: true, fallback: true };
}
```

### **2. Cost Optimization**
- Use cheaper models for simple tasks (GPT-3.5)
- Reserve expensive models (Claude Opus) for complex reasoning
- Implement caching for repeated queries
- Batch API calls when possible

### **3. Rate Limiting**
- Add delays between API calls (n8n Wait node)
- Implement exponential backoff on failures
- Monitor API quota usage
- Use webhooks for async processing

### **4. State Management**
- Store workflow state in database
- Use n8n's built-in execution data
- Implement checkpointing for long workflows
- Handle partial failures gracefully

---

## 🎯 Integration Examples

### **OpenRouter Integration:**
```javascript
// n8n HTTP Request node config
{
  "method": "POST",
  "url": "https://openrouter.ai/api/v1/chat/completions",
  "headers": {
    "Authorization": "Bearer {{$credentials.openRouterApi.apiKey}}",
    "Content-Type": "application/json"
  },
  "body": {
    "model": "anthropic/claude-sonnet-4",
    "messages": [
      {
        "role": "user",
        "content": "{{$json.prompt}}"
      }
    ]
  }
}
```

### **Claude API Direct Integration:**
```javascript
// n8n HTTP Request node config
{
  "method": "POST",
  "url": "https://api.anthropic.com/v1/messages",
  "headers": {
    "x-api-key": "{{$credentials.claudeApi.apiKey}}",
    "anthropic-version": "2023-06-01",
    "Content-Type": "application/json"
  },
  "body": {
    "model": "claude-sonnet-4-20250514",
    "max_tokens": 4096,
    "messages": [
      {
        "role": "user",
        "content": "{{$json.prompt}}"
      }
    ]
  }
}
```

---

## 📊 Production Metrics

**System Performance:**
- ✅ 1,500+ workflow executions monthly
- ✅ 99.2% success rate
- ✅ <3s average AI response time
- ✅ 10,000+ AI API calls monthly

**Cost Efficiency:**
- 💰 ₹15K monthly AI API costs
- 💰 85% cheaper than hiring team
- 💰 ROI positive in first month

**Business Impact:**
- 📈 500+ leads qualified monthly
- 📧 1000+ personalized messages sent
- 📝 100+ SEO articles generated
- ⏱️ 100+ hours saved monthly

---

## 🔬 Advanced Patterns

### **Pattern: Agentic Loop**
Workflow that improves itself through feedback:
Execute → Analyze Results → Generate Improvements → Test → Deploy

### **Pattern: Multi-Model Routing**
Intelligent model selection based on task complexity:
Task Analysis → Complexity Score → Model Selection → Execution

### **Pattern: Streaming Responses**
Handle long AI outputs progressively:
API Call → Stream Chunks → Process Incrementally → Aggregate

---

## 🤝 Contributing

**Want to contribute workflows?**

1. Fork this repository
2. Add your workflow JSON to appropriate folder
3. Update README with workflow description
4. Submit pull request

**Workflow Requirements:**
- ✅ Tested in production environment
- ✅ Includes error handling
- ✅ Well-documented nodes
- ✅ Includes example data
- ✅ Performance metrics

---

## 📖 Documentation

**Setup Guides:**
- [n8n Installation Guide](docs/setup-guide.md) *(coming soon)*
- [OpenRouter Configuration](docs/openrouter-setup.md) *(coming soon)*
- [Credential Management](docs/credentials.md) *(coming soon)*

**Workflow Guides:**
- [Lead Generation Setup](docs/lead-generation.md) *(coming soon)*
- [Outreach Automation](docs/outreach.md) *(coming soon)*
- [Multi-Agent Setup](docs/multi-agent.md) *(coming soon)*

---

## 🎓 Learning Resources

**n8n + AI Tutorials:**
- [Building Your First AI Workflow](#) *(coming soon)*
- [Multi-Agent Orchestration Pattern](#) *(coming soon)*
- [Cost Optimization Strategies](#) *(coming soon)*

**Related Projects:**
- [WebBrandify AI Systems](https://github.com/WebBrandify/webbrandify-ai-systems) — Full production architecture
- [AI Citation Analyzer](https://github.com/WebBrandify/ai-citation-analyzer) — Research project

---

## 🛡️ Security & Privacy

**Best Practices:**
- ✅ Never commit API keys to repository
- ✅ Use n8n credentials system for secrets
- ✅ Implement rate limiting to prevent abuse
- ✅ Sanitize user inputs before AI processing
- ✅ Log sensitive operations for audit

**Data Handling:**
- Personal data processed according to GDPR
- Client data never shared with third parties
- AI training data opt-out where available
- Regular security audits

---

## 💡 Real-World Use Cases

### **Digital Agency Operations:**
- Automated lead qualification (80% time saved)
- Personalized client outreach (40% higher response)
- SEO content at scale (60% cost reduction)

### **E-commerce:**
- Product description generation
- Customer inquiry automation
- Inventory optimization recommendations

### **Content Creators:**
- Blog post automation
- Social media scheduling
- Video script generation

---

## 🚀 Roadmap

**Q2 2026:**
- [ ] Add 10 more production workflows
- [ ] Video tutorials for each workflow
- [ ] Community workflow submissions
- [ ] Performance benchmarking tools

**Q3 2026:**
- [ ] n8n marketplace integration
- [ ] Advanced multi-agent templates
- [ ] Real-time monitoring dashboard
- [ ] Cost optimization analyzer

---

## 📫 Support & Contact

**Questions or Issues?**
- 📧 Email: rohit@webbrandify.com
- 💬 GitHub Issues: [Report a bug](https://github.com/WebBrandify/n8n-ai-workflows/issues)
- 🌐 Website: [webbrandify.com](https://webbrandify.com)

**Want Custom Workflows?**
WebBrandify offers custom n8n + AI workflow development for businesses.

---

## 🙏 Acknowledgments

Built with:
- **n8n** — The workflow automation platform
- **OpenRouter** — Multi-LLM gateway
- **Claude AI** — Primary reasoning model
- **Community feedback** — From real users and clients

Special thanks to the n8n community for inspiration and support.

---

## 📄 License

MIT License — See [LICENSE](LICENSE) for details

---

**🔧 Production-Ready | 🤖 AI-Powered | 📦 Open Source**

*"Workflows that work in production, not just in demos"*
