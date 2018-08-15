## Prerequisites
### Git for Windows & macOS
- Download the correct and most recent **Git installer**:<br>[Git installer for Windows](https://git-scm.com/download/win) | [Git installer for macOS](https://git-scm.com/download/mac)
- Start the installer. The 'Git Setup' window will pop up.
- Complete the installation by following the prompts ('Next' and 'Finish'). The default options are pretty sensible for most users.
- Open **Windows PowerShell** or **macOS Terminal** (or Git Bash, if during installation you selected not to use Git from the default CLI), use it to run the following command.
- Verify the installation by typing **`git --version`**. The version number will be printed, for example `git version 2.17.1`.
### Git for Linux
- Open the terminal, use it to run the following commands.
- For users of **Ubuntu** / **Debian** / **Linux Mint** / **elementary OS**:<br>First, update your system's package list by typing **`sudo apt-get update -y`**<br>Second, install Git by typing **`sudo apt-get install -y git`**<br>
For users of **Fedora** / **openSUSE** / **CentOS** / **RHEL**:<br>First, update your system's package list by typing  **`sudo yum -y update`**<br>Second, install Git by typing **`sudo yum -y install git`**
- Verify the installation by typing **`git --version`**. The version number will be printed, for example `git version 2.17.1`.
### Git configuration (`git config`)
- Set a Git username by typing **`git config --global user.name "Bruce Wayne"`**
- Set your email address by typing **`git config --global user.email "bruce.wayne@wayneenterprises.com"`**
<p>*Use your true details, of course. These details will be associated with any commit you create.</p>

### Node.js for Windows & macOS
- Download the correct (according to your operating system) and most recent **Node.js installer** directly from [Nodejs.org - Downloads page](https://nodejs.org/en/download/)
- Start the installer. The 'Node.js Setup' window will pop up.
- Complete the installation by following the prompts ('Next' and 'Finish'). The default options are pretty sensible for most users.<br>
*** Notes ***<br>
(A) The setup automatically modifies the PATH variables in Windows, so that you can run npm commands from Windows PowerShell (or CMD, if you will).<br>
(B) [npm](https://www.npmjs.com) is bundled with Node.js.
- Open **Windows PowerShell** or **macOS Terminal**, use it to run the following command.
- Verify the installation by typing **`node -v`**. The version number will be printed, for example `v8.9.4`.

### Node.js for Linux
- Open the terminal, use it to run the following commands.
- For users of **Ubuntu** / **Debian** / **Linux Mint** / **elementary OS**:<br>First, add the Node.js repository by typing **`curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -`**<br>Second, install Node.js by typing **`sudo apt-get install -y nodejs`**<br>
- For users of **Fedora** / **openSUSE** / **CentOS** / **RHEL**:<br>First, add the Node.js repository by typing **`curl --silent --location https://rpm.nodesource.com/setup_8.x | sudo bash -`**<br>Second, install Node.js by typing **`sudo yum -y install nodejs`**<br>
*** Notes ***<br>
(A) Change the version number accordingly: `setup_9.x` for Node.js 9, `setup_10.x` for Node.js 10, etc.<br>
(B) The repository above is built and hosted by [NodeSource](https://nodesource.com). Support can be found on GitHub at [nodesource/distributions](https://github.com/nodesource/distributions).<br>
(C) [npm](https://www.npmjs.com) is bundled with Node.js.
- Verify the installation by typing **`node -v`**. The version number will be printed, for example `v8.9.4`.

### Node.js (including npm)
- Download the correct Node.js installer for your operating system via [NodeJS.org](https://nodejs.org/en/download).
- Install Node.js.
- Once installation is complete, verify the installation by typing **`node -v`**. The version number will be printed, for example `v8.9.4`.
- Go into your project directory by typing **`cd c:\path\to\project-name`**
- In the project directory, type **`npm install`**. The dependencies will be installed in the local 'node_modules' directory.<br>*You can view a list of dependencies by typing **`npm list -depth 0`**

## Installation
### Git
1. On GitHub, navigate to the main page of the repository/project.
2. Under the repository description, click **Clone or download**.
3. Under 'Clone with HTTPs' headline, copy the URL of the repository.
4. Open the relevant CLI (depending on your operating system), or simply open Git Bash.
5. Go into the parent directory (the location where you want to place the repository) by typing the path to that directory, for example **`cd c:\path\to\parent-of-project-name`**
6. In the parent directory, type **`git clone`**, and then paste the URL you copied in Step 2, for example **`git clone https://github.com/USERNAME/REPOSITORY-NAME`**
7. Press **Enter**. Your local repository will be created (as a clone of the original one).
8. - Download the relevant Node.js installer for your operating system via [NodeJS.org](https://nodejs.org/en/download).
   - Install Node.js.
   - Once installation is complete, verify the installation by typing **`node -v`**. The version number will be printed, for example `v8.9.4`.
   - Go into your project directory by typing **`cd c:\path\to\project-name`**
   - In the project directory, type **`npm install`**. The dependencies will be installed in the local 'node_modules' directory.<br>*You can view a list of dependencies by typing **`npm list -depth 0`**

### NPM
1. Open the CLI.
2. Go into the parent directory (the location where you want to place the package directory) by typing **`cd c:\path\to\parent-of-project-name`**
3. Type **`npm install <package-name>`**. The package will be installed along with its dependencies.

### Yarn
1. Open the CLI.
2. Go into the parent directory (the location where you want to place the package directory) by typing **`cd c:\path\to\parent-of-project-name`**
3. Type **`yarn add <package-name>`**. The package will be installed along with its dependencies.

### CDN
Place the following code within `<head>` element of your HTML document.
```
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/packagename/1.0.3/filename.min.js">
```
Place the following script at the bottom of the `<body>` element of your HTML document.
```
<script src="https://cdnjs.cloudflare.com/ajax/libs/packagename/1.0.3/filename.min.css"></script>
```
### Download the source code - for development & customization
This includes (or may include) inline comments, prologue comments, documentation, reports, build tools, test tools, documents (.md, .txt, .pdf, .odt), vendor libraries, optional dependencies. Use it to make your own ready-to-use edition.  
1. [Download the source code](https://example.com).
2. - Download Node.js via [NodeJS.org](https://nodejs.org/en/download) (the official website of Node.js)
   - Install Node.js.
   - Verify the installation by typing **`node --version`**
   - Go into your project directory by typing **`cd c:\path\to\project-name`**
   - Type **`npm install`**. The dependencies will be installed in the local 'node_modules' directory.

### Download the compiled code - for production
This does NOT include inline comments, prologue comments, documentation, reports, build tools, test tools, documents (.md, .txt, .pdf, .odt), vendor libraries, optional dependencies. Also, many files are (or may be) minified. Simply copy the files to the relevant directorys of your webapp, and use it as is.  
[Download the compiled code](https://example.com).