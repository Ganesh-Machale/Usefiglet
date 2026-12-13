# UseFiglet – ASCII Art Text Generator

A simple Node.js project that uses the **Figlet** library to convert normal text into stylish ASCII-art text directly in the terminal.

## About the Project

Figlet is a JavaScript library that generates large ASCII text using different font styles.

In this project, I explored how to install and use the Figlet npm package in Node.js to display a customized message in an attractive terminal format.

The project prints:

**"Hello World I am Ganesh !!"**

in ASCII-art style.

## Technologies Used

- **Node.js** – JavaScript runtime environment.
- **JavaScript (ES Modules)** – Application logic.
- **Figlet** – ASCII text generation library.
- **npm** – Package management.

## Project Structure

```text
Usefiglet/
│
├── index.js
├── package.json
├── package-lock.json
├── node_modules/
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Ganesh-Machale/Usefiglet.git
```

### 2. Navigate to the Project Folder

```bash
cd Usefiglet
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Run the Project

```bash
node index.js
```

## Code Explanation

The project uses the Figlet library to convert normal text into ASCII-art text.

```javascript
import figlet from "figlet";

figlet("Hello World I am Ganesh !!", function (err, data) {
    if (err) {
        console.log("Something went wrong...");
        console.dir(err);
        return;
    }

    console.log(data);
});
```

### How It Works

1. Import the `figlet` package.
2. Pass a text message to the `figlet()` function.
3. Figlet converts the message into ASCII-art characters.
4. Display the generated output using `console.log()`.

## Package Configuration

The project uses the following dependency:

```json
{
    "dependencies": {
        "figlet": "^1.11.0"
    },
    "type": "module"
}
```

## Learning Outcomes

Through this project, I learned:

- How to install and use npm packages.
- How to work with third-party Node.js libraries.
- How to use ES Module imports.
- How callback functions work in JavaScript.
- How to handle errors in asynchronous operations.
- How to generate ASCII-art text using Figlet.

## Future Improvements

- Allow users to enter custom text.
- Explore different Figlet font styles.
- Add colored terminal output.
- Create an interactive command-line application.
- Add options to save generated ASCII art into a text file.

## Author

**Ganesh Machale**

GitHub: [Ganesh-Machale](https://github.com/Ganesh-Machale)

## Repository

[View Usefiglet on GitHub](https://github.com/Ganesh-Machale/Usefiglet)

---

⭐ If you find this project interesting, consider giving the repository a star.

**Built with Node.js and Figlet – Turning Simple Text into ASCII Art!**
