```html
<img alt="Project Cover" src="./src/extension/assets/githubcover-img.png" width="700">

<hr>

<h2>Automated Code Generation for React Unit Testing</h2>
<i>An Automated React Unit Test Generation Tool</i><br>
<a href="https://www.examin.dev/">Project Website</a> |
<a href="https://chrome.google.com/webstore/detail/examin/ihhopbmcfgkpjklemfdbhgingabdkcpe">Install Chrome Extension</a>

<hr>

<br>

[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/facebook/react/blob/master/LICENSE)
[![Version](https://badge.fury.io/gh/tterb%2FHyde.svg)]()
[![GitHub Release](https://img.shields.io/static/v1?label=release&message=1.0.0.1&color=brightgreen)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)]()
[![GitHub contributors](https://img.shields.io/static/v1?label=contributors&message=4&color=yellowgreen)]()

<h2>Features ⚡</h2>

<p>
Automated Code Generation for React Unit Testing is a developer-focused tool designed to simplify and automate the process of writing unit tests for React applications. The tool analyzes React components and automatically generates baseline unit test cases, helping developers reduce manual testing efforts, improve code reliability, and accelerate the software testing workflow.
</p>

<p>
It provides a Chrome DevTools extension that allows developers to select React components, generate corresponding unit tests, and customize the generated test cases according to their application requirements.
</p>

<ul>
  <li>Automated generation of React unit tests</li>
  <li>Selection of individual React components for testing</li>
  <li>Support for updating tests with component state changes</li>
  <li>Customizable generated test cases</li>
  <li>Integration with Chrome Developer Tools</li>
</ul>

<p>Getting Started:</p>

<ul>
  <li>Install the Chrome extension</li>
  <li>Install npm dependencies for Jest and Enzyme</li>
  <li>Navigate to the testing panel in Chrome Developer Tools</li>
  <li>Select the React components</li>
  <li>✨ Generate automated unit tests ✨</li>
</ul>

<img alt="Preview of Automated Test Generation" src="./src/extension/assets/main.png" width="700">

<h2>Installation 🔌</h2>

<p>To get started, manually install the extension in Chrome Developer Mode.</p>

<ol>
  <li>
    Clone the repository:<br>
    <code>git clone https://github.com/oslabs-beta/Examin.git</code>
  </li>
  <li>
    Install NPM packages:<br>
    <code>npm install</code>
  </li>
  <li>
    Create a build directory:<br>
    <code>npm run build</code>
  </li>
  <li>
    Load the unpacked extension from <code>src/extension</code> into Chrome.
  </li>
</ol>

<p>
<strong>NOTE:</strong> The React Developer Tools extension is also required for the tool to run, if you do not already have it installed in your browser.
</p>

<h2>How to Use ❓</h2>

<ol>
  <li>
    Install Jest and Enzyme for your React project:
    <ul>
      <li><code>npm install jest enzyme enzyme-adapter-react-16 @babel/core @babel/preset-env</code></li>
      <li>Add presets to your <code>.babelrc</code> file:<br>
      <code>{ "presets": ["@babel/preset-env", "@babel/preset-react"] }</code></li>
    </ul>
  </li>

  <li>Run the extension build using <code>npm run dev</code>.</li>

  <li>
    Navigate to the testing panel in Chrome DevTools:
    <ul>
      <li>Chrome must be in Developer Mode.</li>
      <li>Revise import statements as needed.</li>
    </ul>
  </li>

  <li>
    Add generated tests to your application:
    <ul>
      <li>Create a <code>__tests__</code> directory in the root directory.</li>
      <li>Add the generated JavaScript test files to the directory.</li>
      <li>Run tests using <code>jest</code> or <code>jest &lt;filename&gt;</code>.</li>
    </ul>
  </li>
</ol>

<br>
<img alt="Editing Import Statements Demo" src="./src/extension/assets/step3.gif" width="700">

<ul>
  <li>Editing import statements</li>
</ul>

<br>
<img alt="State Change and Component Selection Demo" src="./src/extension/assets/step2.gif" width="700">

<ul>
  <li>Updating tests with state changes</li>
  <li>Selecting components for generated tests</li>
</ul>

<h2>Compatibility</h2>

<ul>
  <li>Requires React v16.8.0 or higher</li>
  <li>Supports functional components and React Hooks</li>
  <li>Not yet compatible with component libraries or Context API</li>
</ul>

<h2>Troubleshooting ⁉️</h2>

<ul>
  <li><a href="https://jestjs.io/docs/getting-started">Jest Documentation</a></li>
  <li><a href="https://enzymejs.github.io/enzyme/">Enzyme Documentation</a></li>
  <li>
    Error: Unable to resolve dependency tree while installing
    <code>enzyme-adapter-react-16</code>
    <ul>
      <li>Add peerDependencies to your <strong>package.json</strong> file:</li>
    </ul>
    <pre>
"peerDependencies": {
  "react": "^16.8.0 || ^17.0.0",
  "react-dom": "^16.8.0 || ^17.0.0"
}
    </pre>
  </li>
</ul>

<h2>Contributing</h2>

<p>
The project was developed as an open-source initiative under the OS Labs technology accelerator. Please refer to the <a href="./contributing.md">contribution documentation</a> to learn more about participating in project improvements.
</p>
```# Automated-Code-Generation-for-testing
