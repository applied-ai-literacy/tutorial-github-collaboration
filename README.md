# GitHub Collaboration Basics

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Research is rarely done alone. GitHub gives a team one shared place to write, review and publish work, and it keeps a record of who changed what and when.

This tutorial introduces **collaborative academic work using GitHub**. You will create a repository, suggest a change on a branch, review it in a pull request and merge it. You will also add an open license, set ground rules for contributors, and use issues and discussions to plan work. The same steps work for datasets, co-written papers and code.

Everything happens in your web browser. There is nothing to install.

## What You’ll Learn
- Create, share, and manage repositories for open research collaboration.  
- Work with branches and pull requests to coordinate edits and contributions.  
- Use issues and discussions to track progress and feedback.  
- Apply documentation, licensing, and accessibility best practices.  
- Reflect on collaborative version control in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).

## Words You’ll See
- **Repository (repo):** a project’s home on GitHub. It holds the files and their full history.  
- **Commit:** a saved change, with a short message that says what you did.  
- **Branch:** a separate copy of the project where you can work without changing the main version. The main version is a branch called `main`.  
- **Pull request:** a request to add the changes on your branch to `main`. It is where people review and discuss them.  
- **Merge:** to accept a pull request and add its changes to `main`.  

## Tools You’ll Use
- **GitHub**, in your web browser.  
- **Optional:** GitHub Desktop, GitHub Codespaces or Copilot Chat. See [Other Ways to Work](#other-ways-to-work).  

## Prerequisites
- A free GitHub account. If you do not have one, [sign up](https://github.com/signup).  
- Optional: a colleague or classmate with a GitHub account, to practice with. You can also do every step alone.  

## Hands-On Build

### Step 1 – Create a New Repository

**What:** Make a home for a practice project.

1. Sign in to [GitHub](https://github.com).
2. In the upper-right corner of any page, click the plus sign (**+**), then click **New repository**.
3. Under **Repository name**, type `collaboration-practice`.
4. Under **Description**, type a short sentence, such as "Practice project for learning GitHub."
5. Choose **Public**.
6. Turn on **Add README**. This gives the repository its first file.
7. Click **Create repository**.

**Why:** A repository is the central workspace where all project files and their history are stored. Without a first file, the repository has no `main` branch to work from.

**Validate:** The repository’s page opens. It shows a file called `README.md`, and the branch menu above the files says **main**.

> **Public means anyone can see it.** Do not put private, sensitive or unpublished research data in this repository. Deleting a file later does not remove it from the history.

### Step 2 – Describe Your Project and Commit

**What:** Edit the README, which is the first thing visitors read.

1. In the list of files, click **README.md**.
2. In the upper right corner of the file, click the pencil icon (**Edit file**).
3. Below the title, write two or three sentences about a real or imaginary project. Say what it is about and who it is for.
4. Click **Preview** to see how it will look.
5. Click **Commit changes...**
6. Under **Commit message**, type `Describe the project`.
7. Leave **Commit directly to the main branch** selected, then click **Commit changes**.

**Why:** A commit records what changed, who changed it and when. A clear message helps your team understand the history later.

**Validate:** Click the **Code** tab. Your description appears below the list of files. Your commit message appears above the list.

### Step 3 – Invite a Collaborator (Optional)

**What:** Give someone else permission to work in your repository. If you are working alone, go to Step 4.

1. Ask for the person’s GitHub username.
2. Under your repository name, click **Settings**. If you do not see it, open the menu with three dots first.
3. In the sidebar, under **Access**, click **Collaborators**.
4. Click **Add people**.
5. Type the username, click the person’s name in the list, then click the button to add them to the repository.
6. Ask them to accept the invitation, which GitHub sends by email.

**Why:** Anyone can read a public repository, but only collaborators can change its files directly. Invite only people you trust, because a collaborator can edit everything in the repository.

**Validate:** The person appears on the **Collaborators** page. They are listed as pending until they accept.

### Step 4 – Create a New Branch

**What:** Make a separate copy to work in.

1. Click the **Code** tab.
2. Above the list of files, click the branch menu, which says **main**.
3. In the text box, type `add-license`.
4. Click **Create branch: add-license from main**.

**Why:** On a branch, you can try things out without changing the main version that everyone relies on.

**Validate:** The branch menu now says **add-license** instead of **main**.

### Step 5 – Add an Open License to the Branch

**What:** Tell people how they may reuse your work.

1. Check that the branch menu says **add-license**.
2. Above the list of files, click **Add file**, then **Create new file**.
3. In the file name box, type `LICENSE` in capital letters.
4. Click **Choose a license template**.
5. Choose a license from the list, such as **MIT License**. Fill in the year and your name if GitHub asks for them.
6. Click **Review and submit**.
7. Click **Commit changes...** and type `Add a license` as the commit message.
8. Choose to commit directly to the `add-license` branch, then click **Commit changes**.

**Why:** Without a license, other people do not have clear permission to reuse your work, even when it is public.

**Validate:** The `LICENSE` file is listed on the `add-license` branch. Switch the branch menu to **main**, and the file is not there. Switch back to **add-license** before you go on.

> **Which license?** MIT is written for software. For writing, images and data, many scholars use Creative Commons Attribution (CC BY 4.0). It is not in GitHub’s list. To use it, skip the template button, copy the text from the [CC BY 4.0 page on Choose a License](https://choosealicense.com/licenses/cc-by-4.0/) and paste it into your `LICENSE` file.

### Step 6 – Add Contributor Guidelines to the Branch

**What:** Write down how people can help, on the same branch.

1. Check that the branch menu says **add-license**.
2. Click **Add file**, then **Create new file**.
3. In the file name box, type `CONTRIBUTING.md`.
4. Copy this text into the file and change it to suit your project:

   ```markdown
   # How to contribute

   - Open an issue before you start a large change.
   - Make your changes on a branch, then open a pull request.
   - Name your sources, and say if you used AI tools.
   - Add a text description to every image.
   - Be respectful. Everyone who contributes is credited.
   ```

5. Click **Commit changes...** and type `Add contributor guidelines` as the commit message.
6. Choose to commit directly to the `add-license` branch, then click **Commit changes**.

**Why:** Clear expectations make it easier for new people to join in, and fairer for everyone.

**Validate:** The `add-license` branch now has three files: `CONTRIBUTING.md`, `LICENSE` and `README.md`.

### Step 7 – Create a Pull Request

**What:** Ask to add your branch to the main version.

1. Click the **Pull requests** tab, then click **New pull request**.
2. Check that **base** is `main` and **compare** is `add-license`.
3. Look over the changes. New lines are shown in green.
4. Click **Create pull request**.
5. Give it a title, such as `Add license and contributor guidelines`. In the description, say what you changed and why.
6. Click **Create pull request** again.

**Why:** A pull request gives your team a chance to see, question and improve a change before it becomes part of the project.

**Validate:** The pull request page opens and is marked **Open**. The **Files changed** tab shows your two new files.

> GitHub may also show a yellow banner with a **Compare & pull request** button. It takes you to the same place.

### Step 8 – Review and Merge the Pull Request

**What:** Check the changes, comment on them and accept them.

1. On the pull request, click **Files changed**.
2. Hold the pointer over a line and click the blue icon that appears. Write a comment or question about that line, then add it.
3. **If you have a collaborator,** ask them to open the pull request, click **Files changed**, then **Review changes**. They choose **Approve** and click **Submit review**.
4. **If you are working alone,** go to the next step. GitHub does not let you approve your own pull request, but you do not need an approval to merge in this repository.
5. Go back to the pull request’s first tab, scroll down and click **Merge pull request**.
6. Click **Confirm merge**.
7. Click **Delete branch**. Your changes are now in `main`, so you no longer need it.

**Why:** Review catches mistakes and gives credit to the people who help. Merging adds the finished change to the main version.

**Validate:** The pull request is marked **Merged**. On the **Code** tab, the `main` branch now lists `LICENSE` and `CONTRIBUTING.md`.

### Step 9 – Use Issues and Discussions for Collaboration

**What:** Use an issue for a task, and a discussion for an open conversation.

To create an issue:

1. Click the **Issues** tab, then click **New issue**.
2. Type a title, such as `Add a list of sources`, and a sentence that says what needs doing.
3. Click the button to create the issue.
4. In the sidebar on the right, click **Labels** and choose one, such as **documentation**.

To start a discussion:

1. Click **Settings**. Scroll down to **Features** and click **Set up discussions**.
2. Edit the welcome message, then click **Start discussion**.
3. Click the **Discussions** tab, then click **New discussion**.
4. Pick a category, such as **Ideas**, and click **Get started**.
5. Type a title and a question for your team, then click **Start discussion**.

**Why:** Issues keep track of work that needs doing. Discussions give people room to ask questions and share ideas that are not tasks yet. Both keep decisions where everyone can find them.

**Validate:** Your issue appears on the **Issues** tab with its label. Your question appears on the **Discussions** tab.

### Step 10 – Reflect and Share

**What:** Add a reflection to your repository, using a pull request once more.

1. Open the [reflection template](deliverables/REFLECTION.md) and copy its text.
2. In your repository, click the **Code** tab, then **Add file**, then **Create new file**.
3. In the file name box, type `deliverables/REFLECTION.md`. The slash makes a folder called `deliverables`.
4. Paste the text and replace the prompts with your own notes.
5. Click **Commit changes...** This time, choose to create a new branch for the commit, then click **Propose changes**.
6. Create the pull request, look over the changes and merge it, as you did in Steps 7 and 8.
7. Copy your repository’s web address and share it with a colleague.

**Why:** Reflection helps you see what worked for your team and what to do differently next time.

**Validate:** `deliverables/REFLECTION.md` appears on the `main` branch and includes examples, lessons learned, and next steps.

## Other Ways to Work
You do not need these to finish the tutorial. Try them when you want to work on larger projects.

### GitHub Desktop
[GitHub Desktop](https://desktop.github.com) is a free app for Mac and Windows. It keeps a copy of the repository on your computer, so you can work in your usual programs.

1. On your repository’s page, click **Code**, then **Open with GitHub Desktop**. Choose a folder and click **Clone**.
2. Click **Current Branch**, then **New Branch**, to make a branch.
3. Edit the files on your computer and save them.
4. In GitHub Desktop, type a summary of the change and click the **Commit** button.
5. Click **Publish branch** the first time, or **Push origin** after that. **Until you do this, your work is only on your computer.** Your team cannot see it, and you cannot open a pull request.

### GitHub Codespaces
[GitHub Codespaces](https://docs.github.com/en/codespaces) opens your repository in a full editor in the browser. It suits projects with code. Personal accounts include a free amount of use each month.

1. On your repository’s page, click **Code**, then the **Codespaces** tab, then the plus sign (**+**).
2. Edit your files. Open **Source Control** on the left side, type a message, then open the menu beside **Commit** and choose **Commit & Push**.
3. Stop the codespace at [github.com/codespaces](https://github.com/codespaces) when you finish, so that it does not use up your free time.

### Copilot Chat
Copilot Chat in Visual Studio Code can help you draft a README or explain code. Check what it writes before you commit it. Facts, citations and license terms are your responsibility.

## Responsible AI and Collaboration Checklist
| Principle | Collaborative Question |
|------------|-------------------------|
| **Bias** | Are repository contributions equitably attributed? |
| **Consent** | Does every contributor agree to open licensing terms? |
| **Provenance** | Are all data and code sources clearly cited or linked? |
| **Accessibility** | Are repository files usable with assistive technologies? |
| **Contextual Risk** | Could shared code or data unintentionally expose sensitive information? |

## Validate & Troubleshoot
- **A file is missing?** Check the branch menu. You may be looking at a different branch.  
- **"There isn’t anything to compare"?** Your changes may be on `main` instead of your branch. Check which branch you committed to.  
- **Merge conflicts?** This happens when two people change the same lines. On the pull request, click **Resolve conflicts**. Keep the text you want, delete the lines that begin with `<<<<<<<`, `=======` and `>>>>>>>`, then click **Mark as resolved** and **Commit merge**.  
- **A collaborator cannot edit?** Check that they accepted your invitation.  
- **License not recognized?** Check that the file is called `LICENSE` and is not inside a folder. Use the license’s full, unchanged text.  
- **Changes from GitHub Desktop do not appear on GitHub?** Click **Publish branch** or **Push origin**.  

## Deliverable Checklist
- [ ] Created a public repository with a README.  
- [ ] Practiced branching, committing, and pull requests.  
- [ ] Added contributor guidelines and an open license.  
- [ ] Created an issue and a discussion.  
- [ ] Reflected on collaborative workflow in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.
