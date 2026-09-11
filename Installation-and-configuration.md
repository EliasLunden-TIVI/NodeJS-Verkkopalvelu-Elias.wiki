## APP.JS

I created the `APP.JS` frame using this guide: [Link](https://github.com/TiViOpetus/NodeJsKertaus/wiki)

- **Express** and **Express-Handlebars** have been connected.
- The port has been set to **8080** (http://localhost:8080)
- Custom data and variables have been added.
- URL ruotes for different views / pages have been added

``` JS

// WEB SERVER TEST RUNNING ON NODE.JS //

// LIBRARIES & MODULES //

const express = require('express'); // Connects Express to the project
const {engine} = require('express-handlebars'); // Connects Handlebars to the project

// Creates Express server instance
const app = express(); 


// SETTINGS & CONFIGURATION //

// TCP port configuration 

const PORT = process.env.PORT || 8080; // The server port is set to 8080 (http://localhost:8080) 

app.use(express.static('public')); // Serves static (Image files, CSS files, JavaScript files) from the public folder

app.set('views', './views'); // Sets views folder for Handlebars templates

// Handlebars engine configuration 

app.engine('handlebars', engine());

app.set('view engine', 'handlebars'); // Sets Handlebars as the default template engine

// URL ROUTES //

// URL ROUTE FOR HOMEPAGE

app.get('/', (req, res) => { // '/' is Root of page

    // Testing data for a template
    let today = 'Wednesday';
    let food = 'Pizza';

    let dataToSend = {
        'dayName': today,
        'food': food
    };

    // Render homepage
    res.render('index', dataToSend);
});

// URL ROUTE FOR ABOUT PAGE

app.get('/about', (req, res) => {
    // Testing data
    let aboutData = {
        'team': 'TIVIpt24B'
    };

    // Render about page
    res.render('about', aboutData);
});

// RUN ENGINE & LOG // 

app.listen(PORT)
console.log('Started server on port', PORT)

// node app.js // to run server
// ctrl + c // to stop server

```

## Views & Public


I created the folders **Public** and **Views** to store their respective files

![Folderstructure](https://github.com/EliasLunden-TIVI/NodeJS-Verkkopalvelu-Elias/blob/main/docs/pictures/Views-and-Public.png?raw=true)

**Views** contains the "Pages" of the server. It has the `Main.handlebars` file which acts as the root of the other pages. 

**Public** contains shared files, such as pictures used by the website and `CSS` & `JSS` files.

### Index page:

- The Index page is the "Front page" 
- This page can be accessed trough http://localhost:8080
- This page features dynamic content trough variables in `app.js` ("We have Pizza on Wednesday") and ("Welcome to the homepage of our Node.js web server! This page is made by Elias")

![Picture of Index page](https://github.com/EliasLunden-TIVI/NodeJS-Verkkopalvelu-Elias/blob/main/docs/pictures/Page_Index.png?raw=true)

### App.JS:

``` JS

app.get('/', (req, res) => { // '/' is Root of page

    // Testing data for a template
    let today = 'Wednesday';
    let food = 'Pizza';

    let dataToSend = { // These variables are sent to the template / page.
        'dayName': today,
        'food': food,
        'body': "Welcome to the homepage of our Node.js web server! This page is made by Elias"
    };

    // Render homepage
    res.render('index', dataToSend); // The template / page is rendered with the variables sent to it.
});

```

### Index.handlebars:

``` HTML

<p>Tästä eteenpäin sivun sisältö on dynaamista. Palvelin luo tiedot ja lähettää ne tälle sivulle. Dynaamista dataa varten sivuille sijoitetaan paikkamerkkejä kaksinkertaisissa aaltosulkeissa. Paikkamerkit ovat JSON-objektien avaimia.
</p>

We have {{food}} on {{dayName}}. <!-- Data from the food and dayname variables is inserted here -->

<p>Alla on myös toinen testattava muuttuja:</p>

{{{body}}} <!-- Data from the body variable is inserted here -->

```

### About page:

- The about page is similar to the Index page in its contents. It has some dynamic content. ("I belong to: TIVI24B")
- The about page can be accessed either trough the link on the Index page or trough http://localhost:8080/about

![Picture of about page](https://github.com/EliasLunden-TIVI/NodeJS-Verkkopalvelu-Elias/blob/main/docs/pictures/Page_About.png?raw=true)

## Layouts

The `Views/layouts` folder contains the `main.handlebars` file

- The `main.handlebars` file acts as a "Root" for the other views.
- The file does not have any content but has the `HTML` `HEAD` of all other views. Any changes made to it will affect the other views.
- Trough `main.handlebars` you can change the HTML language, charset or link a stylesheet to the other views.


``` HTML 

<!DOCTYPE html>
<html lang="fi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Node-kertaus</title>
    <link rel="stylesheet" href="/css/style.css"> <!-- Link to the CSS file -->
</head>
<body>
    {{{body}}} <!-- This is where the data from the body variable is inserted -->
</body>
</html>

```

- For example I added an `CSS` style sheet that changes the About and Index pages.
- The `CSS` file is located in the `Public/CSS` folder.

``` CSS

p, h1, h2, h3, h4 {

    font-family : 'Roboto', sans-serif;
    
    color : white;


}

a {
    
    color : red;

    font-weight : bold;
}

header, footer, body {

    background-color : rgb(0, 0, 0);

    color : white;
}


```

- The `CSS` file has only small changes to `HTML` elements. I don't know how to alter the Dynamic elements from `APP.JS` yet.

### Nodemon

- Nodemon is a useful tool that allows the user to quickly preview changes to their `Node.js` project.
- It can be installed with the following command:

```Powershell
npm install -g nodemon
```
>[!TIP]
> The `-g` makes the download global, meaning that you dont have to install it seperately for every project.

![Nodemon front page](https://github.com/EliasLunden-TIVI/NodeJS-Verkkopalvelu-Elias/blob/main/docs/pictures/Nodemon-Installation.png?raw=true)

