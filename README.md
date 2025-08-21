# Robin AI - Teams Meeting Assistant

![Robin AI](https://img.shields.io/badge/AI-Powered-blue) ![Teams](https://img.shields.io/badge/Microsoft-Teams-purple) ![Electron](https://img.shields.io/badge/Electron-Cross--Platform-green) ![Node.js](https://img.shields.io/badge/Node.js-Runtime-brightgreen)

**Robin AI** is an intelligent Teams meeting assistant that provides real-time AI insights during Microsoft Teams calls. Built as a compact overlay tool, Robin analyzes meeting conversations and delivers actionable intelligence without transcription clutter.

## 🎯 Project Overview

Robin AI transforms meeting productivity by providing:
- **Real-time AI analysis** during Teams meetings
- **Structured insights** with pain points, solutions, and next steps  
- **Teams-themed overlay interface** that integrates seamlessly
- **No transcription display** - pure insights focus
- **Always-on-top functionality** for meeting integration

Perfect for sales calls, client meetings, team standups, and support sessions.

## 🚀 Quick Start

### Prerequisites
- **Node.js** (v16 or higher)
- **npm** (comes with Node.js)
- **Azure OpenAI API access** (for AI processing)
- **Windows/macOS/Linux** (Electron cross-platform support)

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-org/robin-ai-assistant.git
   cd robin-ai-assistant
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the root directory:
   ```env
   # Azure OpenAI Configuration
   AZURE_OPENAI_API_KEY=your_azure_openai_api_key
   AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
   AZURE_OPENAI_DEPLOYMENT_NAME=your_deployment_name
   AZURE_OPENAI_API_VERSION=2024-02-15-preview
   
   # Server Configuration
   PORT=3000
   VOICE_SERVER_PORT=3002
   NODE_ENV=development
   ```

4. **Start the application**
   ```bash
   # Start all services
   npm start
   
   # OR start individual services for development
   npm run server     # Start chat server (port 3000)
   npm run voice-server  # Start voice server (port 3002)
   npm run electron   # Start Electron app
   ```

5. **Access the application**
   - **Teams Overlay** (Default): Loads automatically in Electron
   - **Web Interface**: http://localhost:3000
   - **Voice Interface**: http://localhost:3002

## 🏗️ Tech Stack

### **Frontend**
- **HTML5/CSS3/JavaScript** - Modern web standards
- **Electron** - Desktop application framework
- **WebRTC MediaRecorder API** - Audio capture
- **WebSockets** - Real-time communication
- **Microsoft Fluent Design** - Teams-themed UI

### **Backend**
- **Node.js** - Runtime environment
- **Express.js** - Web server framework
- **WebSocket (ws)** - Real-time bidirectional communication
- **Multer** - File upload handling
- **CORS** - Cross-origin resource sharing

### **AI & Processing**
- **Azure OpenAI GPT-4** - AI analysis and insights
- **Azure Speech Services** - Speech-to-text transcription
- **OpenAI Node.js SDK** - API integration
- **Form-data** - Multipart form handling

### **Development Tools**
- **npm** - Package management
- **Electron Builder** - Application packaging
- **ESM Modules** - Modern JavaScript modules

## 📁 Project Structure

```
robin-ai-assistant/
├── public/                          # Frontend interfaces
│   ├── teams-overlay.html          # Main Teams overlay interface ⭐
│   ├── voice-hints-improved.html   # Enhanced voice interface
│   ├── index-improved.html         # Modern chat interface
│   ├── voice-hints-ws.html         # Original WebSocket interface
│   ├── voice-hints.html            # Legacy voice interface
│   └── index.html                  # Original chat interface
├── main.js                         # Electron main process
├── preload.js                      # Electron preload script
├── server.js                       # Express chat server
├── voice-hints-server.js           # WebSocket voice server
├── package.json                    # Dependencies and scripts
├── .env                           # Environment configuration
└── README.md                      # This file
```

## 🎮 Usage Guide

### **Starting a Meeting Session**

1. **Launch Robin AI** - Electron app opens with Teams overlay
2. **Join your Teams meeting** - Robin works alongside Teams
3. **Click "Start" button** - Begin recording and analysis
4. **View real-time insights** - See live AI recommendations
5. **Stop recording** - Get complete session summary

### **Interface Options**

Access different interfaces via the **View** menu:

- **Teams Meeting Assistant (Ctrl+1)** - Primary overlay interface ⭐
- **Robin AI Assistant (Ctrl+2)** - Alternative full interface  
- **Chat Interface (Ctrl+3)** - Text-based AI interaction
- **Legacy interfaces (Ctrl+4-6)** - Original versions

### **Window Controls**

- **📌 Pin button** - Toggle always-on-top behavior
- **− Minimize** - Minimize to taskbar
- **Draggable header** - Reposition window

## 🔧 Development

### **Development Scripts**

```bash
# Development mode with hot reload
npm run dev

# Start individual services
npm run server          # Chat server only
npm run voice-server    # Voice WebSocket server only  
npm run electron        # Electron app only

# Build applications
npm run build           # Build for current platform
npm run build-win       # Build for Windows
npm run build-mac       # Build for macOS
npm run build-linux     # Build for Linux

# Testing
npm test               # Run test suite
```

### **Environment Setup**

For development, you'll need:

1. **Azure OpenAI access** with GPT-4 deployment
2. **Azure Speech Services** for transcription
3. **Node.js development environment**
4. **Code editor** (VS Code recommended)

### **Configuration Options**

The application supports multiple configuration modes via environment variables:

- `NODE_ENV=development` - Development mode with debug features
- `NODE_ENV=production` - Production optimizations
- Custom ports via `PORT` and `VOICE_SERVER_PORT`

## 🎯 Key Features

### **🤖 AI-Powered Insights**
- Real-time analysis of meeting conversations
- Structured output: Pain Points, Solutions, Next Steps
- Context-aware recommendations
- No transcription clutter - pure insights

### **🎨 Teams Integration**
- Microsoft Teams color scheme and design
- Compact overlay perfect for meeting use
- Always-on-top functionality
- Professional appearance

### **⚡ Real-Time Processing**
- Live audio capture and analysis
- WebSocket-based communication
- Streaming AI responses
- Immediate feedback and status

### **🔧 Cross-Platform**
- Windows, macOS, Linux support
- Web-based interfaces for flexibility
- Responsive design for different screen sizes
- Native desktop integration

## 📊 API Endpoints

### **Chat Server (Port 3000)**
- `POST /api/chat` - Text-based AI conversation
- `DELETE /api/conversation/:id` - Clear conversation history
- `GET /api/health` - Server health check

### **Voice Server (Port 3002)**
- `WebSocket /` - Real-time voice communication
- `POST /api/transcribe` - Audio transcription
- `POST /api/get-hints` - AI insight generation
- `GET /api/health` - Voice server health check

## 🔒 Security & Privacy

- **Local processing** - Audio processed locally when possible
- **Secure API communication** - HTTPS/WSS in production
- **No persistent storage** - Conversations not saved by default
- **Azure compliance** - Enterprise-grade AI services

## 🚀 Deployment

### **Building for Distribution**

```bash
# Build for all platforms
npm run dist

# Platform-specific builds
npm run build-win      # Windows installer
npm run build-mac      # macOS DMG
npm run build-linux    # Linux AppImage
```

### **Production Environment**

1. Set `NODE_ENV=production`
2. Configure production API endpoints
3. Enable HTTPS/WSS for secure communication
4. Set up proper Azure resource scaling

## 🤝 Contributing

1. **Fork the repository**
2. **Create feature branch** (`git checkout -b feature/amazing-feature`)
3. **Commit changes** (`git commit -m 'Add amazing feature'`)
4. **Push to branch** (`git push origin feature/amazing-feature`)
5. **Open Pull Request**

## 📄 License

This project is licensed under the ISC License - see the `package.json` file for details.

## 🆘 Support & Troubleshooting

### **Common Issues**

1. **"Microphone access denied"**
   - Grant microphone permissions to the browser/Electron app
   - Check system privacy settings

2. **"Cannot connect to server"**
   - Ensure all servers are running (`npm start`)
   - Check ports 3000 and 3002 are available

3. **"Azure API errors"**
   - Verify `.env` configuration
   - Check Azure OpenAI resource status and quotas

### **Getting Help**

- Check the [Issues](https://github.com/your-org/robin-ai-assistant/issues) page
- Review the [Teams Overlay README](TEAMS-OVERLAY-README.md) for detailed usage
- Contact the development team

## 🏆 Hackathon Requirements

This project demonstrates:

- **✅ AI Integration** - Azure OpenAI GPT-4 for intelligent analysis
- **✅ Real-time Processing** - Live audio capture and WebSocket communication  
- **✅ Modern UI/UX** - Teams-themed responsive design
- **✅ Cross-platform** - Electron desktop application
- **✅ Cloud Services** - Azure OpenAI and Speech Services
- **✅ Practical Application** - Solves real meeting productivity challenges
- **✅ Technical Innovation** - Overlay integration with existing tools
- **✅ Complete Solution** - Full-stack application with deployment ready

---

**Robin AI - Transform your Teams meetings with AI-powered insights**

*Built for Microsoft Teams integration • Powered by Azure OpenAI • Designed for productivity*