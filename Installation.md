# Installation
## Git
1. On GitHub, navigate to the main page of the repository/project.
2. Under the repository name, click **Clone or download**.
3. Under 'Clone with HTTPs' headline, copy the URL of the repository .
4. Open the relevant CLI (depending on your operating system), or simply open Git Bash.
5. Change the current working directory to the location where you want the cloned repository/project to be made.
6. Type ``git clone``, and then paste the URL you copied in Step 2.
```
git clone https://github.com/USERNAME/REPOSITORY-NAME
```
7. Press **Enter**. Your local repository will be created (as a clone of the original one).

## NPM
Open the CLI and type
```
npm install <package-name>
```
## Yarn
Open the CLI and type
```
yarn add <package-name>
```
## CDN
Content Distribution Network hosts the packaged library with all compiled and minified components.
Simply place the following code within `<head>` element of your webpage.
```
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/packagename/1.0.3/filename.min.js">
```
Scripts (`<script>`) can be placed within the `<body>` element, or within the `<head>` element of an HTML document, or in both.  
Placing scripts at the bottom of the `<body>` element improves the display speed, because script compilation slows down the display.  
Place the following script at the bottom of the `<body>` element.
```
<script src="https://cdnjs.cloudflare.com/ajax/libs/packagename/1.0.3/filename.min.css"></script>
```
## Download the compiled code - for distribution
This does NOT include inline comments, prologue comments, documentation, reports, build tools, test tools, documents (.md, .txt, .pdf, .odt), optional dependencies. Also, many files are (or may be) minified.
[link](https://example.com)

## Download the source code - for development & customization
This includes (or may include) inline comments, prologue comments, documentation, reports, build tools, test tools, documents (.md, .txt, .pdf, .odt), optional dependencies.
[link](https://example.com)



http://learnsemantic.com/guide/download.html
