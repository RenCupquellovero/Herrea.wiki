## Requirements
- Python 3.10+
- pip
- SQLite (included by default)

## Steps

### 1. Clone the repository
```bash
git clone https://github.com/<yourname>/herrea.git
cd herrea
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Initialize the database
its not needed but useful to clean database after test

```bash
python - << 'EOF'
from app.db import init_db
init_db()
EOF
```

### 4. Run the server
```bash
python run.py
```

WebUI will be available at:
```
http://127.0.0.1:3000/
```
