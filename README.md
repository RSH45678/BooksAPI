# 📘 Books API Testing & Automation

## 🔍 Project Overview

This repository contains API test automation for the **Books API collection**, built using Postman and executed via Newman. It focuses on validating API functionality, ensuring data integrity, and automating test execution through CI pipelines.

---

## 🚀 Key Features

* ✅ Created and executed API tests for multiple endpoints
* 🔄 Automated CRUD (Create, Read, Update, Delete) operations
* 🧪 JavaScript-based test scripts for response validation
* 📊 Generated detailed HTML reports using Newman
* ⚙️ CI integration using GitHub Actions

---

## 📁 Project Structure

```
├── Day6_BooksAPI.postman_collection.json   # Postman collection for Books API
├── newman_HtmlReport/                      # Generated HTML test reports
└── README.md                               # Project documentation
```

---

## 🛠️ Tools & Technologies

* **Postman** – API test creation and management
* **Newman** – CLI tool to run Postman collections
* **JavaScript** – Writing assertions and validations
* **GitHub Actions** – Continuous Integration automation

---

## 🧪 Test Coverage

* API endpoint validation
* HTTP status code verification
* Response body validation
* Schema and data integrity checks
* Full CRUD workflow testing

---

## ▶️ Running Tests Locally

### Prerequisites

* Node.js installed
* Newman installed globally:

```bash
npm install -g newman
```

### Execute Tests

```bash
newman run Day6_BooksAPI.postman_collection.json -r html
```

### View Reports

After execution, open the generated HTML report inside:

```
newman_HtmlReport/
```

---

## 🔄 CI/CD Integration

This project uses **GitHub Actions** to:

* Automatically run API tests on push or pull requests
* Ensure continuous validation of API functionality
* Provide quick feedback on failures

---

## 📈 Reports

* HTML reports generated after every run
* Easy-to-read test summaries
* Includes pass/fail status and execution details

---

## 🎯 Conclusion

This project demonstrates a complete API testing workflow—from manual test creation to automated execution and CI integration—helping ensure robust and reliable API performance.

---
