# PubMed Aide - Subscription Service

**AI-powered PubMed query optimization with MeSH validation**

A simple $1/month subscription service that helps researchers create better PubMed searches using AI and validated MeSH terms.

## ✨ Features

- **🤖 Two-Step AI Process**: LLM generates MeSH terms, then validates against NCBI database
- **🎯 Real-Time MeSH Validation**: Uses live NCBI E-utilities API
- **📋 Three Search Strategies**: Balanced, broad, and specific query building
- **🔗 Direct PubMed Integration**: One-click search with optimized queries
- **💡 Transparent Pricing**: Simple $1/month subscription
- **🚫 Easy Cancellation**: Cancel anytime, no long-term commitments

## 🛠 Technology Stack

- **Frontend**: Vanilla HTML/CSS/JavaScript
- **Backend**: Netlify Functions (Node.js)
- **AI**: OpenRouter API (multiple LLM providers)
- **MeSH Validation**: NCBI E-utilities API
- **Payments**: Stripe
- **Authentication**: Magic links + JWT
- **Storage**: Netlify Blobs

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- Netlify account
- OpenRouter API key
- Stripe account

### Local Development

1. **Clone and setup:**
```bash
git clone https://github.com/DrDavidL/pubmed-aide-netlify.git
cd pubmed-aide-netlify
npm install
```

2. **Environment setup:**
```bash
cp .env.example .env
# Edit .env with your API keys
```

3. **Run locally:**
```bash
npm run dev
```

4. **Deploy:**
```bash
npm run deploy
```

## 📊 Service Dependencies

This service depends on third-party APIs:

- **NCBI E-utilities** (MeSH validation): ~99.5% uptime
- **OpenRouter** (AI processing): ~99.9% uptime

Users are informed about these dependencies and can cancel anytime if service quality is unsatisfactory.

## 🏗 Architecture

```
User Input → AI MeSH Generation → NCBI Validation → Query Building → PubMed Search
     ↓              ↓                    ↓              ↓             ↓
 Frontend      OpenRouter           NCBI API      Netlify       PubMed.gov
```

## 💰 Business Model

- **Revenue**: $1/month per subscriber
- **Costs**: ~$0.40 per subscriber (hosting, APIs, payment processing)
- **Profit Margin**: ~60%
- **Break-even**: ~167 subscribers

## 🔒 Privacy & Security

- Minimal data collection (email only)
- No permanent query storage
- GDPR compliant
- Secure API key handling
- JWT-based authentication

## 📝 License

MIT License - see [LICENSE](LICENSE) file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

- Email: support@pubmed-aide.com
- Documentation: [Wiki](https://github.com/DrDavidL/pubmed-aide-netlify/wiki)
- Issues: [GitHub Issues](https://github.com/DrDavidL/pubmed-aide-netlify/issues)

## 🙏 Acknowledgments

- NCBI for providing free E-utilities API
- OpenRouter for affordable LLM access
- The research community for feedback and support

---

**Academic Use**: This tool is designed to help researchers create better PubMed searches. It's not a replacement for understanding research methodology or critical evaluation of literature.