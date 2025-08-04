# AION Platform - Advanced Intelligence Oversight Network

A comprehensive web application for managing Sanskrit-focused LLM models with self-evolving capabilities, competitive evaluation, and multi-model integration.

## 🌟 Features

### Core Capabilities
- **Sanskrit Grammar-Focused LLM**: Revolutionary AI model specifically designed for Sanskrit language processing
- **Self-Evolving Architecture**: Models that learn and improve autonomously over time
- **Multi-LLM Integration**: Seamless integration and oversight of multiple AI models
- **Competitive Evaluation**: Advanced competition system where LLMs compete and are ranked by performance
- **Real-time Monitoring**: Live dashboard for tracking model performance and system metrics

### Advanced Features
- **Grammar Analysis**: Advanced Sanskrit grammar parsing and analysis
- **Model Evolution**: Continuous learning and improvement capabilities
- **Competition Framework**: Task-based competitions with real-time scoring
- **Integration System**: Knowledge sharing between different LLM models
- **Analytics Dashboard**: Comprehensive insights into model performance and evolution

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm or yarn
- SQLite (included)

### Installation

1. **Clone and install dependencies**
```bash
npm install
```

2. **Set up the database**
```bash
npm run db:push
```

3. **Start the development server**
```bash
npm run dev
```

4. **Open your browser**
Navigate to [http://localhost:3000](http://localhost:3000)

## 📁 Project Structure

```
src/
├── app/                    # Next.js app router pages
│   ├── page.tsx           # Homepage with overview
│   ├── llm-models/        # LLM model management
│   ├── competitions/      # Competition management
│   ├── analytics/         # Performance analytics
│   ├── monitoring/        # Real-time monitoring
│   ├── llm-enhanced/     # Advanced LLM features
│   └── api/               # API routes
├── components/            # UI components
├── lib/                  # Core libraries
│   ├── services/          # Business logic services
│   ├── db.ts             # Database connection
│   └── utils.ts          # Utility functions
└── hooks/                # Custom React hooks
```

## 🔧 Core Services

### Sanskrit Grammar Engine
- Advanced parsing of Sanskrit text
- Grammar rule analysis and matching
- Learning progress tracking
- Morphological analysis

### Competition Engine
- Task-based competition creation
- Real-time scoring and evaluation
- Multi-model comparison
- Leaderboard generation

### Real-time Monitoring
- WebSocket-based live updates
- System metrics tracking
- Competition progress monitoring
- Model activity tracking

## 🎯 Key Pages

### Homepage (`/`)
- Platform overview
- Feature highlights
- Quick statistics
- Navigation hub

### LLM Models (`/llm-models`)
- Model management
- Configuration interface
- Testing capabilities
- Status monitoring

### Enhanced LLM (`/llm-enhanced`)
- **Evolution**: Trigger model self-improvement
- **Competition**: Challenge models against each other
- **Integration**: Connect models for knowledge sharing
- **Advanced Analytics**: Detailed performance metrics

### Competitions (`/competitions`)
- Create and manage competitions
- View results and leaderboards
- Track participant progress
- Analyze competition outcomes

### Analytics (`/analytics`)
- Performance dashboards
- Evolution tracking
- Model comparison charts
- Historical data analysis

### Monitoring (`/monitoring`)
- Real-time system metrics
- Live competition tracking
- Model activity monitoring
- System alerts and notifications

## 🛠️ API Endpoints

### LLM Models
- `GET /api/llm-models` - Get all models
- `POST /api/llm-models` - Create new model
- `PUT /api/llm-models/[id]` - Update model
- `DELETE /api/llm-models/[id]` - Delete model

### Advanced Features
- `POST /api/llm-models/[id]/evolve` - Trigger model evolution
- `POST /api/llm-models/[id]/compete` - Run competition
- `POST /api/llm-models/[id]/integrate` - Integrate models

### Sanskrit Grammar
- `GET /api/sanskrit-grammar` - Get grammar rules
- `POST /api/sanskrit-grammar` - Add grammar rule
- `POST /api/sanskrit-grammar/analyze` - Analyze text

### Competitions
- `GET /api/competitions` - Get all competitions
- `POST /api/competitions` - Create competition
- `POST /api/competitions/[id]/run` - Run competition

## 🎨 UI Components

Built with modern, accessible components:
- **shadcn/ui**: Beautiful, customizable UI components
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide React**: Consistent icon library
- **Radix UI**: Accessible component primitives

## 🗄️ Database Schema

The application uses SQLite with Prisma ORM. Key entities include:

- **Users**: User management and authentication
- **LLMModels**: AI model configurations and metadata
- **Competitions**: Competition management and results
- **Tasks**: Competition tasks and evaluations
- **Submissions**: Model responses and outputs
- **SanskritGrammar**: Grammar rules and patterns
- **ModelMetrics**: Performance and evolution metrics

## 🔌 Integrations

### ZAI Web Dev SDK
- AI-powered text generation
- Grammar analysis
- Competition evaluation
- Model evolution

### WebSocket
- Real-time updates
- Live monitoring
- Push notifications

## 🚀 Deployment

### Production Build
```bash
npm run build
```

### Start Production Server
```bash
npm start
```

### Environment Variables
Create a `.env.local` file with required environment variables:
```env
DATABASE_URL="file:./db/custom.db"
NEXTAUTH_SECRET="your-secret-key"
NEXTAUTH_URL="http://localhost:3000"
```

## 🧪 Testing

### Run Tests
```bash
npm test
```

### Code Quality
```bash
npm run lint
```

## 📊 Monitoring

The platform provides comprehensive monitoring:

- **System Metrics**: CPU, memory, network usage
- **Model Performance**: Accuracy, response time, evolution progress
- **Competition Tracking**: Real-time competition results and leaderboards
- **Error Tracking**: System alerts and error notifications

## 🔒 Security

- Input validation and sanitization
- SQL injection prevention with Prisma ORM
- XSS protection with React
- CSRF protection with Next.js
- Rate limiting on API endpoints

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- Built with Next.js 15 and TypeScript
- Powered by ZAI Web Dev SDK
- UI components from shadcn/ui
- Database management with Prisma
- Styling with Tailwind CSS

---

**AION Platform**: Building the future of Sanskrit AI with self-evolving, competitive, and integrated language models.