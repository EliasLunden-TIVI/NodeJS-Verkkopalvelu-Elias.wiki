# Tervetuloa Minun NodeJS verkkopalvelu wikiin!

## Alkutoimet

- Tämä projekti on NodeJS + Nginx verkkopalvelu

Tähän ympäristöön on asennettu `Node.js`-kehitystyökalut ja ajoymppäristö.

- **Node JS:** [NodeJS-Etusivu](https://nodejs.org/en/download)

<img width="1920" height="600" alt="NodeJS-Asennus" src="https://github.com/user-attachments/assets/376cecf3-ea52-4c54-bfbd-85ba672f9812" />

Tytökalujen asennus tapahtuu `Powershell`-skriptin avulla. 


>[!NOTE]
> Jos koneessa ei ole sallittu skriptien suorittamista, suorita seuraava komento:



```powershell

Set-ExecutionPolicy -ExecutionPolicy RemoteSigned

```


Projektin luominen:

- Avaa projektikansio Visual Studio codessa
- Avaa konsoli Visual Studion yläpalkista (Kolme pistettä)
- Kirjoita seuraava komento:

``` powershell
npm init

```

- Tämä komento aloittaa Node.JS projektin luonnin.
- Tämän jälkeen konsoli pyytää sinua täyttämään kenttiä, kuten versiotunnus ja description kentät.
- Huomioitavimmat ovat  Entrypoint, Lisence ja Type.

Esimerkki lopputulos:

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
