# 🧰 DB-Forge Clients - Quick Reference

## Instant Setup

### Python
```bash
git clone https://github.com/Trafexofive/DB-Forge-Clients.git
cd DB-Forge-Clients/python
pip install -e .

# Basic usage
python -c "
from dbforge_client import DBForgeClient
client = DBForgeClient('http://db.localhost:8081', 'development-api-key-12345')
print('Databases:', client.list_databases())
"
```

### C++
```bash
git clone https://github.com/Trafexofive/DB-Forge-Clients.git
cd DB-Forge-Clients/cpp
mkdir build && cd build
cmake .. && make

# Run example
./examples/basic_example
```

### TUI
```bash
git clone https://github.com/Trafexofive/DB-Forge-Clients.git
cd DB-Forge-Clients/tui
pip install -e .
dbforge-tui
```

## Common Operations

### Database Management
```python
# Python
client = DBForgeClient("http://db.localhost:8081", "development-api-key-12345")
client.create_database("my-db")
client.list_databases()
client.delete_database("my-db")
```

```cpp
// C++
dbforge::Client client("http://db.localhost:8081", "development-api-key-12345");
client.create_database("my-db");
auto dbs = client.list_databases();
client.delete_database("my-db");
```

### SQL Operations
```python
# Python
db = client.get_database("my-db")
db.execute("CREATE TABLE users (id INT, name TEXT)")
db.execute("INSERT INTO users VALUES (?, ?)", (1, "Alice"))
result = db.execute("SELECT * FROM users")
```

```cpp
// C++
auto db = client.get_database("my-db");
db.execute("CREATE TABLE users (id INT, name TEXT)");
db.execute("INSERT INTO users VALUES (?, ?)", 1, "Alice");
auto result = db.execute("SELECT * FROM users");
```

## Development Commands

```bash
# Setup all clients
make setup

# Run all tests
make test

# Build packages
make build

# Clean build artifacts  
make clean

# Python specific
cd python/
pip install -e ".[dev]"
pytest

# C++ specific
cd cpp/
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Debug
make && make test
```

## Authentication

```bash
# Environment variable (recommended)
export DBFORGE_API_KEY="development-api-key-12345"

# Or in code
client = DBForgeClient(api_key="development-api-key-12345")
```

## Troubleshooting

### Quick Fixes
```bash
# Test DB-Forge connection
curl -H "X-API-Key: development-api-key-12345" http://db.localhost:8081/admin/gateway/stats

# Python import issues
pip install -e .
python -c "import dbforge_client; print('OK')"

# C++ build issues  
sudo apt-get install build-essential cmake libcurl4-openssl-dev nlohmann-json3-dev
```

### File Locations
```
python/dbforge_client/client.py        # Main Python client
cpp/include/dbforge/client.hpp         # Main C++ client  
tui/src/dbforge_tui/main.py           # TUI entry point
context.md                             # Complete context guide
```

## Error Handling

```python
# Python
from dbforge_client.exceptions import DatabaseNotFound, DBForgeException

try:
    client.create_database("test")
except DatabaseExists:
    print("Already exists")
except DBForgeException as e:
    print(f"Error: {e}")
```

```cpp
// C++
try {
    client.create_database("test");
} catch (const dbforge::DatabaseExists& e) {
    std::cout << "Already exists\n";
} catch (const dbforge::Exception& e) {
    std::cout << "Error: " << e.what() << "\n";
}
```

---
**💡 Tip: Check `context.md` for complete development guidance!**