# Getting Github Desktop
WIP By this point you should already have this but in case you don't, you need to follow the following steps;

1. Download and follow the instructions to install [GitHub Desktop.](https://web.archive.org/web/20251221120445/https://desktop.github.com/)

2. Clone the repository "[https://github.com/jj248/RealmsInExile](https://web.archive.org/web/20251221120445/https://github.com/jj248/RealmsInExile)". You can drag and drop the URL of the Realms repository below, into GitHub Desktop. Some of the team put theirs into \Documents\Paradox Interactive\Crusader Kings III\mod\git for easy access. Note that this is an open project so please do not publicize or share it outside of this group - doing so will have you banned from the server.

# How to Navigate Github Desktop
So here is Github Desktop
<img width="1027" height="660" alt="image" src="https://github.com/user-attachments/assets/64c74fd6-5a2f-41a4-9b69-00d2d710bb91" />
Here you can see there are plenty of commits. A commit tells Git that you made some changes to files in your repository and you want to record those changes. By looking at the example bellow we can see that by me changing and adding new code (localizations for harad in this case) i've made it into a commit and added it into the repository.
<img width="1622" height="670" alt="image" src="https://github.com/user-attachments/assets/8dd18a56-a3ad-463f-b895-fc0fae434c43" />
# Uploading to the Git
## Commit in GitHub Desktop
By to go through this progress let's make use of this example; To make our first commit, we first need to modify one of the files in our repository.

Navigate to the codecademy-git-test folder on your Desktop (or wherever you chose to locate it). You’ll notice that the only file contained in this folder is a README.md file.

Open this file with your preferred text or code editor and write a personalized message. For instance, we can write the
<img width="655" height="109" alt="image" src="https://github.com/user-attachments/assets/3a90aa6a-5223-4a2c-8833-848ea92514ec" />
Once you have finished your edits, save the README file and return to the GitHub Desktop application. You’ll notice that GitHub Desktop has already recognized the changes made to your file.

To commit these changes, we should first write a commit message on the bottom left of the screen. In this example, “Update README.md” is an appropriate commit message.

When we’re ready to commit, we can simply click “Commit to main.”
<img width="718" height="503" alt="image" src="https://github.com/user-attachments/assets/5f91bb3b-1985-4d5e-8a44-31d3fa7a657c" />
Congratulations! You just learned how to perform a Git commit using GitHub Desktop.

Your commit is currently local to your computer. If you want the changes to the README file to show on GitHub, you must click “Push origin” on the next screen:
<img width="706" height="331" alt="image" src="https://github.com/user-attachments/assets/1c6a91aa-2583-43f5-a3fd-a4914b077b25" />

Now when you navigate to your codecademy-git-test repository on [github.com](https://web.archive.org/web/20251221120445/https://github.com/), you should see your updated README file:
<img width="712" height="319" alt="image" src="https://github.com/user-attachments/assets/7a951823-1680-4f40-9904-911e4275ba74" />
## Fetch in GitHub Desktop
When you collaborate with other people on a repository, you will want to see what everyone is working on and update your files with the most up-to-date changes.

In Git, fetching is the process of updating your files with the most recent changes. Luckily, GitHub Desktop makes fetching changes easy.

Let’s suppose that someone made an update to our README file from the previous example. The README file now looks like
<img width="727" height="348" alt="image" src="https://github.com/user-attachments/assets/ce39301a-b5a0-4310-af96-a7e925b10ef1" />

In order to fetch these changes in GitHub Desktop, we can simply click the “Fetch origin” button:
<img width="718" height="338" alt="image" src="https://github.com/user-attachments/assets/42fbe9e0-d5c2-4f0c-a394-78bd7baea08a" />

Next, you should click “Pull origin” so that the changes are reflected in the files on your local machine:
<img width="707" height="256" alt="image" src="https://github.com/user-attachments/assets/27b23bea-8e18-4872-b99d-dc26e0f1fffb" />

Now, navigate to the codecademy-git-test folder on your Desktop (or wherever you chose to locate it). If you open the README file, you will notice that the changes made to the file are correctly shown:
<img width="667" height="117" alt="image" src="https://github.com/user-attachments/assets/6ea116fa-6af7-440a-a565-847195b6b62e" />


# Master, Branches and more Branches
So the Master Branch is the Main place where the main code is stored in.

You can create other Branches though in the Git from the Master one. Branches allow you to develop features, fix bugs, or safely experiment with new ideas in a contained area of your repository.

You always create a branch from an existing branch. Typically, you might create a new branch from the default branch of your repository. You can then work on this new branch in isolation from changes that other people are making to the repository. A branch you create to build a feature is commonly referred to as a feature branch or topic branch. For more information, see "[Creating and deleting branches within your repository](https://web.archive.org/web/20251221120445/https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-and-deleting-branches-within-your-repository)."

## Creating a branch
On GitHub.com, navigate to the main page of the repository.
From the file tree view on the left, select the branch dropdown menu, then click View all branches. You can also find the branch dropdown menu at the top of the integrated file editor.
Click to expand
Click New branch.
Click to expand
Under "Branch name", type a name for the branch.

Under "Branch source", choose a source for your branch.

If your repository is a fork, select the repository dropdown menu and click your fork or the upstream repository.
Select the branch dropdown menu and click a branch.
Click Create branch.

## Merging Branches
Once you're satisfied with your work, you can open a pull request to merge the changes in the current branch (the head branch, being purple in the example bellow) into another branch (the base branch, being yellow in the example bellow). For more information, see "[About pull requests](https://web.archive.org/web/20251221120445/https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)."

Click to expand
Here someone has created a branch called feature1 from the main branch, and you've then created a branch called feature2 from feature1. There are open pull requests for both branches. The arrows indicate the current base branch for each pull request. At this point, feature1 is the base branch for feature2. If the pull request for feature2 is merged now, the feature2 branch will be merged into feature1.
<img width="745" height="146" alt="image" src="https://github.com/user-attachments/assets/918cf92a-faa1-4f65-a561-643e3b6ec758" />


Sometimes you need to have permissions to add stuff and branches to other main/base branches. (more shit here)

Updating your branch with the Base Branch stuff Another good thing is that if another branch get's added to the Base branch and you would want to utilize that code you can grab that update to the base branch into your Pull Request Branch. To do this you need to;

On Diskhub Desktop go to the Bar beneath Changes and History that says "Select Branch to Compare..."
Click to expand
The select a branch or the Base branch that your most likely made a branch off
Click to expand
Then you can see what's different from the base branch and what will be added to your branch if you would choose so by clicking on Create a Merge commit
Click to expand
then it will show you that your up to date and then you need to push to finalize the Merger
Click to expand
And with that you should have successfully Updated your branch

Pull Requests
Pull requests let you tell others about changes you've pushed to a branch in a repository on GitHub. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch, as it will also tell you if your branch is causing a problem for the main branch

An example is here on the Pull Request V4 development - Umbrella-Near Harad faith #971
<img width="1606" height="921" alt="image" src="https://github.com/user-attachments/assets/de714fd8-e517-4c65-9bab-049735554e56" />

The Conversations is a page that is your basic Issue but also shows each commits that been made to the Pull Request

The Commits is a page that shows all commits that has been made to the Pull Request

Click to expand
The Checks to be written

The File Changes shows the actual code and changes that have been added that differs from the base branch. and while commits kind of does that to, commits can change stuff to each other while the File changes will always shows whats on the actual Pull Request

Click to expand
Another good thing about the **File Changes** is that you can write code easier by going to this page if you dont want to go into the files directly, so if you need to do an easy tweak then this would be optimal for that.
Another thing Pull Requests is good for is that you can apply reviewers or possible only granting permission to merge with an administrator agreeing to it, so that only approved branches get onto the base branch, avoiding bugs and broken code.

How to Create a Pull Request?

1. On GitHub.com, navigate to the main page of the repository.
2. In the "Branch" menu, choose the branch that contains your commits.
3. Above the list of files, in the yellow banner, click Compare & pull request to create a pull request for the associated branch.
4. Use the base branch dropdown menu to select the branch you'd like to merge your changes into, then use the compare branch drop-down menu to choose the topic branch you made your changes in.
5. Type a title and description for your pull request.
6. To create a pull request that is ready for review, click Create Pull Request. To create a draft pull request, use the drop-down and select Create Draft Pull Request, then click Draft Pull Request. For more information about draft pull requests, see "About pull requests."
