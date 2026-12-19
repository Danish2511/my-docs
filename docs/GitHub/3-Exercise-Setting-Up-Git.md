# Exercise: Setting Up Git and Your First Repository

In this exercise, you’re:

1. Checking that Git is installed.
2. Setting up Git with your name and email (so it knows who you are).
3. Creating a folder for your cat website project and telling Git to start tracking it.

It’s like setting up a desk for a craft project: you make sure you have your tools (Git), label your work (your name/email), and create a space to organize everything (the folder and Git repository).

---

### Step-by-Step Explanation with a Real-Life Example

#### 1. **Check if Git is Installed**

- **Command**: `git --version`
- **What it does**: This asks, “Hey, is Git here and ready to use?”
- **Output**: Something like `git version 2.7.4` (the exact number might differ).
- **Real-Life Example**: Imagine you’re checking if your craft scissors are in your toolbox before starting. You type this in Azure Cloud Shell (a free online terminal Microsoft provides), and it confirms Git is preinstalled—yay, your tool is ready!

---

#### 2. **Configure Git (Tell Git Who You Are)**

- **Commands**:
  - `git config --global user.name "Your Name"`
  - `git config --global user.email "your.email@example.com"`
  - `git config --list` (to check)
- **What it does**: This sets your “signature” for Git. Every time you save a change (a commit), Git tags it with your name and email—like signing your artwork.
- **Output**: After `git config --list`, you’ll see:
  ```
  user.name=Your Name
  user.email=your.email@example.com
  ```
- **Real-Life Example**: You’re labeling your cat website project as yours. If you share it with friends later, they’ll see “Your Name added the cat photo page” in the history. Replace `<USER_NAME>` and `<USER_EMAIL>` with your actual details (e.g., `git config --global user.name "CatLover123"`).

---

#### 3. **Set Up Your Git Repository**

Now, you’re creating a space for your cat website and telling Git to watch it.

- **Command**: `mkdir Cats`

  - **What it does**: Makes a new folder called `Cats`—your project’s home (aka the **working tree**).
  - **Example**: Think of this as setting up a folder on your desk labeled “Cat Website Stuff.”

- **Command**: `cd Cats`

  - **What it does**: Moves you into the `Cats` folder so you’re working inside it.
  - **Example**: You’re now sitting at your “Cat Website” desk, ready to start.

- **Command**: `git init --initial-branch=main` (or alternatives based on Git version)

  - **What it does**: Tells Git, “Start tracking this folder and call the main timeline ‘main’!” This creates a hidden `.git` folder (the **repository** or repo) where Git stores all its tracking info.
  - **Output**: `Initialized empty Git repository in /home/<user>/Cats/.git/`
  - **Example**: You’ve just put a magic notebook (the repo) on your desk. It’ll record every change you make to your cat website. The “main” branch is like the main draft of your project.

- **Command**: `git status`

  - **What it does**: Asks Git, “What’s the status of my project right now?”
  - **Output**:
    ```
    On branch main
    No commits yet
    nothing to commit (create/copy files and use "git add" to track)
    ```
  - **Example**: Git says, “You’re on the main draft, but there’s nothing in the notebook yet—add some files to start tracking!” It’s like checking your desk: “Yup, it’s empty so far.”

- **Command**: `ls -a`
  - **What it does**: Lists everything in the `Cats` folder, including hidden stuff (like `.git`).
  - **Output**: You’ll see `.git` (and maybe `.` and `..`, which are normal Linux things).
  - **Example**: You peek under your desk and see the magic notebook (`.git`). You don’t touch it—Git uses it to keep track of your cat website’s history.

---

#### 4. **Get Help from Git**

- **Command**: `git --help`
- **What it does**: Shows a list of Git commands you can use, like a cheat sheet.
- **Output**: A big list, including:
  - `git init`: Start a new project.
  - `git add`: Track new files.
  - `git commit`: Save changes.
  - `git branch`: Work on side ideas.
  - And tons more!
- **Example**: It’s like flipping through a craft manual: “Oh, I can glue stuff with `git add`, save my work with `git commit`, or even make a backup plan with `git branch`!” You don’t need to memorize it now—just know help is there.

---

### Tying It to Your Cat Website

Imagine you’re building that cat picture website from the intro:

- You’ve set up a folder called `Cats`—this is where your website files (like `index.html` for the homepage) will live.
- You’ve told Git to watch it with `git init`. Now, when you add a file (e.g., “Added a cat photo upload button”), Git will track it.
- Your name and email are set, so every change you save will say, “CatLover123 made this!”

Right now, your `Cats` folder is empty (no files yet), but Git’s ready to go. In the next steps (not in this exercise), you’d:

1. Add a file like `index.html` with “Welcome to Cat Picture Club!”
2. Use `git add` to tell Git to track it.
3. Use `git commit` to save it in the notebook.

---

### Why This Matters

- **Organization**: Git keeps your project’s history safe (like every version of your website).
- **Collaboration**: Later, you can share `Cats` with friends on GitHub, and they can add their own cat pics.
- **Safety**: If you mess up (delete the upload button by accident), Git lets you undo it.

---

### Key Takeaways

- **Git is Installed**: You’ve confirmed your tool works.
- **Configured**: Git knows who you are (name/email).
- **Repository Ready**: You’ve set up a `Cats` folder with a Git repo to track your cat website.
