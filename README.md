*****OpenCart Test Automation Framework*****

Selenium WebDriver automation framework for the OpenCart demo e-commerce application,
built with Java, TestNG, Maven, and the Page Object Model (POM).
It automates the main customer flows and generates HTML reports with screenshots on failure.    


****Table of Contents*****
Features
Tech Stack
Framework Architecture
Project Structure
Automated Test Scenarios
Prerequisites
Setup and Installation
Running the Tests
Reports


****Features******
Page Object Model design for maintainable, reusable code
TestNG for test grouping, priorities, assertions, and data providers
Data-driven testing using Excel / DataProvider
Cross-browser execution (Chrome, Firefox, Edge) through a configurable property
Explicit waits to avoid flaky tests
Automatic screenshot capture on test failure
Extent Reports (HTML) with pass/fail details
Log4j2 logging
Config-driven setup (URL, browser, credentials) through config.properties
Maven build with testng.xml suites for smoke and regression runs


********Framework Architecture*********
Test Classes (TestNG)
        │
        ▼
Page Objects (locators + actions per page)
        │
        ▼
Base Layer (driver setup, waits, utilities)
        │
        ▼
Config / Test Data / Reports / Logs
Test classes hold test logic and assertions only.
Page classes hold locators and page actions.
Base classes handle browser setup, teardown, and common helpers.
Utilities cover waits, screenshots, Excel reading, and property reading.


**********Project Structure**********
opencart-automation/
│
├── pom.xml
├── testng.xml
├── README.md
│
├── src/
│   ├── main/java/
│   │   ├── pages/
│   │   │   ├── HomePage.java
│   │   │   ├── LoginPage.java
│   │   │   ├── RegistrationPage.java
│   │   │   ├── SearchResultsPage.java
│   │   │   ├── ProductPage.java
│   │   │   ├── CartPage.java
│   │   │   └── CheckoutPage.java
│   │   └── utils/
│   │       ├── DriverFactory.java
│   │       ├── WaitUtils.java
│   │       ├── ScreenshotUtils.java
│   │       ├── ExcelUtils.java
│   │       └── ConfigReader.java
│   │
│   └── test/
│       ├── java/
│       │   ├── base/BaseTest.java
│       │   ├── tests/
│       │   │   ├── LoginTest.java
│       │   │   ├── RegistrationTest.java
│       │   │   ├── SearchTest.java
│       │   │   ├── CartTest.java
│       │   │   └── CheckoutTest.java
│       │   └── listeners/TestListener.java
│       └── resources/
│           ├── config.properties
│           ├── log4j2.xml
│           └── testdata/TestData.xlsx
│
├── reports/          # HTML reports
├── screenshots/      # Failure screenshots
└── logs/             # Log files



*******Automated Test Scenarios**********
Module	Scenarios Automated
Registration	Valid registration, duplicate email, mandatory field validation
Login	Valid login, invalid credentials, empty fields, logout
Search	Valid keyword, no-result keyword, search by category


******Prerequisites********
Java JDK 17 or later
Maven 3.8+
Google Chrome / Firefox / Edge installed
Git
IntelliJ IDEA or Eclipse (optional)


******Reports******

After execution, open:

Extent Report: reports/ExtentReport.html
Screenshots (on failure): screenshots/
Logs: logs/
TestNG default report: test-output/index.html
