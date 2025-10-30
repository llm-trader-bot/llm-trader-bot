# LLM Trader Bot

## Overview

LLM Trader Bot is an AI-powered cryptocurrency leverage trading system that combines artificial intelligence with automated trading strategies. The system utilizes Grok AI to make intelligent trading decisions and executes trades through the AsterDex API. The platform includes a comprehensive React frontend dashboard that allows users to monitor bot performance, track trades, and analyze market positions in real-time.

**Key Features:**
- AI-driven trading decisions powered by Grok
- Automated cryptocurrency leverage trading
- Real-time performance monitoring dashboard
- Multi-asset trading support (BTC, ETH, BNB, and more)
- Position management and risk analysis
- Trade history and execution logs

## Demo

🌐 **Official demo website:** [https://llmtraderbot.com/](https://llmtraderbot.com/)

Experience the live dashboard and see the AI trading system in action.

## Setup

### Prerequisites

- Node.js (v18 or higher)
- PostgreSQL database
- Grok AI API access
- AsterDex trading account

### Environment Configuration

1. **Database Setup**
   ```bash
   # Start PostgreSQL database
   # Fill in the following POSTGRES_ environment variables:
   POSTGRES_HOST=localhost
   POSTGRES_PORT=5432
   POSTGRES_DB=llm_trader
   POSTGRES_USER=your_username
   POSTGRES_PASSWORD=your_password
   ```

2. **Grok AI API Key**
   ```bash
   # Get your Grok AI API key and add to environment:
   GROK_API_KEY=your_grok_api_key
   ```

3. **AsterDex Trading Keys**
   ```bash
   # Register on AsterDex and obtain trading credentials:
   ASTER_DEX_KEY=your_asterdex_api_key
   ASTER_DEX_SECRET=your_asterdex_secret_key
   ```

### Installation & Deployment

Both the backend and frontend are containerized and deployed using Docker for easy setup and consistent environments.

1. **Prerequisites**
   ```bash
   # Ensure Docker and Docker Compose are installed
   docker --version
   docker-compose --version
   ```

2. **Environment Setup**
   ```bash
   # Copy environment template and configure your settings
   cp .env.example .env
   
   # Edit .env file with your actual credentials:
   # - Database connection details
   # - Grok AI API key
   # - AsterDex trading credentials
   ```

3. **Docker Deployment**
   ```bash
   # Clone the repository
   git clone <repository-url>
   cd evm-agent
   
   # Build and start all services
   docker-compose up -d
   
   # View logs (optional)
   docker-compose logs -f
   
   # Stop services
   docker-compose down
   ```

4. **Service Access**
   - **Backend API**: Available at `http://localhost:3000`
   - **Frontend Dashboard**: Available at `http://localhost:3001`
   - **Database**: PostgreSQL accessible on `localhost:5432`

## How the Trader Bot Works

The LLM Trader Bot operates through a sophisticated multi-step process that combines market analysis, AI decision-making, and automated execution:

### 1. Market Data Collection
- **Real-time Data Sync**: Market data is continuously collected from AsterDex for all supported trading assets
- **Price Feeds**: Current prices, volume, and market trends are gathered

### 2. Account Synchronization
- **Portfolio Sync**: AsterDex account data is synchronized to the local PostgreSQL database
- **Position Tracking**: Open positions, balances, and trading history are updated in real-time
- **Risk Assessment**: Current exposure and margin levels are monitored

### 3. AI Prompt Construction
The system builds comprehensive prompts for Grok AI that include:
- **System Prompt**: Core trading strategy and risk management guidelines
- **Market Data**: Asset candles, technical indicators, and price movements for each tracked asset
- **Portfolio State**: Current AsterDex open positions, available balance

### 4. AI Decision Making
- **Grok AI Analysis**: The constructed prompt is sent to Grok AI for analysis
- **Decision Output**: AI provides structured responses with specific trading recommendations
- **Risk Evaluation**: Each recommendation includes risk assessment and position sizing

### 5. Trade Execution
Based on the AI response, the system executes the recommended actions:

#### Possible Trading Actions:
- **OPEN Long Position**: Enter a bullish position on an asset
- **OPEN Short Position**: Enter a bearish position on an asset  
- **CLOSE Position**: Exit existing positions based on AI recommendations
- **HOLD Position**: Maintain current positions without changes
- **DO Nothing**: No action required based on current market conditions

#### Execution Process:
- **API Integration**: Trades are executed automatically through the AsterDex API
- **Order Management**: Position sizing, stop-losses, and take-profits are set according to AI recommendations
- **Confirmation**: All trades are logged and confirmed before execution
- **Monitoring**: Ongoing position monitoring and management

### 6. Performance Tracking
- **Real-time Dashboard**: Live performance metrics and position tracking
- **Trade Analytics**: Detailed analysis of successful and unsuccessful trades
- **Risk Metrics**: Continuous monitoring of portfolio risk and exposure
- **Historical Data**: Complete trading history with performance attribution

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   React Frontend │    │   Backend API   │    │   PostgreSQL    │
│   (clientWeb)    │◄──►│   (Node.js)     │◄──►│   Database      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                               │
                               ▼
                       ┌─────────────────┐    ┌─────────────────┐
                       │   Grok AI API   │    │  AsterDex API   │
                       │   (Analysis)    │    │   (Trading)     │
                       └─────────────────┘    └─────────────────┘
```

## Disclaimer

**⚠️ Risk Warning**: Cryptocurrency trading involves substantial risk and may result in significant financial losses. This bot is provided for educational and research purposes. Users should thoroughly understand the risks involved and never trade with funds they cannot afford to lose. Past performance does not guarantee future results.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
