# 🤖 Robust SQL Copilot

An AI-powered SQL assistant that enables users to interact with SQL databases using natural language. Generate SQL queries, explore database schemas, retrieve records, and perform data analysis through an interactive conversational interface.

## 📸 Project Output

### AI-Powered SQL Copilot Interface

<img width="100%" alt="AI SQL Copilot Interface" src="https://github.com/user-attachments/assets/5c95a2ec-1932-4159-86fe-134a2b52bde4" />

### SQL Database Query Results

<img width="100%" alt="SQL Database Query Results" src="https://github.com/user-attachments/assets/2507c341-140f-4cfe-8377-d9d25e0d64e4" />

## 📖 Project Overview

**Robust SQL Copilot** is an AI-powered assistant designed to simplify database interactions through natural language conversations.

Users can connect their SQL databases and perform database operations without manually writing complex SQL queries.

The assistant generates SQL queries, executes them against the connected database, and presents results through an interactive chat interface.

## 🏗️ System Architecture

![System Architecture](Text2SQL-Architecture.jpg)

## ✨ Key Features

- **Natural Language to SQL:** Convert natural language questions into SQL queries.
- **Database Connectivity:** Connect and interact with SQL databases.
- **Conversational AI:** Communicate with databases through an interactive chat interface.
- **Database Schema Exploration:** Explore tables, columns, and database structures.
- **SQL Query Generation:** Generate queries for filtering, joins, aggregations, and subqueries.
- **Real-Time Query Execution:** Execute generated SQL queries on the connected database.
- **Data Visualization:** Explore and analyze query results using Jupyter Notebook.
- **Query Optimization:** Assist users in improving SQL query performance.
- **Customizable SQL Queries:** Access and modify generated SQL queries.
- **AI Model Integration:** Integrate OpenAI-compatible language models.
- **Interactive User Interface:** Chat-based interface powered by Chainlit.

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Backend development |
| Chainlit | Conversational user interface |
| MySQL | Relational database |
| SQL | Database querying |
| DeepSeek | AI language model |
| OpenAI SDK | AI API integration |
| FreeModel API | AI model provider |
| Jupyter Notebook | Code execution and data analysis |
| Qdrant | Vector storage |
| Git & GitHub | Version control |

## ⚙️ How It Works

1. Configure the SQL database connection.
2. Start the Jupyter Notebook server.
3. Launch the Chainlit application.
4. Enter a question using natural language.
5. The AI assistant analyzes the user's request.
6. The assistant generates an appropriate SQL query.
7. The query is executed against the connected database.
8. Results are returned through the interactive chat interface.

## 📋 Prerequisites

Before running the project, make sure you have:

- Python
- MySQL Server
- Git
- A valid OpenAI-compatible API key
- Jupyter Notebook
- Chainlit

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/aniketashokbhise/Robust-SQL-Copilot.git
cd Robust-SQL-Copilot
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Linux / macOS:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

## 🗄️ Database Configuration

Make sure MySQL Server is running.

Create a database if it does not already exist:

```sql
CREATE DATABASE IF NOT EXISTS mydb;

USE mydb;
```

Configure your database connection in `assistant.py`.

```python
SQl_Engine = Text2SQL(
    model_name="deepseek-v4.1-flash-1017",
    api_key=os.environ["OPENAI_API_KEY"],
    db_type="mysql",
    host="localhost",
    port=3306,
    username="root",
    password=os.environ["DB_PASSWORD"],
    database="mydb",
    db_url=None,
    hybrid=False,
    add_additional_context=True,
    max_attempts=10
)
```

Update the database configuration according to your local MySQL setup.

## 🔐 Environment Variables

The application requires the following environment variables:

| Variable | Description |
|----------|-------------|
| `DB_PASSWORD` | MySQL database password |
| `OPENAI_API_KEY` | AI provider API key |
| `OPENAI_BASE_URL` | OpenAI-compatible API endpoint |
| `JUPYTER_URL` | Jupyter server address |
| `JUPYTER_TOKEN` | Jupyter authentication token |

Never commit API keys, database passwords, or authentication tokens to GitHub.

## ▶️ How to Run the Project

### Terminal 1 — Start Jupyter Notebook

Activate the virtual environment:

```powershell
.\venv\Scripts\Activate.ps1
```

Generate a Jupyter authentication token:

```powershell
$env:JUPYTER_TOKEN=[guid]::NewGuid().ToString("N")
```

Display and copy the generated token:

```powershell
$env:JUPYTER_TOKEN
```

Start the Jupyter server:

```powershell
python -m notebook --port=8888 --ip=127.0.0.1 --IdentityProvider.token="$env:JUPYTER_TOKEN" --no-browser
```

Keep this terminal running.

### Terminal 2 — Start Chainlit

Open another terminal and activate the virtual environment:

```powershell
.\venv\Scripts\Activate.ps1
```

Configure environment variables:

```powershell
$env:DB_PASSWORD="YOUR_MYSQL_PASSWORD"
$env:OPENAI_API_KEY="YOUR_API_KEY"
$env:OPENAI_BASE_URL="https://freemodel.in/v1"
$env:JUPYTER_URL="127.0.0.1:8888"
$env:JUPYTER_TOKEN="YOUR_JUPYTER_TOKEN"
```

Use the same Jupyter token generated in Terminal 1.

Start the Chainlit application:

```powershell
python -m chainlit run assistant.py -w --port 8080
```

### Access the Application

Open your browser and navigate to:

**http://localhost:8080**

Both Jupyter Notebook and Chainlit must remain running.

## 💬 Example Queries

Interact with the SQL Copilot using natural language:

- Show all tables in my database.
- Display all records from the students table.
- Count the total number of students.
- Show students with marks greater than 80.
- Explain the structure of the students table.
- Find the average marks of students.
- Generate a SQL query using joins.
- Display query results in tabular format.

These examples require the corresponding tables and columns to exist in your database.

## 🎯 Use Cases

- Natural language database querying
- Business data analysis
- Database schema exploration
- SQL learning and practice
- Automated report generation
- AI-assisted database management
- Interactive data exploration

## 🔒 Security Recommendations

- Keep API keys and passwords private.
- Use environment variables for sensitive configuration.
- Use a dedicated database user with limited permissions.
- Review AI-generated SQL before executing sensitive operations.
- Avoid using production databases for initial testing.
- Keep the Jupyter server restricted to localhost.

## 🔮 Future Enhancements

- Enhanced data visualization dashboard
- Query history management
- Export query results to CSV and Excel
- Multiple database connection management
- User authentication and authorization
- Improved AI response validation
- Cloud deployment
- Advanced SQL query optimization

## 👨‍💻 Maintainer

**Aniket Bhise**

- GitHub: [aniketashokbhise](https://github.com/aniketashokbhise)

## 🙏 Acknowledgements

Thanks to the original open-source project contributors and the developers of Python, Chainlit, Jupyter, Qdrant, and the AI technologies used in this project.

---

⭐ If you find this project useful, consider giving the repository a star!
