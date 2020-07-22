# Branch Workflow

### Creating a new branch:
* In the terminal, enter `git checkout -b your-branch-name`. This will create a new branch called `your-branch-name`. You can verify this by running `git branch`.
* Add & commit your changes as normal.
* To push your branch to github, use the command `git push origin your-branch-name`.

### Creating a Pull Request:
* On the main repo page on GitHub, click "Compare & Pull Request".
* On the next page, add a description of the work that was done and click the "Pull Request" button.
* This should create a pull request for your branch, viewable under the Pull Requests tab on the repo.

### Reviewing Pull Requests:
* Each reviewer should carefully look at the code to make sure all changes are understood & will not break the website. It is far easier to change something on a branch than after it has been pushed to master!
* To view commits from a pull request locally, use the following console commands:
  ```
  git fetch
  ```

  ```
  git checkout -b your-branch-name origin/your-branch-name
  ```
* After reviewing / testing the code, return to the master branch by typing `git checkout master` in the console.
* Go back to the pull requests tab on GitHub and select the request you were reviewing. If you click the "Files Changed" tab, you should see all changes made.
* If there are any changes you would like made, you can click the line number to leave a comment the PR author will see and should address before approval. Otherwise click "Review changes" and approve the PR.
* Click the "Merge pull request" button to add the branch's changes into master. Once complete you can delete the feature branch from your machine by running the following in your terminal: `git branch -D your-branch-name`
* Remember to use `git pull` on your master branch to update it!

### Notes on Pull Requests:

Have 2 reviewers for each PR pull request
Watch out for multiple people working on the same files. So make different script files. Ideally, each person working on their own file. Set a PR process. Pull from master, switch back to the branch, fix merge issues on branch.
Assuming they are on their own branch, my-branch
`git checkout master`
`git pull`
`git checkout my-branch`
`git merge master`
^This is to update your branch with master after a PR is merged.
Each person has to do this. & Accept changes made by others. If changes from master are not accepted, and later that person does a PR with my-branch, then it can break master.
Look at files changed.
**Get the git history extension.**