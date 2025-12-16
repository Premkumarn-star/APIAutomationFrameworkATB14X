# 🚀 API Automation Framework using Rest Assured (Java)

### 👨‍💻 Author: **Premkumar Nimbal**

A **robust, scalable, and CI/CD‑ready API Automation Framework** built using **Rest Assured + Java**, designed to test **Restful Booker CRUD APIs** following **real‑world industry standards**.

---

## 🌟 Project Overview

This framework is designed to help **QA Engineers, Automation Testers, and SDETs** build **clean, maintainable, and production‑ready API automation suites**.

### ✨ Key Highlights

✅ Complete End‑to‑End REST API Automation
✅ Hybrid Framework Architecture (Data‑Driven + Modular)
✅ CI/CD Integration with Jenkins
✅ Parallel Execution using TestNG
✅ Rich & Interactive Allure Reports
✅ Integration & Regression Test Coverage
✅ Clean Code, Reusable Utilities & Best Practices

---

## ▶️ Run the Test Suite

```bash
mvn test -Dsurefire.suiteXmlFiles=testng.xml
```

📸 **Execution Preview** <img width="1130" src="https://github.com/PramodDutta/APIAutomationRestAssured/assets/1409610/69f398b3-8798-4fba-a091-3b1e321dcc7d">

---

## 🛠️ Tech Stack

| 🔧 Tool / Library   | 📘 Purpose                      |
| ------------------- | ------------------------------- |
| ☕ Java (JDK 22+)    | Programming Language            |
| 🧪 Rest Assured     | REST API Automation             |
| 📦 Maven            | Build & Dependency Management   |
| ✅ TestNG            | Test Execution & Parallelism    |
| 📊 Apache POI       | Test Data Handling              |
| 🧠 AssertJ          | Fluent Assertions               |
| 🔁 Jackson & GSON   | Serialization / Deserialization |
| 📝 Log4j            | Logging & Debugging             |
| 📈 Allure           | Advanced Reporting              |
| 🧱 Hybrid Framework | Scalable Architecture           |
| 🤖 Jenkins          | CI/CD Automation                |

---

## 🗂️ Framework Architecture

📸 **Framework Components Overview**
![Framework](https://github.com/PramodDutta/APIAutomationFramworkATB6x/assets/1409610/98bbc62d-7837-4bdc-900b-b214c675af6d)

---

## 🔁 CI/CD Execution (Jenkins)

📸 **Jenkins Pipeline Execution** <img width="1262" src="https://github.com/PramodDutta/APIAutomationRestAssured/assets/1409610/2d58bf82-0ffb-4fcb-a2d9-cf26920fa7b5">

✔️ Automated build
✔️ Automated test execution
✔️ Allure report generation

---

## ⚙️ Maven Configuration (pom.xml)

```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-surefire-plugin</artifactId>
      <version>3.3.0</version>
      <configuration>
        <suiteXmlFiles>
          <suiteXmlFile>${suiteXmlFile}</suiteXmlFile>
        </suiteXmlFiles>
      </configuration>
    </plugin>
  </plugins>
</build>
```

### ▶️ Execute Using Maven

```bash
mvn clean test -DsuiteXmlFile=testng.xml
```

---

## ⚡ Parallel Test Execution

```xml
<suite name="All Test Suite" parallel="methods" thread-count="2">
```

🚀 Benefits:

* Faster execution time
* Efficient resource utilization
* Scalable test runs

---

## 🔗 Integration Test Execution

```bash
mvn clean test -DsuiteXmlFile=testng-integration.xml
```

### 🔍 Covered Scenarios

✔️ Token Generation
✔️ Booking Creation
✔️ Update Booking
✔️ Delete Booking
✔️ End‑to‑End Validation

---

## 📊 Allure Reporting

### ▶️ Serve Allure Report

```bash
allure serve allure-results/
```

📸 **Allure Dashboard Preview**
![Allure](https://github.com/PramodDutta/APIAutomationFramworkATB6x/assets/1409610/79ba2093-a1b7-4b36-ba16-9a6827af7afe)

---

## 🧾 Allure Setup Guide

### 1️⃣ Install Allure (Mac)

```bash
brew install allure
```

### 2️⃣ Add Allure Dependency

```xml
<dependency>
  <groupId>io.qameta.allure</groupId>
  <artifactId>allure-testng</artifactId>
  <version>2.13.0</version>
</dependency>
```

### 3️⃣ Configure Allure Maven Plugin

```xml
<plugin>
  <groupId>io.qameta.allure</groupId>
  <artifactId>allure-maven</artifactId>
  <version>2.10.0</version>
  <configuration>
    <reportVersion>2.13.0</reportVersion>
  </configuration>
</plugin>
```

### 4️⃣ Generate & Open Report

```bash
mvn clean test
allure generate target/allure-results --clean -o allure-report
allure open allure-report
```

---

## 🧪 POSTMAN Assignment Scenarios

### ✅ CRUD Operations with Authorization

1️⃣ Create ➝ Update ➝ Get ➝ Verify
2️⃣ Create ➝ Delete ➝ Verify Not Found
3️⃣ Get Existing ➝ Update ➝ Verify
4️⃣ Create ➝ Delete
5️⃣ Invalid Payload Validation
6️⃣ Update on Deleted Booking ID

### ✅ Single Request Validation

✔️ HTTP Status Code
✔️ Response Headers
✔️ Response Body Assertions

---

## 📦 Postman Collection Coverage

✔️ Restful Booker CRUD APIs
✔️ Test Scripts using Snippets
✔️ Hardcoded Integration Scenarios

---

## 🌟 Why Choose This Framework?

✅ Industry‑Standard Architecture
✅ CI/CD Friendly & Scalable
✅ Parallel Execution Support
✅ Advanced Assertions & Validations
✅ Real‑World API Testing Scenarios
✅ Professional Reporting Dashboards

---

## 📩 Connect With Me

🔗 **LinkedIn** – Professional Network
🌐 **Portfolio** – Projects & Case Studies
🎥 **YouTube** – Automation & AI Testing Tutorials

---

⭐ *If you find this project useful, don’t forget to star the repository!* ⭐
