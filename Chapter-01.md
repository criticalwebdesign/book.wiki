Links, references, and footnotes from Chapter 1 - Networks

<img src="https://omundy.github.io/critical-web-design-book/assets/img/wiki/00-02-code-playground.png" alt="HTML, CSS, and Javascript in a new codepen.">
<div><small>See a slightly more advanced "Hello, World!" at <a href="https://bit.ly/cwd-codepen-hello-world" target="_blank">bit.ly/cwd-codepen-hello-world</a> </small></div>

## Create a Web Page with Codepen

Code playgrounds like https://github.dev, https://codepen.io, or https://glitch.com make it easy to test and share HTML, CSS, and Javascript in a “web environment.”

1. In Chrome, go to https://codepen.io
1. Click “Start Coding.” You will see an area where you can type HTML, CSS, and Javascript, as well as a preview window containing the outcome of your work.
1. Type the following code into the HTML section. Codepen will automatically refresh the preview window to show your updates. HTML is the language that structures the content of web pages.

```html
<h1>Hello, World!</h1>
```

4. Type the following code into the CSS section. As you can see, CSS is the language that controls the presentation of web pages.

```css
h1 {
	color: hotpink;
}
```

5. Type the following code into the Javascript section. Javascript is the language used to control the behavior of web pages. You can see in our screenshot in Figure 0.2 you will need to click the console button to see the output from console.log().

```js
console.log("Hello, World!");
```

6. We will be using codepen.io throughout this book. Feel free to continue experimenting or look through their examples. It might also be a good idea to create a free account to save your work.

## Create a Website with Glitch

Glitch is user-friendly, free to use, and provides sample or starter code that is easy to modify. In the following steps you will explore the Glitch interface then create and preview a new file.

1. Create a free account on Glitch at https://glitch.com.
2. Once you are logged in, press the “New Project” button. Select the first project type, “Glitch-hello-website” from the list.

<img src="https://omundy.github.io/critical-web-design-book/assets/img/wiki/01-12-glitchNewProject.png" alt="Screenshot of the New Project menu on Glitch.">
<div><small>Starter app options on Glitch.</small></div>

3. Notice the list of files on the left side panel. Read the contents of the first file you see, README.md, the common name used for a markdown (md) file that describes projects.
4. Click on index.html to see the Glitch starter HTML file. There are more tags in this page than we have introduced in the chapter. Look for those we have already discussed, like the html, head, body, and p tags.
5. Click the Preview button (located at the bottom of the browser window). While the preview pane in Glitch is handy, we recommend previewing the file in a new window which lets you drag the edges of the browser window to see how the page looks on different devices.
6. Press the + icon next to the Files folder. Create a new file and name it hello.html then press the “Add This File” button.

<img src="https://omundy.github.io/critical-web-design-book/assets/img/wiki/01-13-glitch-newFileCOMP.png" alt="Screenshot showing how to add a new file to a project on Glitch.">

7. In the hello.html document, to write the most basic code that produces “hello, world” in the browser, we will begin by adding the opening html tag. Type the word "html" between two angle brackets like so:

```html
<html></html>
```

8. Did you notice that Glitch adds the closing tag for you? Glitch, like other text editors, will autocomplete your tag. If it didn’t, you will need to manually type your closing tag, as you will see in our code snippet below. Now add the head section, including a title for the page (ours is “hello!”) and watch as Glitch closes tags that you open. Your code should look like this:

```html
<html>
	<head>
		<title>Hello!</title>
	</head>
</html>
```

> <b>Watch out!</b><br> Glitch will autocomplete tags when the code is written from left-to-right. If, for instance, you type the opening and closing angle brackets before typing the tag in between you may not see autocomplete in action.

9. Add the body section of the page. Your final code will look like this:

```html
<html>
	<head>
		<title>Hello!</title>
	</head>
	<body>
		<h1>Hello, World!</h1>
	</body>
</html>
```

10. When you preview your work in the browser, Glitch will default to the index.html page. To see the page you just coded, add its file path to the end of the URL. Our file is named “hello.html” so we will add that after the slash at the end of our path (Figure 1.14).

11. Back in the Glitch editor, add the following code below the h1 tag. Return to the preview page in the browser and refresh the page using the reload button or Command+r.

```html
<h1>Hello, World!</h1> <p>My first page</p>
```

> <b>Pro Tip: Key Commands</b><br> As we noted in the introduction, we are writing this book using Mac OS. Thus, when we instruct readers to refresh with Command+r, Windows users will (usually) translate this instruction to Control+r. For more information, consult the Introduction.

<img src="https://omundy.github.io/critical-web-design-book/assets/img/wiki/01-14-helloWorld.png" alt="Screenshot of hello.html in the browser showing the complete file path.">
<div><small>Preview hello.html from the Glitch interface. Be sure to amend the file path in the browser if you want to preview any files other than index.html.</small></div>

<details>
<summary>Glitch Tips</summary>

<ul>
<li>Each new project created in Glitch will have a randomly selected project name assigned to it. Choose Settings > Edit Project Details to rename it.</li>
<li>Glitch automatically saves your files for you.</li>
<li>Press the “Prettier” button at the top of the Glitch interface to automatically format your code to make it easy to read and organized.</li>
<li>If the Glitch environment ever seems "glitchy" try refreshing the page to fix the issue. You can check the Glitch status at <a href="http://status.glitch.com">http://status.glitch.com</a></li>
<li>Glitch organizes files differently than a regular website. You will see in our examples there is already a place for assets, and images are uploaded there. However, the styles.css and main.js files already exist in the project's root folder. You can add files to your Glitch project by pressing the plus icon (+) and adding a directory and file name such as <code>assets/css/styles.css</code> if you prefer to follow our exercise steps as they are written. Otherwise, be cautious regarding the file paths!</li>
<li>If you’re using Glitch, link to external stylesheets like so: <code>&lt;link rel="stylesheet" href="/styles.css" /&gt;</code></li>
<li>When we create a new index page on Glitch, the starter file includes an image. The image is viewable when we click on the assets link. We noticed two important pieces of information about this image file. First, the link to the image’s file path in index.html looked like this:
<code>https://cdn.glitch.global/8089e117-cfae-4f3f-b173-b5be4335806f/illustration.png?v=1705516038425</code> Here you can see the link to the image, “illustration.png” is saved on a site called glitch.global in a directory with a long string of numbers separated by dashes. It is being served by a content delivery network (the letters “cdn” tipped us off to this), which speeds the delivery of the image. Secondly, if you click into the Assets directory then click on an image, its details appear in a pop-up window. These details include the path to the file (the same one listed above) along with a button to make copying the path simple. You can use this area to copy and paste the file path of any images you upload to Glitch into your code.</li>
<li>When building pages in the Glitch editor we recommend closing the built-in Preview Pane and choosing the Preview option, “Preview in a new window” so that you can see only the Console messages related to your page in the DevTools. We encourage readers to prioritize viewing their work where the people would normally access it (in the web browser).</li>
<li>Remix any of these projects. Make sure you are logged in to Glitch or you may see an error message when you click on our Glitch templates!
<ul>
    <li><a href="https://glitch.com/edit/#!/cwd-chapter02">https://glitch.com/edit/#!/cwd-chapter02</a></li>
    <li><a href="https://glitch.com/edit/#!/cwd-chapter03">https://glitch.com/edit/#!/cwd-chapter03</a> - You will already have main.js</li>
    <li><a href="https://glitch.com/edit/#!/cwd-chapter04">https://glitch.com/edit/#!/cwd-chapter04</a> - You will already have all cat images in your assets folder, you simply need to insert the path to the image (go to Assets > click the image icon and copy its link)</li>
    <li><a href="https://glitch.com/edit/#!/cwd-chapter05">https://glitch.com/edit/#!/cwd-chapter05</a></li>
    <li><a href="https://glitch.com/edit/#!/cwd-chapter06">https://glitch.com/edit/#!/cwd-chapter06</a> - The index page only contains a heading labeling it a blank starter page. The code you will write is exemplified in the haiku.html file you will find in the example folder.</li>
    <li><a href="https://glitch.com/edit/#!/cwd-chapter07">https://glitch.com/edit/#!/cwd-chapter07</a></li>
    <li><a href="https://glitch.com/edit/#!/cwd-chapter08">https://glitch.com/edit/#!/cwd-chapter08</a> - To show our work for Module 8.1 separate from the results in Module 8.2, we created separate HTML and JS files in our Glitch project at <a href="https://cwd-chapter08.glitch.me/module02.html">https://cwd-chapter08.glitch.me/module02.html</a></li>
</ul>
</li>	
</ul>

</details>

## Git on the command line

Most basic Git tasks can be performed using a GUI like Github Desktop. However, performing these operations using the command line offers advanced controls in addition to making the process of creating a new repository clear.

1. Open your command line application and perform the following commands to create and initialize the project.

```bash
# Navigate to your Sites folder
cd ~/Sites

# Create a project folder and change into it
mkdir hello-website && cd hello-website

# Display your path to confirm you are in the directory directory
pwd
#-> /Users/<username>/Sites/hello-website

# Initialize Git inside this folder
git init

# Check the status to confirm git is now initialized
git status
```

2. In your Finder (or Explorer) drag the hello-website folder onto the VS Code icon in your Dock. This will open the whole project in the text editor.

3. Open index.html in VS Code. Add the following basic web page code and save your file.

```html
<html>
	<head></head>
	<body>
		Hello, World!
	</body>
</html>
```

4. Back in the command line, run the following to commit the file.

```bash
# Stage the file
git add index.html

# See that the file is now ready to commit
git status

# Create your first commit
git commit -m "First commit from the command line"

# Confirm there are no more changes
git status
```

5. In VS Code change the text inside the `<body>` tag of index.html to:

```html
<h1>Hello, World!</h1>
```

6. In command line, type `git diff` to see the modifications to this file. Those in green are additions, and red are deletions. Press `q` to exit and return to the prompt.

7. Commit the file in the command line

```bash
git commit -m "Second commit from the command line"
```

<img src="https://omundy.github.io/critical-web-design-book/assets/img/wiki/01-24-git-diff.png" alt="Terminal screenshot">
<div><small>The git diff command is a powerful feature that allows you to see what has changed in a file before or after you commit it to the repository.</small></div>

## Version Control

<img src="https://omundy.github.io/critical-web-design-book/assets/img/wiki/01-23-Gource-SRGB.png" alt="A still from a video visualizing the history of the development of the Python programming language.">
<div><small>The Gource project https://gource.io/ makes it possible to visualize the work performed in a Git repository over time. This screenshot is from a video (which you can find on their site) visualizing the history of the development of the Python language.</small></div>

## Install and Configure Git

There are many ways to install Git, depending on your operating system. You should first make sure you don't already have it installed. On the command line, running `git --version` will tell you the current version installed if you do. You might be prompted to install Git when you do this, which you can, or you can follow our recommended instructions.

<b>For MacOS</b>

1. Install the homebrew package manager using the install script at: https://brew.sh
1. Then run: brew install git

<b>For Windows</b>

1. Assuming you followed our instructions in the command line exercise, you installed Git when you installed Git Bash above. If not, you can download it here https://gitforwindows.org

<b>Both Mac and Windows</b>

Once installed, configure Git on the command line using the following commands, replacing the sample information with your own:

```text
git config --global user.name "Jane Doe"
git config --global user.email janedoe@example.com
```

While all Git tasks can be performed on the command line (see the tutorial in the wiki https://bit.ly/cwd-wiki-01), we will show you how to streamline the version control process using Github Desktop.

## Install Github Desktop

Github Desktop makes it easy to keep track and view information about your repositories, as well as list and push changes you make to your projects.

1. Download and install Github Desktop https://desktop.github.com
2. Create a Github account https://github.com/join and login to Github Desktop.

## Create a Website with Git

This exercise establishes best practices for setting up a new website project, including the index.html page, and tracking and publishing with Git. While you are working through this book, you will create a new folder and repository for the prompt in each chapter. This allows you to publish individual projects with unique URLs and keep your files organized.

1. In Github Desktop, choose File > New Repository.
1. In the dialog box that appears: Name the repository `hello-world`. The default location (`~/Documents/Github`) is fine. Check "Initialize the project with a README".
1. Click "Create Repository" This will create a new folder named hello-world inside `~/Sites` begin tracking it with Git.
1. Open the project folder in VS Code by choosing Repository > Open in Visual Studio Code
1. In VS Code, create a new file in the project and name it `index.html`
1. Add the html, head, and body elements that define the structure of an HTML file. Notice that VS Code will add the closing tags by default. Your code should look like the following:

```html
<html>
	<head>
		<title>Hello, World!</title>
	</head>
	<body>
		<h1>Hello, World!</h1>
	</body>
</html>
```

7. Save the file and preview your work in the web browser using any of these options:
    - In VS Code, right click the file and choose Open in Default Browser…
    - In Google Chrome, select File > Open File to locate the `index.html` file.
    - In the Finder, double click the file to open it in Chrome.
8. In Github Desktop, you can see the changes you've made to `index.html` highlighted in green with + signs to let you know they are additions to the file. Deletions will be highlighted in red and appear with a - sign.
9. Create your first commit by adding a commit message explaining the basics of your changes. Press commit to main and your commit will be saved in the git history. You can verify this under the History tab.

Congratulations! Not only have you created your first web page, you have also completed a basic Git workflow to edit and commit changes to a repository. In the next exercise you will post the repository on Github and set up Github Pages to publish this site to the WWW.

> <b>Pro Tip: Track Existing Projects with Github Desktop</b><br> If you already have a project on your computer you want to start tracking with git and/or publish with Github Pages you can drag the project folder into Github Desktop which will prompt you to initialize a new repository in the project (Figure 1.22).

<img src="https://omundy.github.io/critical-web-design-book/assets/img/wiki/01-23-github-desktop-first-commit.png" alt="">
<div><small>
Github Desktop with changes to the index.html file
</small></div>

## Resources

-   [Git & Github](Resources#git)
-   [HTML & CSS](Resources#html-css)
