# GitHub Collaboration Basics  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Collaboration is at the heart of open and transparent scholarship. GitHub provides a shared workspace where teams can write, review, and publish research together while preserving version history and accountability.  
This tutorial introduces the essentials of **collaborative academic work using GitHub**. You’ll learn how to create repositories, use branches and pull requests, document contributions, and apply open licenses.  
By the end, you’ll understand how GitHub supports equitable and transparent research collaboration—whether you’re managing datasets, co-authoring papers, or publishing reproducible workflows.

## What You’ll Learn
- Create, share, and manage repositories for open research collaboration.  
- Work with branches and pull requests to coordinate edits and contributions.  
- Use issues and discussions to track progress and feedback.  
- Apply documentation, licensing, and accessibility best practices.  
- Reflect on collaborative version control in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).

## Tools You’ll Use
- **GitHub Desktop (Education Tier)** – a visual tool for managing commits, branches, and repositories.  
- **GitHub Codespaces** – a cloud-based environment to code, write, or edit directly in the browser.  
- **Copilot Chat in Visual Studio Code** – to assist with documentation, code comments, and repository structure.  

## Prerequisites
- A free or Education-tier GitHub account.  
- GitHub Desktop installed or browser access to [github.com](https://github.com).  
- Optional: Visual Studio Code with Copilot Chat enabled.  

## Hands-On Build

### Step 1 – Create a New Repository  
**What:** Log in to GitHub and select **New Repository**. Name it clearly and choose **Public** for open collaboration.  
**Why:** A repository (repo) is the central workspace where all project files and histories are stored.  
**Validate:** The repository dashboard loads with an empty main branch and a visible README placeholder.

### Step 2 – Clone or Open in Codespaces  
**What:** Use GitHub Desktop to clone your repository locally, or open it directly in **Codespaces**.  
**Why:** This connects your computer or browser workspace to the remote repository.  
**Validate:** You can see the main branch listed in GitHub Desktop or an active Codespace session.

### Step 3 – Add an Initial File and Commit  
**What:** Create a simple `README.md` or text file describing your project and commit the changes.  
**Why:** A commit records a snapshot of your repository, creating a transparent version history.  
**Validate:** Your repository now shows one commit with your commit message and file visible on GitHub.

### Step 4 – Create a New Branch  
**What:** From GitHub Desktop or Codespaces, create a branch named `feature-add-license` or similar.  
**Why:** Branches allow safe experimentation and separate work without affecting the main branch.  
**Validate:** The branch name appears in the top bar, and the main branch remains unchanged.

### Step 5 – Make Edits and Commit to the Branch  
**What:** Edit the README or add a `LICENSE` file. Save and commit your updates within the new branch.  
**Why:** Each commit documents progress and enables peer review through pull requests.  
**Validate:** The branch shows multiple commits in GitHub, each labeled with messages describing the changes.

### Step 6 – Create a Pull Request  
**What:** In GitHub, open the repository and click **Compare & Pull Request** for your branch.  
**Why:** Pull requests (PRs) initiate review and discussion before merging changes.  
**Validate:** The PR page displays file differences, comments, and merge options.

### Step 7 – Review and Merge the Pull Request  
**What:** Use the GitHub interface to review changes, leave comments, and click **Merge Pull Request** when approved.  
**Why:** Merging integrates tested and reviewed changes into the main project, ensuring quality control.  
**Validate:** The main branch now includes your updates, and the PR is marked as merged.

### Step 8 – Add Open Documentation and License  
**What:** In the main branch, add a `CONTRIBUTING.md` file and an open license (e.g., MIT or CC BY 4.0).  
**Why:** These files define collaboration norms and ensure ethical reuse of shared materials.  
**Validate:** Your repository displays both files clearly in the root directory with correct formatting.

### Step 9 – Use Issues and Discussions for Collaboration  
**What:** Create a new **Issue** to propose an idea or track a task.  
**Why:** Issues promote transparency and help manage distributed teamwork asynchronously.  
**Validate:** Each issue appears in the tracker with assigned labels, milestones, and comments.

### Step 10 – Reflect and Share  
**What:** Record what you learned and how your team used GitHub to support open scholarship.  
**Why:** Reflection promotes metacognition and continuous improvement in digital collaboration.  
**Validate:** `/deliverables/REFLECTION.md` includes examples, lessons learned, and next steps.

## Responsible AI and Collaboration Checklist
| Principle | Collaborative Question |
|------------|-------------------------|
| **Bias** | Are repository contributions equitably attributed? |
| **Consent** | Does every contributor agree to open licensing terms? |
| **Provenance** | Are all data and code sources clearly cited or linked? |
| **Accessibility** | Are repository files usable with assistive technologies? |
| **Contextual Risk** | Could shared code or data unintentionally expose sensitive information? |

## Validate & Troubleshoot
- **Missing Copilot suggestions?** Ensure Copilot Chat is enabled in Visual Studio Code.  
- **Merge conflicts?** Open the conflict in Codespaces and accept or resolve changes manually.  
- **File permission issues?** Check repository visibility settings or update collaborator roles.  
- **License not recognized?** Use GitHub’s built-in license template selector for proper formatting.  

## Deliverable Checklist
- [ ] Created and cloned a new repository.  
- [ ] Practiced branching, committing, and pull requests.  
- [ ] Added documentation and open license.  
- [ ] Reflected on collaborative workflow in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.
