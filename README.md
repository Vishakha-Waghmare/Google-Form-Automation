# Google Form Automation

## Project Overview
This project automates Google Form interactions using Selenium WebDriver with Java. It uses TestNG for test execution and Gradle for project build management.

The project follows a reusable wrapper approach to perform browser actions and execute automation test cases.

## Technologies Used
- Java 11
- Selenium WebDriver 4.21.0
- TestNG 6.9.10
- Gradle
- Chrome Browser

## Test Cases
- Automated test scenarios are implemented in `TestCases.java`.
- Reusable browser interaction methods are maintained in `Wrappers.java`.
- Test execution is configured through `testng.xml`.

## Project Structure
```text
Google-Form-Automation/
├── gradle/
│   └── wrapper/
├── src/
│   ├── main/
│   │   └── java/demo/
│   │       └── App.java
│   └── test/
│       ├── java/demo/
│       │   ├── TestCases.java
│       │   └── wrappers/
│       │       └── Wrappers.java
│       └── resources/
│           └── testng.xml
├── build.gradle
├── gradlew
└── gradlew.bat
```

## How to Run

### Prerequisites
1. Install Java 11 or later.
2. Install Google Chrome.
3. Install Git.
4. Use an IDE such as Visual Studio Code or IntelliJ IDEA.

### Execution Steps

**Step 1: Clone the repository**

```bash
git clone https://github.com/Vishakha-Waghmare/Google-Form-Automation.git
```

**Step 2: Navigate to the project directory**

```bash
cd Google-Form-Automation
```

**Step 3: Open the project in your IDE**

Open the cloned project folder in Visual Studio Code or IntelliJ IDEA.

**Step 4: Run the automation tests**

For Git Bash / Linux / macOS:
```bash
./gradlew clean test
```
For Windows Command Prompt:
```bash
gradlew.bat clean test
```
**Step 5: Verify the test execution**

- Gradle builds the project.
- TestNG executes the configured test cases.
- Check the terminal output for the test execution result.

## Repository Details

**GitHub Repository:** [Google Form Automation](https://github.com/Vishakha-Waghmare/Google-Form-Automation)

## Author

**Vishakha Waghmare**
