# QA Automation Framework

## Overview
This project is an automated testing framework developed to validate the application's functionality efficiently. It uses Selenium WebDriver with Java to execute automated test cases, reducing manual effort and improving software quality.

## Features
- UI Automation Testing
- Cross-browser execution
- Page Object Model (POM)
- TestNG Test Execution
- Detailed Test Reports
- Logging Support
- Screenshot Capture on Failure

## Tech Stack
- Java
- Selenium WebDriver
- TestNG
- Maven
- Git
- Jenkins (CI/CD)
- Extent Reports

## Project Structure

src
├── main
│ ├── pages
│ ├── utilities
│ └── base
├── test
│ ├── testcases
│ └── resources

## Prerequisites
- Java 17+
- Maven
- Git
- Chrome Browser
- IDE (IntelliJ IDEA or Eclipse)

## Installation

1. Clone the repository
```
git clone <repository-url>
```

2. Navigate to the project
```
cd project-name
```

3. Install dependencies
```
mvn clean install
```

## Running Tests

Run all tests:

```
mvn test
```

Run a specific TestNG suite:

```
mvn test -DsuiteXmlFile=testng.xml
```

## Reporting

After execution, reports are available in:

```
/test-output
```

or

```
/ExtentReports
```

## Author

Saikat Ghosh

Software Test Engineer

Java | Selenium | TestNG | API Testing | SQL | Git | Jenkins

## License

This project is intended for learning and demonstration purposes.
