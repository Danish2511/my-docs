### What is GitHub?

GitHub is a platform for version control and collaborative software development, used by multiple contributors simultaneously working on projects in repositories.

A **repository** (or repo) is a storage location where your project and its history live. Your repo can be public—visible to everyone on the internet—or private, visible only to you and the collaborators you specify.

On GitHub, you can:

- Contribute to open-source projects used by millions of people around the world or build your portfolio by creating your own projects.
- Collaborate with others by suggesting changes to projects or reviewing changes that others suggest to yours.
- Manage your work by organizing tasks and communicating about them with your team.

#### Repositories on GitHub

GitHub repositories use Git—an open-source distributed version control system—for tracking changes.

Individuals and organizations use repos on GitHub to store project files and their history of changes. You can create a repo directly on GitHub.com through your browser, or you can create a repo locally by using Git and then connect it to GitHub as a remote repository.

Repos on GitHub can include more than just code. For example, this training module is developed in a GitHub repo that mostly contains documentation in Markdown format (a simple formatting syntax), rather than programming code.

Anyone with a GitHub account can create a repository. To create repos under an organizational account (for centralized billing or management), you need to be added to an organization by its owner.

GitHub offers features such as:

- **Collaboration**: Invite others to collaborate on your project by granting them access to your repo directly on GitHub.com. Collaborators can contribute by editing files, reviewing changes, managing tasks, and more—all within the same repo.
- **Issue tracking**: Create issues to track tasks, bugs, or feature requests related to your project. Issues help you plan and discuss project details with your collaborators directly in the repo.
- **Documentation**: Include documentation in your repo to describe your project or provide instructions on how to use it. Typically, documentation goes into a README file in Markdown format at the root of your repo, which GitHub displays automatically when someone visits it.

In addition to repos, GitHub provides tools and features that simplify project management and collaboration between multiple contributors:

- **Branches**: Branches allow you to work on different versions of your project simultaneously—for example, to add a new feature or fix a bug without affecting the main codebase until you’re ready.
- **Commits**: Commits save your changes to your repo along with a message about what you changed, building a history of your project that you can review or revert to if needed.
- **Pull requests**: Pull requests let you propose changes from one branch to another (typically to the main branch) and discuss them with collaborators before merging them into the project.
- **Actions**: Automate tasks like testing code or deploying software by creating workflows with GitHub Actions directly in your repo.
- ** Codespaces**: Use GitHub Codespaces to edit and test your project in a cloud-based development environment through your browser—no local setup required.

#### GitHub flow

GitHub flow is a lightweight, branch-based workflow for collaborating on projects:

1. Create a branch off the main branch of your repo.
2. Make changes to your files and commit them to your branch.
3. Open a pull request to propose merging your changes back into the main branch.
4. Discuss the pull request with collaborators, making additional commits if needed.
5. Merge the pull request into the main branch when approved.
6. Delete the branch (optional).

The GitHub flow encourages collaboration and helps keep the main branch of your project stable while contributors work on new features or fixes in separate branches.

---

### Simple Explanation with Your Cat Website Example

Now, let’s break this down in an easy, beginner-friendly way using your cat picture website project from the earlier Git lessons.

#### What is GitHub?

GitHub is like an online scrapbook club where you can store your cat website project (your `Cats` folder with `index.html` and `style.css`) and invite friends to help. It uses Git (the tool you’ve been learning) to track changes but adds a cloud home and teamwork features.

- **Your Repo**: Your “Cats” project gets its own folder on GitHub (a **repository**). You can make it **public** (anyone can see your cat pics) or **private** (just you and your chosen friends).
- **Why It’s Cool**: You can back up your work, share it, and even let friends suggest new cat features—all in one place.

#### Real-Life Example: Your Cat Website on GitHub

Imagine you’ve got `index.html` (“Welcome to Cat Picture Club!”) and `style.css` (pink text) tracked with Git locally. You upload it to GitHub:

- You create a **repository** called “Cats” on GitHub.com.
- You push your files there (like mailing your scrapbook to the club).
- Your friend sees it and wants to add a “Cat of the Day” section.

#### Key GitHub Features (with Examples)

1. **Repositories**:

   - Your `Cats` repo holds all your files and their history (every commit like “Added homepage”).
   - Example: You visit `github.com/yourusername/Cats` and see `index.html` listed.

2. **Collaboration**:

   - You invite your friend as a collaborator. They edit `index.html` to add “Cat of the Day.”
   - Example: They change the file right on GitHub.com—no emailing needed.

3. **Issue Tracking**:

   - You create an **issue** saying, “Need more cat pics!” Your friend replies, “I’ll add some!”
   - Example: It’s like a to-do list stuck to your scrapbook.

4. **Documentation**:

   - You add a `README.md` file saying, “This is a website for sharing cat pics. Click the button to upload!”
   - Example: When people visit your repo, they see this intro below your files.

5. **Branches**:

   - Your friend makes a **branch** called “cat-of-the-day” to test their idea without messing up your main site.
   - Example: It’s like sketching a new page in a side notebook before adding it to the main scrapbook.

6. **Commits**:

   - They save their changes with a commit: “Added Cat of the Day section.”
   - Example: Each commit is a snapshot—GitHub keeps them all.

7. **Pull Requests**:

   - They open a **pull request** saying, “Hey, can we add this to the main site?” You review it, say “Looks great!” and merge it.
   - Example: It’s like showing you their sketch and asking, “Should we glue this in?”

8. **Actions**:

   - You set up a rule (with GitHub Actions) to automatically check if the website works every time someone adds code.
   - Example: It’s like a robot proofreader for your scrapbook.

9. **Codespaces**:
   - You edit your site in a browser using Codespaces—no need to install anything on your computer.
   - Example: Work on your cat site from a library computer if your laptop’s at home!

#### GitHub Flow (How It Works)

Here’s how you and your friend might use GitHub flow for “Cat of the Day”:

1. **Branch**: Friend makes a “cat-of-the-day” branch.
2. **Commit**: They add their changes and commit them.
3. **Pull Request**: They ask you to merge it into the main branch.
4. **Discuss**: You say, “Maybe make the text blue instead?” They tweak it.
5. **Merge**: You approve and merge it—now it’s part of the main site!
6. **Delete**: The branch goes away (optional).

It’s like a teamwork dance: experiment safely, review together, then update the scrapbook.

---

### Key Takeaways

- **GitHub**: Online home for your Git projects (like `Cats`) with teamwork tools.
- **Repos**: Where your cat website lives—files, history, and all.
- **Features**: Branches, commits, pull requests, issues—everything to build and share your site.
- **Flow**: A simple way to collaborate without breaking stuff.
