# 🧰 DB-Forge Client Libraries - LLM Context Guide

## Repository Overview
**DB-Forge-Clients** contains official client libraries and SDKs for the DB-Forge Database-as-a-Service platform. This repository provides easy-to-use interfaces in multiple programming languages to interact with DB-Forge instances.

## 🏗️ Architecture

### **Supported Languages**
- **Python** - Full-featured client with sync/async support
- **C++** - High-performance native client library  
- **TUI** - Terminal User Interface (Python-based)

### **Client Features**
- Database lifecycle management (create, delete, list)
- SQL query execution with result handling
- Connection management and pooling
- Authentication and error handling
- Asynchronous and synchronous operations

## 📁 Repository Structure

```
DB-Forge-Clients/
├── python/                          # Python client library
│   ├── dbforge_client/              # Main package
│   │   ├── __init__.py              # Package exports
│   │   ├── client.py                # Synchronous client
│   │   ├── async_client.py          # Asynchronous client
│   │   ├── database.py              # Database operations
│   │   ├── exceptions.py            # Custom exceptions
│   │   └── cli.py                   # Command-line interface
│   ├── examples/                    # Usage examples
│   ├── tests/                       # Unit tests
│   ├── setup.py                     # Package configuration
│   └── requirements.txt             # Dependencies
├── cpp/                             # C++ client library
│   ├── include/                     # Header files
│   │   └── dbforge/                 # Main headers
│   │       ├── client.hpp           # Client class
│   │       ├── database.hpp         # Database operations
│   │       ├── exceptions.hpp       # Exception classes
│   │       └── types.hpp            # Type definitions
│   ├── src/                         # Implementation files
│   ├── examples/                    # C++ examples
│   ├── tests/                       # Unit tests
│   ├── CMakeLists.txt              # Build configuration
│   └── README.md                    # C++ specific docs
├── tui/                             # Terminal User Interface
│   ├── src/dbforge_tui/            # TUI package
│   │   ├── main.py                  # Entry point
│   │   ├── config.py                # Configuration
│   │   ├── api/                     # API layer
│   │   └── widgets/                 # UI components
│   ├── requirements.txt             # Dependencies
│   └── setup.py                     # Package setup
├── context.md                       # This context file
├── README.md                        # Main documentation
└── Makefile                         # Development commands
```

## 🐍 Python Client

### **Key Classes**
- `DBForgeClient` - Main synchronous client
- `AsyncDBForgeClient` - Asynchronous client  
- `Database` - Database operations wrapper
- `DBForgeException` - Base exception class

### **Installation**
```bash
cd python/
pip install -e .
# Or from PyPI (when published)
pip install dbforge-client
```

### **Basic Usage**
```python
from dbforge_client import DBForgeClient

# Initialize client
client = DBForgeClient(
    base_url="http://db.localhost:8081",
    api_key="your-api-key"
)

# List databases
databases = client.list_databases()

# Create database
client.create_database("my-app-db")

# Get database handle
db = client.get_database("my-app-db")

# Execute SQL
result = db.execute("CREATE TABLE users (id INT, name TEXT)")
result = db.execute("INSERT INTO users VALUES (?, ?)", (1, "Alice"))
users = db.execute("SELECT * FROM users").fetchall()
```

### **Async Usage**
```python
import asyncio
from dbforge_client import AsyncDBForgeClient

async def main():
    client = AsyncDBForgeClient(
        base_url="http://db.localhost:8081",
        api_key="your-api-key"
    )
    
    # Async operations
    databases = await client.list_databases()
    await client.create_database("async-db")
    
    db = await client.get_database("async-db")
    result = await db.execute("SELECT * FROM sqlite_master")
    
asyncio.run(main())
```

## 🔧 C++ Client

### **Key Classes**
- `dbforge::Client` - Main client class
- `dbforge::Database` - Database operations
- `dbforge::QueryResult` - Query results wrapper
- `dbforge::DBForgeException` - Exception hierarchy

### **Build Requirements**
- C++17 or later
- CMake 3.12+
- libcurl (for HTTP requests)
- nlohmann/json (for JSON parsing)

### **Build & Install**
```bash
cd cpp/
mkdir build && cd build
cmake ..
make
sudo make install
```

### **Basic Usage**
```cpp
#include <dbforge/client.hpp>

int main() {
    // Initialize client
    dbforge::Client client("http://db.localhost:8081", "your-api-key");
    
    // List databases
    auto databases = client.list_databases();
    
    // Create database
    client.create_database("cpp-app-db");
    
    // Get database handle
    auto db = client.get_database("cpp-app-db");
    
    // Execute SQL
    db.execute("CREATE TABLE products (id INT, name TEXT, price REAL)");
    db.execute("INSERT INTO products VALUES (?, ?, ?)", 1, "Widget", 9.99);
    
    // Query with results
    auto result = db.execute("SELECT * FROM products");
    for (const auto& row : result) {
        std::cout << "Product: " << row["name"] << " ($" << row["price"] << ")\n";
    }
    
    return 0;
}
```

## 🖥️ TUI Client

### **Features**
- Interactive terminal interface
- Database browser and manager
- SQL query editor with syntax highlighting
- Real-time connection monitoring
- Configuration management

### **Installation & Usage**
```bash
cd tui/
pip install -e .

# Run TUI
dbforge-tui

# Or with custom config
dbforge-tui --config ~/.dbforge/config.yaml
```

### **Key Components**
- `Dashboard` - System overview and stats
- `DatabaseManager` - Database CRUD operations
- `QueryEditor` - SQL editor with execution
- `TableBrowser` - Browse tables and data
- `ConnectionMonitor` - Active connections view

## 🔐 Authentication

### **API Key Authentication**
All clients use API key authentication with the `X-API-Key` header:

```python
# Python
client = DBForgeClient(api_key="your-api-key-here")

# C++  
dbforge::Client client("http://...", "your-api-key-here");

# Environment variable (all clients)
export DBFORGE_API_KEY="your-api-key-here"
```

### **Development vs Production**
- **Development**: Use fixed key `development-api-key-12345`
- **Production**: Use secure generated keys

## 🛠️ Development Workflow

### **Setup Development Environment**
```bash
# Clone repository
git clone https://github.com/Trafexofive/DB-Forge-Clients.git
cd DB-Forge-Clients

# Setup Python client
cd python/
pip install -e ".[dev]"
pytest

# Setup C++ client  
cd ../cpp/
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Debug
make && make test

# Setup TUI
cd ../../tui/
pip install -e ".[dev]"
python -m dbforge_tui.main
```

### **Running Tests**
```bash
# Python tests
cd python/ && pytest

# C++ tests  
cd cpp/build/ && make test

# TUI tests
cd tui/ && pytest

# All tests (from root)
make test
```

### **Building Packages**
```bash
# Python wheel
cd python/ && python setup.py bdist_wheel

# C++ library
cd cpp/build/ && make package

# TUI package
cd tui/ && python setup.py bdist_wheel
```

## 📚 API Reference

### **Common Operations**

#### **Database Management**
```python
# List all databases
databases = client.list_databases()

# Create database
client.create_database("my-db")

# Delete database  
client.delete_database("my-db")

# Check if database exists
exists = client.database_exists("my-db")
```

#### **SQL Operations**
```python
# Get database handle
db = client.get_database("my-db")

# Execute DDL
db.execute("CREATE TABLE users (id INT PRIMARY KEY, name TEXT)")

# Execute DML with parameters
db.execute("INSERT INTO users (id, name) VALUES (?, ?)", (1, "Alice"))

# Query with results
result = db.execute("SELECT * FROM users WHERE id = ?", (1,))
rows = result.fetchall()

# Get single row
row = result.fetchone()
```

#### **Error Handling**
```python
from dbforge_client.exceptions import DBForgeException, DatabaseNotFound

try:
    client.create_database("existing-db")
except DatabaseExists as e:
    print(f"Database already exists: {e}")
except DBForgeException as e:
    print(f"API error: {e}")
```

### **Configuration**
```python
# Client configuration
client = DBForgeClient(
    base_url="http://db.localhost:8081",
    api_key="your-api-key",
    timeout=30,          # Request timeout
    max_retries=3,       # Retry failed requests
    verify_ssl=True      # SSL verification
)
```

## 🔧 Extending the Clients

### **Adding New Language Support**
1. Create directory: `{language}/`
2. Implement core classes:
   - Client (HTTP API wrapper)
   - Database (SQL operations)
   - Exceptions (error handling)
3. Add examples and tests
4. Update main README.md

### **Adding New Features**
1. Update API client classes
2. Add corresponding tests  
3. Update documentation
4. Add examples demonstrating usage

### **Client Architecture Pattern**
```
Client Layer (HTTP/REST)
    ↓
Database Layer (SQL Operations)  
    ↓
Connection Layer (Network)
    ↓
DB-Forge API (FastAPI Backend)
```

## 🚨 Common Issues & Solutions

### **Connection Issues**
```bash
# Test connectivity
curl -H "X-API-Key: your-key" http://db.localhost:8081/admin/gateway/stats

# Check DNS resolution
ping db.localhost

# Verify Docker networking
docker network ls
```

### **Authentication Errors**
- Verify API key is correct
- Check `X-API-Key` header format
- Ensure DB-Forge backend is running

### **Build Issues (C++)**
```bash
# Install dependencies (Ubuntu/Debian)
sudo apt-get install libcurl4-openssl-dev nlohmann-json3-dev

# Clear build cache
rm -rf build/ && mkdir build && cd build && cmake ..
```

## 📊 Client Comparison

| Feature | Python | C++ | TUI |
|---------|--------|-----|-----|
| Sync API | ✅ | ✅ | ✅ |
| Async API | ✅ | ⚠️ | ✅ |
| Type Safety | ⚠️ | ✅ | ⚠️ |
| Performance | ⚠️ | ✅ | ⚠️ |
| Ease of Use | ✅ | ⚠️ | ✅ |
| Interactive | ❌ | ❌ | ✅ |

## 🎯 Working with This Repository

### **As an LLM Assistant, I can help with:**

1. **Adding new client languages** (Go, Rust, Java, etc.)
2. **Extending existing clients** with new features
3. **Improving error handling** and retry logic
4. **Adding connection pooling** and performance optimizations
5. **Creating more comprehensive examples**
6. **Building automated testing** and CI/CD
7. **Writing documentation** and tutorials
8. **Debugging client issues** and connectivity problems

### **Key Development Patterns:**
- **HTTP Client Pattern**: All clients wrap DB-Forge REST API
- **Database Handle Pattern**: Database objects encapsulate operations
- **Error Hierarchy**: Consistent exception/error handling
- **Configuration Pattern**: Consistent client initialization
- **Testing Pattern**: Unit tests + integration tests

### **Common Tasks:**
- Adding new API endpoints to clients
- Implementing connection pooling
- Adding batch operations
- Improving error messages
- Creating language-specific idioms
- Performance optimizations

---

**This context provides everything needed to work productively with the DB-Forge client libraries!** 🚀

Use this repository to quickly integrate DB-Forge into applications, create custom tools, or build new client libraries for additional programming languages.