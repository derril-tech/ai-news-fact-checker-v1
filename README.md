# 🔍 AI News Fact Checker
**Powered by LangGraph**

🌐 **See the Live Application**: [https://ai-news-fact-checker.vercel.app/](https://ai-news-fact-checker.vercel.app/)

> **Verify news claims with AI-powered fact-checking agents. Get transparent verdicts backed by evidence from NewsAPI and Wikipedia—instantly and accurately.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-15-black.svg)](https://nextjs.org/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Latest-green.svg)](https://langchain-ai.github.io/langgraph/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)

---

## ✨ Features

### 🎯 **Core Functionality**
- 🔍 **AI-Powered Fact-Checking** - Verify news claims with LangGraph agents
- 📰 **Multi-Source Evidence** - NewsAPI articles + Wikipedia summaries
- ✅ **Clear Verdicts** - TRUE / FALSE / MIXED / UNVERIFIED with confidence scores
- 🤖 **Transparent Process** - See the complete agent timeline and reasoning
- 📊 **Evidence Analysis** - Supporting vs. contradicting sources breakdown
- 💾 **Persistent History** - All fact-checks saved with Supabase

### 🎨 **Beautiful UI/UX**
- ✨ **Modern 2025 Design** - Glassmorphism, gradients, smooth animations
- 🎥 **Dynamic Video Backgrounds** - Optimized for mobile, tablet, desktop
- 🌙 **Dark/Light Mode** - Full theme support with smooth transitions
- 📱 **Fully Responsive** - Mobile-first with dual navigation (bottom nav + hamburger)
- ♿ **Accessible** - WCAG AA compliant with ARIA labels & keyboard navigation
- 🎯 **Intuitive Interface** - Clean, user-friendly design

### 📊 **Dashboard Features**
- 📈 **Verdict Analytics** - Visual breakdown of TRUE/FALSE/MIXED verdicts
- 📝 **Recent Checks** - History with Supabase-backed persistence
- 🔍 **Search & Filter** - Find claims by keywords or verdict type
- 👁️ **Full Evidence View** - Expandable details with source links
- 📌 **Pin Important Checks** - Save fact-checks for later reference
- 📋 **Copy & Share** - One-click copy and native share functionality

### 🚀 **Advanced Features**
- 🧠 **LangGraph Agent System** - Multi-node workflow (intake → gather → verdict)
- 🎚️ **Customizable Settings** - Strictness (Lenient/Balanced/Strict) & Tone (Neutral/Debunk/Explain)
- 🔄 **Real-Time Processing** - Background job system with polling
- 📱 **Example Claims** - Quick-start templates across 5 categories
- 🌍 **Multi-Project Support** - Workspace switching (General/Elections/Health)
- 💬 **Session Statistics** - Live tracking of checks performed

---

## 🏗️ Tech Stack

### **Backend** 🐍
- **FastAPI** - Modern Python web framework
- **LangGraph** - Multi-agent orchestration framework
- **OpenAI API** - GPT-4 for verdict reasoning
- **Python 3.11+** - Latest features and performance

### **Frontend** ⚛️
- **Next.js 15** - React 19 with App Router
- **React 19** - Latest React features
- **Tailwind CSS** - Utility-first styling
- **Lucide Icons** - Modern icon set
- **TypeScript** - Type-safe development

### **Database & Cache** 💾
- **Supabase** - PostgreSQL with real-time capabilities (schema: `newsfact`)
- **Upstash Redis** - Serverless job queue & caching (prefix: `newsfact`)

### **External APIs** 🔌
- **NewsAPI** - Latest news articles for evidence gathering
- **Wikipedia API** - Encyclopedia content for fact verification
- **OpenAI GPT-4** - Natural language understanding and reasoning

### **Deployment** 🚀
- **Railway** - Backend API deployment
- **Vercel** - Frontend deployment with edge optimization

---



### 🏠 Homepage
![Homepage Hero](public/demo/homepage.png)
*Clean hero section with video background and example claims modal*

### 🎮 Fact Checker
![Fact Checker](public/demo/playground.png)
*Interactive fact-checking interface with real-time results*

### 📊 Dashboard
![Dashboard](public/demo/dashboard.png)
*Comprehensive history with analytics and search*

### 📱 Mobile View
![Mobile Navigation](public/demo/mobile.png)
*Responsive mobile design with bottom navigation*

---



## 📖 User Guide

### 🎮 Checking a Claim

#### **Option 1: Quick Check from Homepage**

1. Click **"Try Examples"** to see sample claims
2. Select a claim from categories: Elections, Health, Technology, Economy, or Social Media
3. View instant results with verdict and evidence

#### **Option 2: Custom Fact Check**

1. Navigate to **Fact Check** page
2. Enter your claim in the text area
3. **Customize Settings** (optional):
   - **Strictness**: Lenient / Balanced / Strict
   - **Tone**: Neutral / Debunking / Explainer
4. Click **"Check This Claim"**
5. Wait for AI agents to gather evidence (5-15 seconds)

### 📊 Understanding Results

#### **Verdict Card**
- **Label**: TRUE / FALSE / MIXED / UNVERIFIED
- **Confidence Score**: 0-100% reliability
- **Summary**: Evidence breakdown (supporting vs. contradicting)
- **Agent Flow**: Number of steps executed

#### **Evidence Sources**
Each source shows:
- **Type**: NewsAPI (news articles) or Wikipedia (encyclopedia)
- **Stance**: Supporting / Contradicting / Neutral
- **Title & Description**: Content preview
- **Link**: "Read more →" for full source

#### **Agent Timeline**
Step-by-step log of the fact-checking process:
1. 📥 Claim intake and normalization
2. 🔍 Evidence gathering from NewsAPI
3. 📚 Wikipedia search and extraction
4. ⚖️ Verdict generation with reasoning

### 📌 Managing Fact Checks

- **Pin for Later**: Save important checks to your pinned list
- **Copy Verdict**: Copy the full verdict to clipboard
- **Share**: Use native share or copy link to share with others

### 📊 Using the Dashboard

#### **View History**
1. Navigate to **History** page
2. See all past fact-checks with verdicts
3. Recent checks from Supabase appear in the dashboard section

#### **Filter & Search**
- **Filter by Verdict**: All / True / False / Mixed / Unverified
- **Search**: Find claims by keywords
- **Sort**: View by newest or oldest first

#### **Verdict Analytics**
- **Visual Bar Chart**: Distribution of verdict types
- **Statistics**: Most common verdict percentage
- **Low Confidence Alerts**: Checks that need review

#### **Workspaces**
Switch between project contexts:
- **General Demo**: Mixed claims across topics
- **Elections Lab**: Political and election claims
- **Health Watch**: Medical and health-related claims

---

## 🤖 How It Works

### LangGraph Agent Workflow

```
┌─────────────────┐
│  User submits   │
│  news claim     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ POST /agent/run │
│  FastAPI        │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│      LangGraph Multi-Agent          │
│                                     │
│  1. claim_intake                    │
│     ├─ Normalize text               │
│     └─ Detect language              │
│                                     │
│  2. evidence_gather                 │
│     ├─ Query NewsAPI                │
│     ├─ Search Wikipedia             │
│     └─ Dedupe & rank sources        │
│                                     │
│  3. verdict                         │
│     ├─ Analyze evidence stance      │
│     ├─ Calculate confidence         │
│     └─ Generate reasoning           │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  GET /jobs/{id} │
│  Poll for result│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Frontend       │
│  displays       │
│  verdict +      │
│  evidence       │
└─────────────────┘
```

### Data Flow

1. **User Input** → Frontend (`web/`)
2. **API Call** → Backend (`api/`)
3. **Job Creation** → Redis (`newsfact:job:{id}`)
4. **LangGraph Execution** → Multi-agent workflow
5. **Evidence Collection** → NewsAPI + Wikipedia (cached in Redis)
6. **Verdict Generation** → OpenAI GPT-4
7. **Result Storage** → Supabase (`newsfact.messages`, `newsfact.jobs`)
8. **Response** → Frontend displays verdict

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** - Clean, bright interface with light videos
- 🌙 **Dark Mode** - Eye-friendly with dark video backgrounds
- 🎥 **Video Backgrounds** - Smooth transitions every 8 seconds

### Fact-Check Settings

#### **Strictness Levels**
- **Lenient** - More forgiving, accepts partial evidence
- **Balanced** - Standard verification (default)
- **Strict** - Rigorous evidence requirements

#### **Tone Options**
- **Neutral** - Objective, balanced language
- **Debunk** - Focus on identifying false claims
- **Explain** - Educational, detailed explanations

### Example Claim Categories
- **Elections** - Voter turnout, democracy claims
- **Health** - Medical information, wellness claims
- **Technology** - AI, cybersecurity, tech trends
- **Economy** - Inflation, markets, financial data
- **Social Media** - Platform stats, user behavior

---


---

## 📱 Mobile Support

### Responsive Design
- ✅ **Mobile-first** - Optimized for 375px+ screens
- ✅ **Touch-friendly** - All buttons ≥36px touch targets
- ✅ **Dual Navigation** - Bottom nav bar + hamburger menu
- ✅ **Adaptive Typography** - Scales from 36px → 60px headlines
- ✅ **Full-width CTAs** - Submit button spans entire width on mobile
- ✅ **Video Optimization** - Mobile videos: 720p, 2-3MB

### Mobile Features
- 📱 Bottom navigation (Home / Check / History)
- 🍔 Hamburger menu with theme toggle
- 🎨 Theme toggle in top-right (beside hamburger)
- 📋 Native share functionality
- 🔄 Pull-to-refresh support (coming soon)

### Browser Support
- ✅ Chrome/Edge (90+)
- ✅ Safari (14+)
- ✅ Firefox (90+)
- ✅ Samsung Internet (15+)



## 🔐 Security

### Best Practices
- ✅ **Environment Variables** - All secrets in `.env` (never committed)
- ✅ **CORS Configuration** - Restricted to frontend domain
- ✅ **Input Sanitization** - Claims validated before processing
- ✅ **Rate Limiting** - Redis-based rate limiting per IP
- ✅ **API Key Rotation** - Regular rotation of OpenAI/NewsAPI keys
- ✅ **Service Role Protection** - Supabase service role on backend only

### Rate Limits
- **Default**: 10 fact-checks per minute per IP
- **Burst**: 50 fact-checks per hour
- **Cached Results**: No rate limit hit for cached evidence

---

## 📊 Performance

### Optimization Strategies
- 🚀 **Redis Caching** - NewsAPI & Wikipedia responses cached (5-15 min)
- 🎥 **Video Optimization** - Responsive videos (mobile: 2-3MB, desktop: 8-10MB)
- 📦 **Code Splitting** - Automatic with Next.js App Router
- 🖼️ **Image Optimization** - Next/Image for logo and assets
- ⚡ **Server Components** - React Server Components for static content
- 💾 **Job Queue** - Background processing with Upstash Redis

### Performance Metrics
- **Fact-Check Time**: 5-15 seconds (evidence gathering)
- **Page Load**: < 2 seconds (first contentful paint)
- **API Response**: < 500ms (excluding LLM inference)
- **Mobile Performance**: Lighthouse score 90+

---






## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Creator

**Created by Derril Filemon**

- 🌐 Portfolio: [derrilfilemon.com](https://derrilfilemon.com)
- 💼 LinkedIn: [linkedin.com/in/derril-filemon-a31715319](https://www.linkedin.com/in/derril-filemon-a31715319)
- 🐙 GitHub: [github.com/derril-tech](https://github.com/derril-tech)

---

## 🙏 Acknowledgments

- **OpenAI** - For GPT-4 API and LangChain ecosystem
- **LangGraph** - For multi-agent orchestration framework
- **NewsAPI** - For news article aggregation
- **Wikipedia** - For encyclopedia content
- **Supabase** - For database and authentication
- **Upstash** - For serverless Redis
- **Railway** - For backend deployment
- **Vercel** - For Next.js and frontend deployment
- **Tailwind Labs** - For Tailwind CSS
- **Lucide** - For beautiful icons

---

## 📞 Support

- 🐛 **Issues**: [GitHub Issues](https://github.com/derril-tech/ai-news-fact-checker/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/derril-tech/ai-news-fact-checker/discussions)
- 📧 **Email**: derril.filemon@example.com

---

## 🗺️ Roadmap

### Coming Soon
- [ ] Multi-language support (Spanish, French, German)
- [ ] Real-time collaborative fact-checking
- [ ] Browser extension for instant claim verification
- [ ] PDF export of fact-check reports
- [ ] API rate limit dashboard
- [ ] User authentication with saved preferences
- [ ] Fact-check sharing with custom URLs
- [ ] Advanced analytics and trends

### Future Ideas
- [ ] Fact-check comparison (claim similarity detection)
- [ ] Custom evidence source integration
- [ ] Webhook notifications for completed checks
- [ ] Batch fact-checking (multiple claims at once)
- [ ] Community voting on verdict accuracy
- [ ] Expert review system

---

<div align="center">

**⭐ Star this repo if you find it useful!**

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

**Fight misinformation, one fact-check at a time.** 🔍

</div>
