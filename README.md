# Automated Code Generation for Testing

### An Automated React Unit Test Generation Tool

---

## Overview

Automated Code Generation for Testing is a developer-focused tool designed to simplify and automate the process of writing unit tests for React applications.

The tool analyzes React components and automatically generates baseline unit test cases, helping developers reduce manual testing efforts, improve code reliability, and accelerate the software testing workflow.

It provides a Chrome DevTools extension that allows developers to select React components, generate corresponding unit tests, and customize the generated test cases according to their application requirements.

## Features ⚡

- **Automated Test Generation:** Automatically generates React unit tests for application components.
- **Component Selection:** Allows developers to select specific React components for test generation.
- **State Change Testing:** Supports updating generated tests to account for component state changes.
- **Customizable Test Cases:** Enables developers to modify generated tests according to application requirements.
- **Developer Tools Integration:** Integrates directly with Chrome Developer Tools.

### Preview

![Preview of Automated Test Generation](./src/extension/assets/main.png)

## Installation 🔌

To get started, clone the repository and manually install the extension in Chrome Developer Mode.

1. Clone the repository:

   ```bash
   git clone git@github.com:Harshit-Dandriyal/Automated-Code-Generation-for-testing.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Automated-Code-Generation-for-testing
   ```

3. Install NPM packages:

   ```bash
   npm install
   ```

4. Build the extension:

   ```bash
   npm run build
   ```

5. Open Chrome Extensions, enable Developer Mode, and load the unpacked extension from the `src/extension` directory.

**Note:** The React Developer Tools extension is also required for the tool to run.

## How to Use ❓

1. Install Jest and Enzyme for your React project:

   ```bash
   npm install jest enzyme enzyme-adapter-react-16 @babel/core @babel/preset-env
   ```

2. Add the following presets to your `.babelrc` file:

   ```json
   {
     "presets": ["@babel/preset-env", "@babel/preset-react"]
   }
   ```

3. Run the extension using:

   ```bash
   npm run dev
   ```

4. Navigate to the testing panel in Chrome DevTools.

   - Chrome must be in Developer Mode.
   - Revise import statements as needed.

5. Add generated tests to your application.

   - Create a `__tests__` directory in your project's root directory.
   - Add the generated JavaScript test files to the directory.
   - Run tests using:

   ```bash
   jest
   ```

   Or run a specific test file:

   ```bash
   jest <filename>
   ```

### Editing Import Statements

![Editing Import Statements Demo](./src/extension/assets/step3.gif)

### State Changes and Component Selection

![State Change and Component Selection Demo](./src/extension/assets/step2.gif)

- Updating tests with state changes.
- Selecting components for generated tests.

## Compatibility

- Requires React v16.8.0 or higher.
- Supports functional components and React Hooks.
- Not yet compatible with component libraries or Context API.

## Troubleshooting ⁉️

- [Jest Documentation](https://jestjs.io/docs/getting-started)
- [Enzyme Documentation](https://enzymejs.github.io/enzyme/)

**Common Issue:** Unable to resolve dependency tree while installing `enzyme-adapter-react-16`.

Add peer dependencies to your `package.json` file:

```json
{
  "peerDependencies": {
    "react": "^16.8.0 || ^17.0.0",
    "react-dom": "^16.8.0 || ^17.0.0"
  }
}
```

## Contributing

Contributions and improvements are welcome. Please refer to the [contribution documentation](./contributing.md) to learn more about participating in the project.

---

**Repository:** [Automated Code Generation for Testing](https://github.com/Harshit-Dandriyal/Automated-Code-Generation-for-testing)
