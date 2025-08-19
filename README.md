# budget-tracker-cli
A project for learning how to collaborate on github
# 💰 Budget Tracker CLI App

A simple command-line Python application for tracking income and expenses, categorized by type (e.g., food, transport, rent). This project is designed for learning Python basics and GitHub collaboration.

## 🛠 Features

- Add income and expenses
- Categorize transactions
- View summary reports
- Save data to file (JSON/CSV)
- Error handling and input validation

## 🔧 Technologies Used

- Python 3.x
- JSON (for data storage)
- Command-line interface (CLI)

## 🧑‍💻 How to Run

1. Clone the repo:
   ```bash
   git clone https://github.com/yourusername/budget-tracker-cli.git
   cd budget-tracker-cli
   👥 Team Roles
   
## Team Member	Role
Person 1	Data Storage (File handling with JSON/CSV)
Person 2	Expense & Income Modules
Person 3	Report Generator
Person 4	User Interface (CLI)
Person 5	Testing & GitHub Workflow Manager
🧪 Testing
Tests are located in the /tests folder. Run tests with:

## 📌 How to Contribute
Fork the repo or clone directly
Create a new branch:

## 🤝 Contribution Guide
Thank you for contributing to the Budget Tracker CLI App! This guide outlines the steps to follow when working on the project to ensure smooth collaboration for all team members.

### 📌 1. Get Access to the Repository
Make sure you are added as a collaborator on the project. If not, contact the team lead (Joseph) to invite you via GitHub.

### 🧪 2. Set Up Your Local Environment
If you haven’t already:
Clone the repository

### 🌿 3. Create a New Branch
Always create a new branch before making changes: use;
git checkout main
git pull origin main
git checkout -b feature/your-feature-name
Use descriptive branch names like:
feature/expense-module
bugfix/file-error
test/report-generator

### ✍️ 4. Make Changes and Commit
Write clear, focused code for your assigned task. Then:
git add .
git commit -m "Add: implemented expense module"
✅ Use clear commit messages in the format:
<Type>: <Short Description>
Example:
Add: income tracking module
Fix: incorrect balance calculation
Refactor: storage functions for clarity

### 🚀 5. Push Your Changes
git push origin feature/your-feature-name
🔁 6. Open a Pull Request (PR)
Go to the GitHub repo
Click Compare & pull request
Add a clear title and description of what you worked on
Link any related issues (e.g., Closes #3)
Assign a teammate to review

### ✅ 7. Review and Merge
Wait for another team member to review your code
Make any requested changes
Once approved, you or the reviewer can merge the PR
Never push directly to main unless it's a critical fix.

### 📦 8. Pull the Latest Changes Regularly
Before starting new work, always pull the latest from main:

git checkout main
git pull origin main

## 🧼 9. Code Style Guidelines
Keep code clean and readable
Use consistent formatting (e.g., 4-space indentation)
Add comments where necessary
Avoid large commits with many unrelated changes

## 🧪 10. Write Tests (If Applicable)
If you are creating functions or modules:
Add test cases under the tests/ directory
Use Python’s unittest module

### 💬 11. Communicate

Use GitHub Issues to:
Report bugs
Suggest new features
Ask for clarification

### 📁 Main Project Files

These are your core Python files:

main.py – The entry point that runs the CLI and connects all modules

expenses.py – Handles expense-related logic

income.py – Handles income-related logic

storage.py – Manages saving/loading data (JSON/CSV)

reports.py – Generates financial summaries and reports

ui.py – Manages command-line interaction (menus, prompts)

### 📁 Folder for Tests

A folder to hold unit tests:
tests/ – Directory for all test files
test_expenses.py
test_reports.py
(And others as needed
### 📁 Data Storage Folder
A place to store your data files:
data/ – Folder to store data files
records.json or records.csv
### 📝 Project Documentation Files
Files to help manage the project and guide contributors:
README.md – Describes the project, setup instructions, and usage
.gitignore – Prevents unnecessary files from being tracked
requirements.txt – (Optional) Lists Python dependencies
CONTRIBUTING.md – (Optional) Explains how to contribute to the project
