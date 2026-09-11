# Welcome to my Node.js project wiki!

## Setup

- This project is an online `Node.js` + Nginx web service.

- This environment has `Node.js` development tools and a runtime environment.

- **Node.js:** [Node.js-home](https://nodejs.org/en/download)

<img width="1920" height="500" alt="NodeJS-Asennus" src="https://github.com/user-attachments/assets/376cecf3-ea52-4c54-bfbd-85ba672f9812" />

These tools can be downloaded trough a `Powershell` script


>[!TIP]
> If your computer permissions block you from running scripts, run the following command in Powershell:



```powershell

Set-ExecutionPolicy -ExecutionPolicy RemoteSigned

```


### Project creation:

- Open project folder in Visual studio code
- Open the terminal / console in Visual studio. It can be found under the three dots menu, near the top of the window.
- Run the following command in the Visual studio terminal:

``` powershell
npm init

```

- This command initializes the creation of the `Node.js` project.
- After running the command you will be prompted to configure the project settings inside the terminal.
- The most important configuration settings are Entrypoint, Licence, and Type.

### Example configuration:

``` Powershell

{
  "name": "nodejs-verkkopalvelu-elias",
  "version": "1.0.0",
  "description": "This is a NodeJS practice project by Elias Lunden.",
  "main": "app.js",
  "directories": {
    "doc": "docs"
  },
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/EliasLunden-TIVI/NodeJS-Verkkopalvelu-Elias.git"
  },
  "keywords": [
    "Node.JS",
    "Express",
    "Handlebars"
  ],
  "author": "Elias \"Nexu_ss\" Lunden",
  "license": "ISC",
  "type": "commonjs",
  "bugs": {
    "url": "https://github.com/EliasLunden-TIVI/NodeJS-Verkkopalvelu-Elias/issues"
  },
  "homepage": "https://github.com/EliasLunden-TIVI/NodeJS-Verkkopalvelu-Elias#readme"
}


Is this OK? (yes) 

```
