Links, references, and footnotes from Chapter 1 - Networks




## Exercise 1.2.1 Create the Sites Folder

<!-- the more I teach different languages and tools via Github the more I realize that the default location ~/Documents/Github/ is perfectly acceptable. And, it's cross platform. We should discuss modifying this. -->

Web pages are composed of many different files, so it is essential to keep your web projects organized. Maintaining a similar folder structure also keeps your file paths consistent.  To keep your file paths organized and make it easier to follow the book, you should keep all your websites in one location that you will create on your hard drive now. 


> Author’s Note
File paths on the Web are case sensitive, so this will be the only time we ask you to create a file or folder starting with an uppercase character.

### For MacOS 

1. Go to the Finder (click the picture of the blue face in your Dock).
1. From the **Finder Menu** (the top menu bar) choose File > New Finder Window. 
1. From the Finder Menu, select Go > Home. You are looking at your user **home directory**. It should include folders such as “Applications, Desktop, Documents” and more. 
1. In the Home folder, create a new folder and call it “Sites.” This will be where you save all your files as you work on exercises throughout this book.
1. Show the file path to the folder you created by choosing View > Show Path Bar (Figure 1.18). Knowing a file's path makes it easier to navigate to your files in the Finder, on the command line, and ultimately, online.


![A screenshot of the Finder on MacOS.](images/01/01-17-mac-home-1-comp.png) 
Figure 1.17 A mac Finder window displayed as columns to see the file hierarchy. The Sites folder is created in the user’s home directory. Previous versions of MacOS included this folder, and will still display it with a special icon if you add a folder with this name. Display the path (at the bottom) by choosing View > Show Path Bar from the Finder top menu or by selecting the Sites folder and pressing Command+i to view an information window (left). 

### For Windows

1. Open a new File Explorer window.
1. Go to your home directory using one of the these options:
	1. Press the Windows key + R to open the Run program, type **%HOMEPATH%** and press OK.
	1. Or, at the top of the File Explorer window, click in the path bar and type **C:\Users** and press return, then double click the folder with your username.
1. You are now looking at your user home directory. 
1. In this folder, create a new folder called “Sites.” This will be where you save all your files as you work on exercises throughout this book. It's a good idea to pin this new Sites folder to your bookmarks so you can access it easily.










## Exercise 1.2.2 Install a Command Line Application

To perform basic commands you may need to install an application, depending on your operating system. Install and/or open the terminal as described below:
Mac: The Terminal application is already installed. Use Spotlight (Cmd+Space) to open.
Windows: Install and then open Git Bash [gitforwindows.org](https://gitforwindows.org) We recommend using the default settings during the installation when prompted.
Linux: [LXTerminal](https://www.raspberrypi.org/documentation/usage/terminal/) is already installed. Locate and open LXTerminal.

> Glitch Tip: A Terminal Alternative
> If you cannot install a terminal application (maybe you are in a university classroom where downloading applications is prohibitive), you can run the commands we discuss below in the Glitch terminal (Figure 1.18). Note, your username and home directory will be “app”.
> ![Screenshot of Terminal on Glitch](images/01/01-19-glitch-terminal.png) 
> Figure 1.18 Access the command line from the Terminal in Glitch using the button on the bottom panel. 








## Exercise 1.2.3 Perform Basic Commands on the Command Line

With your command line application open (Terminal or Git Bash) you should see a prompt — the $ % or # symbol — which designates where you will type commands (Figure 1.19).

![A screenshot of the MacOS Terminal.](images/01/01-20-Terminal-whoami-SRGB.png) 
Figure 1.19 A screenshot of the MacOS Terminal showing output from the whoami and pwd commands.


Run each of the commands in Table 1.2.1 by typing them, one at a time, at the prompt, followed by pressing the return (Enter on Windows) key. Type them in the order in which they appear. For readers using Glitch, at the time of writing, most of the prompts were successful in the Terminal. 
If you make a mistake press backspace to change your input. At any time you can use Ctl+c (the two keys at the same time) to cancel a command.

Command | Description
--- | ---
`whoami` | Display [the username of the current user](https://en.wikipedia.org/wiki/Whoami). From this point on we will use the term `<username>` to let you know to replace it with your username.
`cd ~/` | Change to your home directory. CD is short for change directory and ~/ (tilda with a forward slash) is a reference to your home directory. Use this command any time "go home".
`pwd` | Display the full path of your current folder, or [working directory](https://en.wikipedia.org/wiki/Pwd). By default your terminal should open in your home directory and (on Mac) will look like this: `/Users/<username>/`
`ls` | [List the files](https://en.wikipedia.org/wiki/Ls) in your current directory. 
`cd Sites` | Change into the new Sites directory you created above. Pro tip: press the tab key after the first few characters of a file or folder name to have the OS autocomplete the name.
`pwd` | Now that you have created these directories and changed to them, this command will show (on a Mac) the following path: `/Users/<username>/Sites`
`touch test.html` | [Create a new file](https://en.wikipedia.org/wiki/Touch_(command)) called test.html
`ls` | List files to confirm the new file was created
`echo "hello world" > test.html` | Write some text in the new file. If you want to see your changes you will have to look in the file itself. On the command line it will seem as though nothing happened!
`cat test.html` | View contents of new file (as in "[concat](https://en.wikipedia.org/wiki/Cat_(Unix))")
 | Search the web to find the command modifier to instruct the ls command to [list files with their modified date](https://en.wikipedia.org/wiki/Ls). 
 | Search the web for the command modifier that lists all files, including hidden files.









## Exercise 1.2.4 Run Network Commands

An **IP address** is a numerical label used to identify and connect devices to the internet. Assigned by your wifi router or Internet Service Provider (ISP), it is required before your device can send data through the network. For example, if you open Chrome and search “[what is my ip](https://www.google.com/search?q=what+is+my+IP)” the result will be a number that looks like this: 24.224.66.226. 

Each IP address is unique, but not easy to remember. A **domain name** such as “Google.com” is a human-readable string of characters that points to an IP address or web host. You can use the ping command in the terminal to find the correlating IP address of any domain name. 

1. Type `ping google.com` at the prompt in our terminal window to find Google’s IP address. Like sonar in a submarine, ping returns the time it takes to receive a response from the address you enter.
1. Review your results. You can press `Ctl+c` to stop retrieving information. You might see an address like [64.233.177.104](http://64.233.177.104) or [142.250.138.102](https://142.250.138.102).  You will see additional information, too, such as how long in milliseconds it took to receive a response from the IP you requested.

While easier to recall than the numbers in an IP address, domain names must be resolved via the **Domain Name System (DNS**) to learn the IP address of the web host. When you open a website in your browser, this is what happens:

1. A user types a domain name into a web browser.
1. The browser performs a DNS query to find the IP address of the server.
1. The browser then requests website files using the server's IP.


## Exercise 1.2.5 Reveal Information About Network Status with the Command Line

You can find more information about a DNS entry with the following commands. Open your command line interface (Terminal, for instance) and type the following commands after the prompt. Remember to press the `return` key to run the command:


1. `whois amazon.com` - The whois command returns the name of the person on record for the domain (and therefore, IP address) you view. When you use whois to find information about an IP address associated with a company. On Windows, you may need to use this website to perform this task: https://lookup.icann.org 
1. `ping amazon.com` - The ping command tests network connectivity. It reveals additional information, as you learned in your earlier use of `ping` to find the IP address associated with Google.com.
1. `curl --head google.com` - The `curl` (Client URL) command offers a variety of functions for evaluating resources on a network. The above command will fetch the response headers, or metadata that describes the data returned from a server. This includes several properties and their corresponding values like `Content-Type` which is set to `text/html` (a web page), among other information related to the page's origin, security, and performance. Used without any modifiers (e.g. `curl google.com`) it simply displays the contents of an HTML page in the shell. 

Now that you are comfortable using the command line to explore your hard drive, domain name, and IP address, you are ready to learn about Github and connect to it from the command line, too. 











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

<img src="images/01/01-24-git-diff.png" alt="Terminal screenshot">
<div><small>The git diff command is a powerful feature that allows you to see what has changed in a file before or after you commit it to the repository.</small></div>














## Version Control

<img src="images/01/01-23-Gource-SRGB.png" alt="A still from a video visualizing the history of the development of the Python programming language.">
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

<img src="images/01/01-23-github-desktop-first-commit.png" alt="">
<div><small>
Github Desktop with changes to the index.html file
</small></div>

## Resources

-   [Git & Github](Resources#git)
-   [HTML & CSS](Resources#html-css)









## Create a Website with Glitch

Glitch is user-friendly, free to use, and provides sample or starter code that is easy to modify. In the following steps you will explore the Glitch interface then create and preview a new file.

1. Create a free account on Glitch at https://glitch.com.
2. Once you are logged in, press the “New Project” button. Select the first project type, “Glitch-hello-website” from the list.

<img src="images/01/01-12-glitchNewProject.png" alt="Screenshot of the New Project menu on Glitch." width="400">
<div><small>Starter app options on Glitch.</small></div>

3. Notice the list of files on the left side panel. Read the contents of the first file you see, README.md, the common name used for a markdown (md) file that describes projects.
4. Click on index.html to see the Glitch starter HTML file. There are more tags in this page than we have introduced in the chapter. Look for those we have already discussed, like the html, head, body, and p tags.
5. Click the Preview button (located at the bottom of the browser window). While the preview pane in Glitch is handy, we recommend previewing the file in a new window which lets you drag the edges of the browser window to see how the page looks on different devices.
6. Press the + icon next to the Files folder. Create a new file and name it hello.html then press the “Add This File” button.

<img src="images/01/01-13-glitch-newFileCOMP.png" alt="Screenshot showing how to add a new file to a project on Glitch." width="500">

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

<img src="images/01/01-14-helloWorld.png" alt="Screenshot of hello.html in the browser showing the complete file path.">
<div><small>Preview hello.html from the Glitch interface. Be sure to amend the file path in the browser if you want to preview any files other than index.html.</small></div>







<!-- <details>
<summary>Glitch Tips</summary> -->

## Glitch Tips

<ul>
<li>Each new project created in Glitch will have a randomly selected project name assigned to it. Choose Settings > Edit Project Details to rename it.</li>
<li>Glitch automatically saves your files for you.</li>
<li>Press the “Prettier” button at the top of the Glitch interface to automatically format your code to make it easy to read and organized.</li>
<li>If the Glitch environment ever seems "glitchy" try refreshing the page to fix the issue. You can check the Glitch status at <a href="http://status.glitch.com">http://status.glitch.com</a></li>
<li>Glitch organizes files differently than a regular website. You will see in our examples there is already a place for assets, and images are uploaded there. However, the styles.css and main.js files already exist in the project's root folder. You can add files to your Glitch project by pressing the plus icon (+) and adding a directory and file name such as <code>/assets/css/styles.css</code> if you prefer to follow our exercise steps as they are written. Otherwise, be cautious regarding the file paths!</li>
<li>If you’re using Glitch, link to external stylesheets like so: <code>&lt;link rel="stylesheet" href="/styles.css" /&gt;</code></li>
<li>Links to files uploaded to assets show they are stored in the cloud
<code>https://cdn.glitch.global/8089e117-cfae-4f3f-b173-b5be4335806f/illustration.png?v=1705516038425</code> It is being served by a content delivery network (the letters “cdn” tipped us off to this), which speeds the delivery of the image. If you click into the Assets directory then click on an image, its details appear in a pop-up window. These details include the path to the file (the same one listed above) along with a button to make copying the path simple. You can use this area to copy and paste the file path of any images you upload to Glitch into your code.</li>
<li>When building pages in the Glitch editor we recommend closing the built-in Preview Pane and choosing “Preview in a new window” so that you can see only the Console messages related to your page in the DevTools. We encourage readers to prioritize viewing their work where the people would normally access it (in the web browser).</li>
<li>Remix any of our Glitch starter projects. Make sure you are logged in to Glitch or you may see an error message!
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

<!-- </details> -->







## Chapter Images


![networks](images/01/01-01-network-types.png)
Visual representations of centralized, decentralized, and distributed networks.

![“Arpanet](images/01/01-02-arpanetSketch-1972.png) 
“Arpanet 1972 Map” by UCLA and BBN

![packet switching](images/01/01-03-network-packets.png) 
A diagram showing how packet switching technology allows data to break apart and come together. 

![CDN](images/01/01-04-traceroute.png) 
Content Delivery Network (CDN) - The online tool at https://tools.keycdn.com/traceroute shows the paths and response time (in milliseconds) taken to retrieve data from Amazon.com, starting from different locations around the world. A Content Delivery Network (CDN) consists of several servers located around the world which each have a copy of the same data. When you visit amazon.com, the network will retrieve the web page from the server that is physically closest to speed the time it takes to load the data.



![text](images/01/01-05-sample-content-moderator-comp.png) 
Mark Sample, Content Moderator Sim, Version 2, August 29, 2020. https://samplereality.itch.io/content-moderator-sim 

![text](images/01/01-07-Markdown.png) 
Sample markdown code (on the left) showing basic text formatting (on the right). 

![text](images/01/01-08-XML.png) 
XML (eXtensible Markup Language) is a customizable markup language. It contains no formatting, but provides access to the data it contains through its named elements and hierarchical structure. 



![text](images/01/01-09-html-element.pdf) 
This diagram shows the structure of an HTML element, including the opening tag, content contained within, and the closing tag. Tags use predefined names between a less than and greater than sign. 

![text](images/01/01-10-HTML.png)
HTML code and its corresponding text formatting when viewed with a web browser. This page is displayed using only vanilla HTML so its elements appear using the default format of the browser, as no CSS has been applied to change the presentation.

![alt text](images/01/01-11-git-branches.png) 

[alt text](images/01/01-11-html-doc-structure.pdf) 
This diagram shows the required structure of an HTML document.



[alt text](images/01/01-15-html-nesting.pdf) 
The first line shows incorrect nesting (the <a> tag is closed before the heading). The second line shows the proper structure. The third shows how to use whitespace with nesting to make the code readable and easier to see if there are nesting problems.

[alt text](images/01/01-16-html-attribute.pdf) 
An anchor tag with an href attribute. The attribute value can be wrapped in single or double quotes.





[alt text](images/01/01-21-version-control-issues.pdf) 
[alt text](images/01/01-22-git-branches.pdf)

![alt text](images/01/01-22-git-branches.png) 



![alt text](images/01/01-25-deployPage.png)