Making changes to pages on the Hugopedia is easy. Doing in-depth editing requires more effort. This guide will go over both methods and teach you how Hugopedia pages work, how to edit pages, and how to create pages.

> [!NOTE]  
> We will make video walkthroughs for editing on the Hugopedia in the future

## Key Concepts
First, let's go through some key concepts that you'll need to know before you set out on your editing journey.

### Hugo
The Hugopedia uses Hugo as its backend. Hugo is a static site generator that converts Markdown files to highly optimized html files. You don't really need to know much about this right now, since the platform handles all of the Hugo infrastructure and exposes it to you via scripts which are more intuitive for new contributors.

### Markdown
Markdown is a text formatting language that is commonly used in forums, blogs, and social media. It's used to effortlessly format text to be bold, italicized, big, small, etc. If you've spent some time on the internet, you probably already know how to use markdown. If not, you can learn its syntax in 10 minutes [here](https://www.markdowntutorial.com/).

### Git
The Hugopedia uses Git to track versioning. Git has a relatively steeper learning curve and is heavy on concepts. If you plan on doing in-depth editing, you should know the basics of Git (committing, pushing, branching). If you don't plan on doing in-depth editing, you don't have to worry about Git since GitHub will automate all of the Git work for you.

You can learn the basics of Git [here](https://github.com/git-guides) or [here](https://www.w3schools.com/git/default.asp).

If you prefer a guided tutorial, try [Git Immersion](https://gitimmersion.com/) (warning: it's lots of fun!)

Or if you prefer video guides, [Fireship's video should help](https://www.youtube.com/watch?v=HkdAHXoRtos&pp=ygUTZ2l0aHViIGdpdCB0dXRvcmlhbA%3D%3D)

If you don't want to use the terminal for Git, or prefer using GUI, use [GitHub Desktop](https://github.com/apps/desktop).

### Terminal
Basic knowledge of using the terminal is required. The most you need to know is how to navigate your terminal and how to formulate and run commands.


## Page Structure
Pages on the Hugopedia are structured in a certain way. This section goes into depth about how they are structured and the conventions surrounding their structure.

Content on the Hugopedia are stored in the `content` directory. Pages are stored in the `wiki` directory within the `content` directory. Enter into this directory right now. You'll observe a multitude of different directories. These are different pages and/or sections on the Hugopedia.

Enter into one of those directories. More likely than not, you'll find a single file in the directory called `index.md`. This is the primary file that defines the contents of the page. If you want to make an edit to a page, the `index.md` is where you'll want to do it.

The directory might have other folders, say an `assets` folder, a `media` folder, or any other assets that are relevant to the page. These, as the name imply, store media for the page. If you enter into the directory of a ship page, you'll likely be able to find a `(Ship name)-icon.webp` file in there. That file is used in the ship's infobox.

You now know how pages are structured on the Hugopedia. It's pretty simple when you look at the bigger picture.

## Making simple edits
Simple editing is good for small changes. Say a one line patch that fixes a typo, or a rewording of a paragraph. For anything else, it's best that you use a development environment so that you can test your changes locally.

...

## Making in-depth edits
With in-depth editing, you're able to preview your changes on your device. In-depth editing <ins>**requires that you have a [development environment](https://github.com/Galaxypedia-Wiki/Galaxypedia/wiki/Platform%E2%80%90Devenv) set up**</ins>, and that you have a modern text editor that you can use for editing (VScode, Notepad++, GNU Nano, Vim, etc.).

Assuming you have a development environment set up at this point, let's go over:
- How you can make edits locally
- How you can preview those changes locally
- Using git branching alongside editing
- How you can submit your changes to us

### Making edits to a page
#### Finding your page
Pages on the Hugopedia are stored in the `content/wiki` directory. To make a change to a page, you first want to navigate to the page you want to edit.

Pages are categorized into sections, so you might need to navigate through a few directories to get the page you want. To make the process easier, you can use File Explorer or Finder, making sure you're in the `content/wiki` directory and have recursive search toggled on. You can also use the terminal to navigate to the page you want to edit; install [fzf](https://github.com/junegunn/fzf) and run `fzf` in the `content/wiki` directory.

#### Editing your page
Once you've found the page you want to edit, open the `index.md` in your text editor. Some pages, if they lack external media, may not have a directory, and instead have a .md file with the page title in the category directory.

You can now make changes to the page. Reference the other guides to add external media and do other specific tasks. Once you're done, save the file.

### Previewing your changes
Say you've saved your file and you want to see how it looks. You can do this by running `pnpm serve` in the root directory of the Hugopedia. This will start a local server that you can access by going to `localhost:1313` in your browser. You can now see your changes in real time. If you want to stop the server, press `Ctrl+C` in the terminal.

### Doing your changes in branches
Branches are a way to isolate your changes from the main codebase. This is useful if you're working on a big feature or a big change that you don't want to break the main codebase with. Branching is especially useful for the Galaxypedia because it allows us to collaborate cleanly and effectively with each other.

To create a new branch, run `git checkout -b (branch name)`. This will create a new branch and switch to it, bringing over any changes you've made in the main branch.

You can now make your changes in this branch, completely isolated from the main branch. Once you're done, you can open a pull request to merge your changes into the main codebase.

> [!NOTE]  
> Make sure to pull the latest changes from the upstream main branch before you start. This will prevent any merge conflicts that might arise from your changes. The specifics on doing this depend on your Git setup. Contact us if you need help with this

### Submitting your changes to us
Once you're done with your changes, you can submit them to us by opening a pull request. To do this, you need to push your changes to your fork of the repository. If you don't have a fork, you can make one by clicking the "Fork" button on the top right of the repository page. Then, set your fork as the remote origin by running `git remote add origin (link to your fork's repository e.g. https://github.com/<your username>/Galaxypedia)`.

Once you've done this, you can push your changes to your fork. You can do this by running `git push origin (branch name)`. This will push your changes to your fork of the repository.

Next up, you need to open a pull request. You can do this by going to the central Galaxypedia repository on GitHub, and clicking the "New pull request" button, pressing "compare across forks", selecting your fork as the head repository, and selecting the branch you made your changes in. You can then open the pull request.

> [!IMPORTANT]  
> Make sure to review the diff of your changes before you open the pull request. This will prevent any mistakes from being merged into the main codebase, and make it easier for us to review your changes. If you want your pull request to be merged quickly, try to leave us with as little work as possible.

## Page management
This section will go over management of pages. Namely, creating and deleting pages.

### Creating a new page
`hugo new content wiki/(ship name)`

### Deleting a page
...
