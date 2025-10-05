# 🧰 DB-Forge Client Libraries

Official client libraries and SDKs for the **DB-Forge Database-as-a-Service** platform. Connect to DB-Forge from Python, C++, or use the interactive terminal interface.

[![GitHub](https://img.shields.io/github/license/Trafexofive/DB-Forge-Clients)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.8+-blue.svg)](https://python.org)
[![C++](https://img.shields.io/badge/C++-17+-blue.svg)](https://isocpp.org)

## 🚀 Quick Start

### Python Client
```bash
pip install dbforge-client
```

```python
from dbforge_client import DBForgeClient

client = DBForgeClient("http://db.localhost:8081", "your-api-key")
client.create_database("my-app")
db = client.get_database("my-app")
result = db.execute("CREATE TABLE users (id INT, name TEXT)")
```

### C++ Client  
```bash
# Install dependencies
sudo apt-get install libcurl4-openssl-dev nlohmann-json3-dev

# Build and install
git clone https://github.com/Trafexofive/DB-Forge-Clients.git
cd DB-Forge-Clients/cpp
mkdir build && cd build && cmake .. && make && sudo make install
```

```cpp
#include <dbforge/client.hpp>

dbforge::Client client("http://db.localhost:8081", "your-api-key");
client.create_database("cpp-app");
auto db = client.get_database("cpp-app");
db.execute("CREATE TABLE products (id INT, name TEXT)");
```

### Interactive TUI
```bash
pip install dbforge-tui
dbforge-tui
```

## 📦 Available Clients

| Language | Status | Features | Installation |
|----------|--------|----------|--------------|
| **🐍 Python** | ✅ Ready | Sync/Async, CLI, Full API | `pip install dbforge-client` |
| **🔧 C++** | ✅ Ready | High Performance, Type Safe | Build from source |
| **🖥️ TUI** | ✅ Ready | Interactive Terminal UI | `pip install dbforge-tui` |
| 🦀 Rust | 🔄 Planned | Safe systems client | Coming soon |
| ☕ Java | 🔄 Planned | JVM ecosystem | Coming soon |
| 🐹 Go | 🔄 Planned | Native Go client | Coming soon |

## 🏗️ Client Features

### Core Functionality
- ✅ **Database Lifecycle** - Create, delete, list databases
- ✅ **SQL Operations** - Execute queries, DDL, DML
- ✅ **Connection Management** - Automatic connection handling
- ✅ **Error Handling** - Comprehensive exception system
- ✅ **Authentication** - API key authentication
- ✅ **Type Safety** - Language-appropriate type systems

### Advanced Features
- ✅ **Async Support** (Python) - Non-blocking operations
- ✅ **Connection Pooling** (C++) - High-performance scenarios
- ✅ **Interactive Interface** (TUI) - Visual database management
- ✅ **CLI Tools** - Command-line database operations
- ✅ **Configuration Management** - Environment variables, config files

## 📚 Documentation

- **[🧠 Context Guide](context.md)** - Complete LLM context for this repository
- **[🐍 Python Client](python/README.md)** - Python library documentation
- **[🔧 C++ Client](cpp/README.md)** - C++ library documentation  
- **[🖥️ TUI Client](tui/README.md)** - Terminal interface documentation

## 🔧 Development Setup

```bash
# Clone repository
git clone https://github.com/Trafexofive/DB-Forge-Clients.git
cd DB-Forge-Clients

# Setup all clients
make setup

# Run tests
make test

# Build packages
make build

# Clean build artifacts
make clean
```

## 📖 Usage Examples

### Basic Operations
```python
# Python - Synchronous
from dbforge_client import DBForgeClient

client = DBForgeClient("http://db.localhost:8081", "development-api-key-12345")

# Database management
databases = client.list_databases()
client.create_database("my-app-db")

# SQL operations
db = client.get_database("my-app-db")
db.execute("CREATE TABLE users (id INT PRIMARY KEY, name TEXT)")
db.execute("INSERT INTO users (name) VALUES (?)", ("Alice",))
result = db.execute("SELECT * FROM users")
```

```python
# Python - Asynchronous  
import asyncio
from dbforge_client import AsyncDBForgeClient

async def main():
    client = AsyncDBForgeClient("http://db.localhost:8081", "development-api-key-12345")
    
    await client.create_database("async-db")
    db = await client.get_database("async-db")
    
    await db.execute("CREATE TABLE products (id INT, name TEXT, price REAL)")
    await db.execute("INSERT INTO products VALUES (?, ?, ?)", (1, "Widget", 9.99))
    
    result = await db.execute("SELECT * FROM products")
    print(result.fetchall())

asyncio.run(main())
```

```cpp
// C++ - Modern RAII design
#include <dbforge/client.hpp>
#include <iostream>

int main() {
    try {
        dbforge::Client client("http://db.localhost:8081", "development-api-key-12345");
        
        // Database management
        auto databases = client.list_databases();
        client.create_database("cpp-app");
        
        // SQL operations
        auto db = client.get_database("cpp-app");
        db.execute("CREATE TABLE inventory (id INT, item TEXT, quantity INT)");
        db.execute("INSERT INTO inventory VALUES (?, ?, ?)", 1, "Gadget", 50);
        
        // Query with results
        auto result = db.execute("SELECT * FROM inventory WHERE quantity > ?", 10);
        for (const auto& row : result) {
            std::cout << "Item: " << row["item"] << " (Qty: " << row["quantity"] << ")\n";
        }
        
    } catch (const dbforge::Exception& e) {
        std::cerr << "Error: " << e.what() << std::endl;
        return 1;
    }
    
    return 0;
}
```

### Error Handling
```python
# Python error handling
from dbforge_client.exceptions import DatabaseNotFound, DBForgeException

try:
    client.create_database("existing-db")
except DatabaseExists:
    print("Database already exists")
except DBForgeException as e:
    print(f"API Error: {e.status_code} - {e.message}")
```

```cpp
// C++ error handling
try {
    client.create_database("existing-db");
} catch (const dbforge::DatabaseExists& e) {
    std::cout << "Database already exists\n";
} catch (const dbforge::Exception& e) {
    std::cout << "API Error: " << e.status_code() << " - " << e.what() << "\n";
}
```

## 🔐 Authentication

All clients use API key authentication:

```bash
# Environment variable (recommended)
export DBFORGE_API_KEY="your-api-key-here"

# Or pass directly to client
client = DBForgeClient(api_key="your-api-key-here")
```

**Development**: Use `development-api-key-12345` with local DB-Forge instances.

## 🧪 Testing

```bash
# Test all clients
make test

# Test specific client
cd python/ && pytest
cd cpp/build/ && make test
cd tui/ && python -m pytest
```

## 🤝 Contributing

1. **Fork** this repository
2. **Create** feature branch: `git checkout -b feature/new-client-lang`
3. **Implement** client following existing patterns
4. **Add** comprehensive tests and examples
5. **Update** documentation
6. **Submit** pull request

### Adding New Language Support
1. Create `{language}/` directory
2. Implement core client classes
3. Add examples and tests
4. Update main README
5. Follow existing patterns for consistency

## 🔗 Related Projects

- **[DB-Forge MK1](https://github.com/Trafexofive/DB-Forge-MK1)** - Main platform repository
- **[DB-Forge Docs](https://github.com/Trafexofive/DB-Forge-MK1/tree/main/docs)** - Complete documentation

## 📊 Performance

| Client | Sync Ops/sec | Async Ops/sec | Memory Usage | Build Time |
|--------|--------------|---------------|--------------|------------|
| Python | ~1,000 | ~5,000 | ~50MB | N/A |
| C++ | ~10,000 | TBD | ~5MB | ~30s |
| TUI | Interactive | N/A | ~30MB | N/A |

*Benchmarks run on local development setup. Production performance may vary.*

## 🐛 Troubleshooting

### Common Issues

**Connection Refused**
```bash
# Check DB-Forge is running
curl http://db.localhost:8081/admin/gateway/stats

# Check Docker containers
docker ps | grep db-forge
```

**Authentication Failed**
```bash
# Verify API key
curl -H "X-API-Key: development-api-key-12345" http://db.localhost:8081/admin/databases
```

**Build Issues (C++)**
```bash
# Ubuntu/Debian dependencies
sudo apt-get install build-essential cmake libcurl4-openssl-dev nlohmann-json3-dev

# macOS dependencies  
brew install cmake curl nlohmann-json
```

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

---

**Need help?** 
- 📖 Check [context.md](context.md) for complete development guidance
- 🐛 Open an issue for bugs or feature requests  
- 💬 Join discussions for questions and ideas

**Ready to integrate DB-Forge into your application? Start with the client for your preferred language above!** 🚀