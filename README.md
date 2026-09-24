# 🎨 UseFiglet – ASCII Art with Node.js

A simple Node.js project created to learn how to use the **Figlet npm package** to generate stylish ASCII-art text directly in the terminal.

This project also demonstrates how to use **ES Module syntax (`import`)** in Node.js.

## 🚀 Features

* Generate ASCII-art text in the terminal
* Use the `figlet` npm package
* Practice ES Module `import` syntax
* Handle errors using a callback
* Simple Node.js project structure

## 🛠️ Technologies Used

* **Node.js**
* **JavaScript**
* **ES Modules**
* **npm**
* **Figlet**

## 📂 Project Structure

```text
Usefiglet/
│
├── index.js          # Main application file
├── package.json      # Project configuration and dependency
├── package-lock.json # Dependency lock file
└── README.md         # Project documentation
```

## 📦 NPM Package

This project uses the **Figlet** package:

```json
"figlet": "^1.11.0"
```

Figlet is used to convert normal text into large ASCII-art characters. The repository imports it as an ES module and uses `figlet()` to generate the output.

## 💻 How It Works

The main code imports Figlet:

```javascript
import figlet from "figlet";
```

Then it generates ASCII art:

```javascript
figlet("Hello World I am Ganesh !!", function (err, data) {
    if (err) {
        console.log("Something went wrong...");
        console.dir(err);
        return;
    }

    console.log(data);
});
```

The generated ASCII art is printed directly in the terminal.

## 🔄 Application Flow

```text
Start Node.js Application
          ↓
    Import Figlet
          ↓
     Pass Text
          ↓
   Figlet Generates
     ASCII Art
          ↓
    Print to Terminal
```

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Ganesh-Machale/Usefiglet.git
```

### 2. Navigate to the Project

```bash
cd Usefiglet
```

### 3. Install Dependencies

```bash
npm install
```

This installs the Figlet dependency specified in `package.json`.

### 4. Run the Application

```bash
node index.js
```

## 🖥️ Expected Output

The program converts:

```text
Hello World I am Ganesh !!
```

into large ASCII-art text and displays it in the terminal.

The exact appearance depends on the Figlet font/default configuration.

## 📚 ES Modules

This project also demonstrates the modern JavaScript module system.

The `package.json` contains:

```json
"type": "module"
```

This allows the project to use:

```javascript
import figlet from "figlet";
```

instead of the CommonJS `require()` syntax.

### ES Module

```javascript
import figlet from "figlet";
```

### CommonJS

```javascript
const figlet = require("figlet");
```

This project specifically practices the ES Module approach.

## 🧠 What I Learned

Through this project, I learned:

* How to install and use an npm package
* How `figlet` generates ASCII art
* How to use `import` in Node.js
* How ES Modules work
* How `"type": "module"` affects Node.js
* How to handle callback errors
* How to execute a Node.js application from the terminal
* How to read package dependencies from `package.json`

## 🎯 Purpose of the Project

The main purpose of this project is to practice **Node.js modules and npm packages** through a small and easy-to-understand application.

It is part of my journey toward learning backend development with Node.js and Express.js.

```text
JavaScript
    ↓
Node.js
    ↓
ES Modules
    ↓
NPM Packages
    ↓
Express.js
    ↓
Backend Development
```

## 🔮 Future Improvements

Possible improvements include:

* Allow users to enter custom text
* Add different Figlet fonts
* Create a command-line interface
* Accept text through command-line arguments
* Add interactive terminal options
* Create a small ASCII-art generator
* Build an Express.js version with a web interface

## 👨‍💻 Author

**Ganesh Machale**

Full Stack Web Developer | MERN Stack Developer

### GitHub

https://github.com/Ganesh-Machale

### Repository

https://github.com/Ganesh-Machale/Usefiglet

---

⭐ If you found this project useful, consider giving the repository a star!

### 🏷️ Topics

`Node.js` `JavaScript` `ESModules` `NPM` `Figlet` `ASCIIArt` `BackendDevelopment` `NodeJS`
