# Bitmax AI Server

A comprehensive DeFi AI trading platform with MCP (Model Context Protocol) integration, featuring automated trading bots, portfolio management, and real-time market data.

## 🚀 Features

- **Automated Trading Bots**: Grid, DCA, Rebalance, and Arbitrage strategies
- **Portfolio Management**: Real-time portfolio tracking and updates
- **MCP Integration**: AI agent tools for strategy management
- **Live Market Data**: Integration with DeFiLlama for real-time prices
- **RESTful API**: Complete CRUD operations for strategies, portfolios, and trades
- **Cron Jobs**: Automated strategy execution with configurable intervals
- **Database Support**: PostgreSQL (production) and SQLite (development)

## 🏗️ Architecture

```
app/
├── main.py              # FastAPI application entry point
├── config.py            # Environment configuration
├── db.py                # Database connection and session management
├── models.py            # SQLModel database models
├── schemas.py           # Pydantic request/response schemas
├── bots.py              # Trading bot implementations
├── executor.py          # Trade execution engine
├── defi.py              # DeFiLlama API client
├── cron.py              # Scheduled job management
├── mcp_tools.py         # MCP server and tools
└── routes/
    ├── strategies.py    # Strategy management endpoints
    ├── portfolio.py     # Portfolio management endpoints
    └── trades.py        # Trade history endpoints
```

## 🛠️ Installation

### Prerequisites

- Python 3.8+
- pip
- PostgreSQL (optional, for production)

### Quick Start

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd bitmax-ai-server
   ```

2. **Run the startup script**
   
   **Linux/Mac:**
   ```bash
   chmod +x run.sh
   ./run.sh
   ```
   
   **Windows:**
   ```cmd
   run.bat
   ```

3. **Manual Installation** (if scripts don't work)
   ```bash
   # Create virtual environment
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   # or
   venv\Scripts\activate     # Windows
   
   # Install dependencies
   pip install -r requirements.txt
   
   # Start server
   uvicorn app.main:app --reload --host 0.0.0.0 --port 9000
   ```

## ⚙️ Configuration

Create a `.env` file in the root directory:

```env
# Database Configuration
DB_URL=sqlite:///./bitmax_ai.db
# For PostgreSQL: DB_URL=postgresql+psycopg://user:password@host:port/database

# OpenAI API Key (optional, for MCP integration)
OPENAI_API_KEY=your_openai_api_key_here

# Cron job interval in seconds
CRON_SECONDS=60
```

## 📚 API Documentation

Once the server is running, visit:
- **Swagger UI**: http://localhost:9000/docs
- **ReDoc**: http://localhost:9000/redoc
- **Health Check**: http://localhost:9000/health

### Key Endpoints

#### Strategies
- `POST /api/strategies/` - Create a new strategy
- `GET /api/strategies/` - List all strategies
- `GET /api/strategies/{id}` - Get strategy details
- `PUT /api/strategies/{id}` - Update strategy
- `DELETE /api/strategies/{id}` - Delete strategy
- `POST /api/strategies/{id}/go_live` - Start strategy
- `POST /api/strategies/{id}/pause` - Pause strategy

#### Portfolio
- `GET /api/portfolio/{owner}` - Get portfolio
- `POST /api/portfolio/{owner}` - Update portfolio
- `GET /api/portfolio/` - List all portfolios

#### Trades
- `GET /api/trades/` - List trades (with filters)
- `GET /api/trades/{id}` - Get trade details
- `GET /api/trades/owner/{owner}` - Get trades by owner
- `GET /api/trades/strategy/{strategy_id}` - Get trades by strategy

## 🤖 Trading Bots

### Grid Trading
Buy low, sell high in grid steps:
```json
{
  "name": "ETH Grid",
  "bot_type": "grid",
  "symbol": "ETH",
  "params": {
    "lower": 2000,
    "upper": 3000,
    "grid_count": 10,
    "order_size": 100
  }
}
```

### Dollar Cost Averaging (DCA)
Buy fixed USD amount regularly:
```json
{
  "name": "BTC DCA",
  "bot_type": "dca",
  "symbol": "BTC",
  "params": {
    "amount_usd": 100
  }
}
```

### Portfolio Rebalancing
Maintain target allocation percentages:
```json
{
  "name": "60/40 Portfolio",
  "bot_type": "rebalance",
  "symbol": "ETH",
  "params": {
    "target_allocation": 0.6,
    "rebalance_threshold": 0.05
  }
}
```

### Arbitrage
Find price differences between sources:
```json
{
  "name": "ETH Arbitrage",
  "bot_type": "arbitrage",
  "symbol": "ETH",
  "params": {
    "arbitrage_threshold": 0.02,
    "arbitrage_amount": 100
  }
}
```

## 🔧 MCP Integration

The server includes MCP (Model Context Protocol) tools for AI agent integration:

- `mcp_list_strategies` - List all strategies
- `mcp_get_trading_logic` - Get AI explanation of strategy
- `mcp_create_strategy` - Create new strategy
- `mcp_start_strategy` - Start a strategy
- `mcp_stop_strategy` - Stop a strategy

## 🗄️ Database Models

### Strategy
- `id`: Primary key
- `name`: Strategy name
- `owner`: Strategy owner
- `bot_type`: Type of bot (grid, dca, rebalance, arbitrage)
- `symbol`: Trading symbol (e.g., ETH, BTC)
- `base_asset`: Base currency (default: USDC)
- `params_json`: Strategy parameters
- `status`: Strategy status (draft, live, paused)
- `created_at`, `updated_at`: Timestamps

### Portfolio
- `id`: Primary key
- `owner`: Portfolio owner
- `holdings_json`: Portfolio holdings
- `updated_at`: Last update timestamp

### Trade
- `id`: Primary key
- `owner`: Trade owner
- `strategy_id`: Associated strategy
- `symbol`: Traded symbol
- `side`: Buy or sell
- `price`: Trade price
- `qty`: Trade quantity
- `notional`: Trade value
- `meta_json`: Additional metadata
- `created_at`: Trade timestamp

## 🚦 Status Codes

- `200`: Success
- `201`: Created
- `400`: Bad Request
- `404`: Not Found
- `422`: Validation Error
- `500`: Internal Server Error

## 🔍 Development

### Running Tests
```bash
# Install test dependencies
pip install pytest pytest-asyncio

# Run tests
pytest
```

### Code Style
```bash
# Install linting tools
pip install black flake8

# Format code
black app/

# Lint code
flake8 app/
```

## 📝 License

This project is licensed under the MIT License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## 📞 Support

For support and questions:
- Create an issue in the repository
- Check the API documentation at `/docs`
- Review the logs for error details

## 🔄 Changelog

### v0.1.0
- Initial release
- Core trading bot implementations
- MCP integration
- RESTful API
- Portfolio management
- Real-time market data integration
