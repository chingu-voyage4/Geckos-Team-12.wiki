# Git

### Basic workflow summary
* Clone `develop` branch
* Create working branch for a specific task
* Work on the task, make regular commits to avoid losing your progress
* Once ready, create a Pull Request to `develop`.
* At the end of the sprint, we create a PR to merge `develop` into `master`.


### During Sprint/ Stage

First everyone should clone our Github repo to their local repo (`git clone <URL>`)

**Nobody does anything to Master branch during sprints**

1. Pull (or fetch) develop branch to your local repo (`git pull origin develop`)
2. Create and checkout a separate branch in your local repo for your section:  `git checkout -b <your-section-name>` 
Always check you're in the right branch: `git branch` / `git checkout <your-section-name>`
3. ‎Work on your section
4. ‎Stage (`git add .`) and commit changes (`git commit -am "<Title of the commit>"`)
5. ‎Push to remote branch of YOUR SECTION (`git push origin <your-section-name>`) The first time you do this, Waffle will move your card to “In progress”.
6. ‎Keep working and repeat steps 2-5 until your section is finished. (Make sure you're in the right branch!)
7. ‎When your section is finished and you pushed the final commit to remote branch `<your-section-name>`, create a pull request to merge `<your-section-name>` with `develop`.
8. ‎Waffle should then move the card automatically to “Review”
9. ‎Somebody else will have a look at your pull request and then if all looks good approve the merging with develop branch.
10. ‎The reviewer will delete `<your-section-name>` branch on Github
11. ‎ Waffle should automatically move the issue to “Done”

### When a sprint is completed

* After testing, a pull request to merge `develop` into `master` should be created
* Project Manager checks and approves pull request

### Resources
[Voyage Wiki on Git Workflow](https://github.com/Chingu-cohorts/voyage-wiki/wiki/ProjSetup-Git-Workflow)

##

# Waffle and Git

* In order for Waffle to detect changes, branches need to end with #number-of-issue.
For example, if you’re working on the header of the page, which is associated with issue 6, the branch name would be header#6

* When you make your first commit to the (remote) branch of your issue, Waffle will move your card to “In Progress”.

* When you create a pull request, the description/name needs to contain a keyword (e.g. Closes, Closed) + your issue number.
E.g. Closes #6

* When the pull request is merged, waffle will move your card to “Done”.

### Resources

##

# How to use Waffle
### Create new issues/ cards
* You can create new issues/ cards inside Waffle, these will automatically be added to Github
* You can also create the issues inside Github and theu will be added to Waffle

### Resources