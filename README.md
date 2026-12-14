The easiest way is to do almost everything through PowerShell in VS Code, then use the GitHub/GitLab websites for collaborator access and creating the issue.

I'll keep the commands to a minimum and explain what each one does.
Part 1 – Create folder and Git repository
Open PowerShell in VS Code and enter:

Step 1: Create folder and enter it
mkdir mockpractice-Andre
cd mockpractice-Andre
Step 2: Initialize Git
git init
This creates a new Git repository inside your folder.
Part 2 – Create README.md
Step 3: Create the README file
notepad README.md
If Windows asks whether you want to create the file, select Yes.

Add the following:
This is my mock test in this course.

1. Student Name: Andre
2. Course Code: COMP100
3. College: Centennial College
Save and close Notepad.

You've now completed tasks 2 and 3.
Part 3 – First commit
Step 4: Stage your file
git add README.md
This tells Git to prepare README.md for a commit.

Step 5: Commit
git commit -m "Initial README creation"
You've completed task 4.
Part 4 – Second commit
Step 6: Make a second change

Open README again:
notepad README.md
Add another line:
This is my second change to the README file.
Save and close.

Step 7: Stage and commit the second change
git add README.md
git commit -m "Update README with second line"
You've completed task 5.
Part 5 – Create a new branch
Step 8: Create and switch branches

You only need ONE command:
git switch -c feature/add-contact-info
What does this do?
- git switch = Switch branches.
- -c = Create a new branch.
- feature/add-contact-info = Your new branch name.
To confirm:
git branch
You should see something like:
* feature/add-contact-info
  master
The asterisk (*) indicates your current branch.

You've completed task 6.
Part 6 – GitHub and GitLab
You need to create repositories on the websites first.
Step 9: Create your GitHub repository
1. Open urlGitHubhttps://github.com/.
2. Click New Repository.
3. Name it mockpractice-Andre.
4. Set it to Public.
5. Do NOT initialize another README.
6. Click Create Repository.
GitHub will give you a repository URL.

Back in PowerShell, connect your local repository:
git remote add origin YOUR-GITHUB-URL
Push your branch:
git push -u origin feature/add-contact-info
Step 10: Create your GitLab repository
1. Open urlGitLabhttps://gitlab.com/.
2. Create a new blank project.
3. Name it mockpractice-Andre.
4. Do NOT initialize with a README.
5. Create the project.
Connect GitLab to your existing local repository:
git remote add gitlab YOUR-GITLAB-URL
Push your branch:
git push -u gitlab feature/add-contact-info
You now have your repository and branch pushed to both platforms.
Part 7 – Add a collaborator on GitHub
This part is done on the GitHub website.
1. Open your GitHub repository.
2. Click Settings.
3. Select Collaborators (under Access).
4. Click Add people.
5. Enter your friend's GitHub username.
6. Send the invitation.
Your friend must accept the invitation.

You've completed task 7.
Part 8 – Create an Issue
On GitHub:
1. Open your repository.
2. Click Issues.
3. Click New Issue.
4. Enter a title and description.
5. Click Submit new issue.
For example, if your assignment is asking you to report a bug with missing contact information:

Title:
Contact information is missing

Description:
Bug Description:

The README file does not currently contain contact information.

Expected Result:
Contact information should be included in the README.

Actual Result:
Contact information is missing.
Click Submit new issue.

You've completed task 8.
Your PowerShell Cheat Sheet
These are the commands worth memorizing for your test.
Task	Command
Create folder	mkdir foldername
Enter folder	cd foldername
Initialize Git	git init
Create README	notepad README.md
Stage file	git add README.md
Commit changes	"git commit -m ""message"""
Create branch and switch	git switch -c branchname
See branches	git branch
Connect GitHub	git remote add origin URL
Connect GitLab	git remote add gitlab URL
Push to GitHub	git push -u origin branchname
Push to GitLab	git push -u gitlab branchname
The most important thing to remember
Git follows this basic workflow:

Modify → Stage → Commit → Push
- Modify: Make changes to your files.
- Stage: git add
- Commit: git commit
- Push: git push
If you understand these four actions, you've already learned a large part of the Git workflow you'll need for your COMP100/COMP120 assignments.

My recommendation: Practise Parts 1–5 three times in PowerShell without looking at the instructions. Those are the commands you should be able to perform comfortably during a practical test.
Is this conversation helpful so far?S
