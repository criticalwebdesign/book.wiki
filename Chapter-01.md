
Links, references, and footnotes from Chapter 1 - Networks





![01-23-Gource-SRGB](https://github.com/user-attachments/assets/74b9f1c5-6456-4c02-8d15-a165ac3e4fd0)

Caption: The Gource project https://gource.io/ makes it possible to visualize the work performed in a Git repository over time. This screenshot is from a video (which you can find on their site) visualizing the history of the development of the Python language. 
ALT Text: A still from a video visualizing the history of the development of the Python programming language.






## How to use Git on the command line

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

![git diff](https://github.com/omundy/critical-web-design-book/blob/main/assets/img/wiki/01-24-git-diff.png)
The git diff command is a powerful feature that allows you to see what has changed in a file before or after you commit it to the repository.


## Resources

- [Git & Github](Resources#git)
- [HTML & CSS](Resources#html-css)