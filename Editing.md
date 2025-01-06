Making changes to pages on the Hugopedia is easy. Doing in-depth editing requires more effort. This guide will go over both methods and teach you how Hugopedia pages work, how to edit pages, and how to create pages.

## Key Concepts
First, let's go through some key concepts that you'll need to know before you set out on your editing journey.

### Hugo
The Hugopedia uses Hugo as its backend. Hugo is a static site generator that converts Markdown files to highly optimized html files. You don't really need to know much about this right now, since the platform handles all of the Hugo infrastructure and exposes it to you via scripts which are more intuitive for new contributors.

### Markdown
Markdown is a text formatting language that is commonly used in forums, blogs, and social media. It's used to effortlessly format text to be bold, italicized, big, small, etc. If you've spent some time on the internet, you probably already know how to use markdown. If not, you can learn its syntax in 10 minutes [here](https://www.markdowntutorial.com/).

### Git
The Hugopedia uses Git to track versioning. Git has a relatively steeper learning curve and is heavy on concepts. If you plan on doing in-depth editing, you should know the basics of Git (committing, pushing, branching). If you don't plan on doing in-depth editing, you don't have to worry about Git since GitHub will automate all of the Git work for you.

You can learn the basics of Git [here](https://github.com/git-guides).

If you prefer video guides, [Fireship's video should help](https://www.youtube.com/watch?v=HkdAHXoRtos&pp=ygUTZ2l0aHViIGdpdCB0dXRvcmlhbA%3D%3D)

If you don't want to use the terminal for Git, or prefer using GUI, use [GitHub Desktop](https://github.com/apps/desktop).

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
With in-depth editing, you're able to preview your changes on your device. In-depth editing **requires** that you have a [development environment]() set up, and that you have a modern text editor that you can use for editing (VScode, Notepad++, GNU Nano, Vim, etc.).

Assuming you have a development environment set up at this point, let's go over:
- How you can make edits locally
- How you can preview those changes locally
- Using git branching alongside editing
- How you can submit your changes to us

### Making edits to a page
...

### Previewing your changes
...

### Doing your changes in branches
...

### Submitting your changes to us
...

## Page management
This section will go over management of pages. Namely, creating and deleting pages.

### Creating a new page
`hugo new content wiki/(ship name)`

### Deleting a page
...