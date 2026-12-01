### What Are We Doing?

In this section, you’ll learn the core Git commands to:

1. Check what’s happening (`git status`).
2. Tell Git which changes to track (`git add`).
3. Save a snapshot of your work (`git commit`).
4. Look at your project’s history (`git log`).
5. Get help if you’re stuck (`git help`).

We’ll use these to start building your cat website and save your progress.

---

### The Commands Explained with Your Cat Website

#### 1. **`git status` - Check the State of Your Project**

- **What it does**: Shows you what’s going on in your `Cats` folder—like a status report. It tells you which files Git is tracking, which changes are ready to save, and what’s still untracked.
- **Example Output** (from the last exercise):
  ```
  On branch main
  No commits yet
  nothing to commit (create/copy files and use "git add" to track)
  ```
- **Real-Life Example**: You’ve set up your `Cats` folder (your desk), but it’s empty. You run `git status` to ask, “What’s in my scrapbook?” Git says, “Nothing yet—add some stuff!”

**Let’s Add a File**: Imagine you create a file called `index.html` in the `Cats` folder with this content:

```html
<h1>Welcome to Cat Picture Club!</h1>
```

- Now run `git status` again (in Azure Cloud Shell):
  ```
  On branch main
  No commits yet
  Untracked files:
    (use "git add <file>..." to include in what will be committed)
      index.html
  nothing added to commit but untracked files present
  ```
- **What it means**: Git sees `index.html` but isn’t tracking it yet—it’s like a loose photo on your desk, not in the scrapbook.

---

#### 2. **`git add` - Tell Git What to Track**

- **What it does**: Adds files or changes to the “staging area” (a waiting room for your snapshot). It’s like picking which photos you want to glue into your scrapbook.
- **Command**: `git add index.html`
- **What happens**: Git starts watching `index.html`. Run `git status` again:
  ```
  On branch main
  No commits yet
  Changes to be committed:
    (use "git rm --cached <file>..." to unstage)
      new file:   index.html
  ```
- **Real-Life Example**: You’ve decided, “Yes, this ‘Welcome to Cat Picture Club’ page belongs in my scrapbook!” You’ve staged it—Git’s holding it, ready to save.

**Bonus**: If you add another file, like `style.css` (to make the text pink), and run `git add .` (the dot means “add everything”), both files get staged.

---

#### 3. **`git commit` - Save a Snapshot**

- **What it does**: Takes everything in the staging area and saves it as a permanent snapshot (a **commit**) in your Git repo—like gluing photos into your scrapbook with a note.
- **Command**: `git commit -m "Added homepage for cat website"`
  - `-m` means “message”—a short note about what you did.
- **Output**:
  ```
  [main (root-commit) a1b2c3d] Added homepage for cat website
   1 file changed, 1 insertion(+)
   create mode 100644 index.html
  ```
- **Real-Life Example**: You’ve glued `index.html` into your scrapbook and written, “Added homepage for cat website” on the page. This snapshot is now part of your project’s history. The weird `a1b2c3d` is a unique ID (a **hash**) for this commit.

**What’s Saved?**: Your name, email (from `git config`), the date, your message, and the file changes—all locked in!

---

#### 4. **`git log` - Look at Your History**

- **What it does**: Shows a list of all your commits—like flipping through your scrapbook to see what you’ve done.
- **Command**: `git log`
- **Output**:

  ```
  commit a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6 (HEAD -> main)
  Author: Your Name <your.email@example.com>
  Date:   Mon Mar 31 12:00:00 2025 +0000

      Added homepage for cat website
  ```

- **Real-Life Example**: You open your scrapbook and see: “Page 1: Added homepage for cat website, by Your Name, on March 31, 2025.” It’s a timeline of your work. If you make more commits (like adding `style.css`), they’ll stack up here.

---

#### 5. **`git help` - Your Cheat Sheet**

- **What it does**: Gives you info on any Git command—like a manual for your scrapbook tools.
- **Command**: `git help` (or `git commit --help` for commit-specific help)
- **Output**: A list of commands (like `add`, `commit`, `status`) or detailed help for one command.
- **Real-Life Example**: You’re unsure how to add more photos? Type `git add --help`—Git explains it! It’s like asking, “How do I use this glue stick again?”

---

### Putting It Together: Your Cat Website Workflow

Let’s imagine you’re in Azure Cloud Shell, in the `Cats` folder:

1. **Create a file**: Use `echo "<h1>Welcome to Cat Picture Club!</h1>" > index.html` to make `index.html`.
2. **Check status**: `git status` → “Untracked files: index.html.”
3. **Stage it**: `git add index.html` → “Changes to be committed: index.html.”
4. **Commit it**: `git commit -m "Added homepage for cat website"` → Snapshot saved!
5. **See history**: `git log` → Your commit is there.

**Next Step**: Add `style.css` with `echo "h1 { color: pink; }" > style.css`, then repeat: `git add style.css`, `git commit -m "Made text pink"`. Check `git log`—two snapshots now!

---

### Why This Matters

- **Tracking**: `git status` and `git add` let you control what goes into your scrapbook.
- **Saving**: `git commit` locks in your work—safe forever.
- **History**: `git log` reminds you what you (or friends) did.
- **Help**: `git help` is your lifeline when you’re lost.

It’s like building your cat website one piece at a time, with a perfect record of every step. If you mess up (say, pink text looks awful), you can undo it later!

---

### Key Takeaways

- **`git status`**: “What’s happening now?”
- **`git add`**: “Track this file!”
- **`git commit`**: “Save this snapshot!”
- **`git log`**: “Show me the scrapbook!”
- **`git help`**: “Help me out!”
