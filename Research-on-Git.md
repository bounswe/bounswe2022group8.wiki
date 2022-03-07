![indir](https://user-images.githubusercontent.com/71488784/157059177-d175f4e6-60df-4d6e-91e8-eeecab258c76.png) ![indir (1)](https://user-images.githubusercontent.com/71488784/157059592-63febade-2cf7-4250-addd-5380fccb95a2.png)

# What is git? Git vs. Github? 🤔 
Git is the most popular version control system in the world. A version control system records the changes we made to our code over time in a special database called a repository. With the help of this control version, we can look at our project history and see who has made what changes, easily communicate the changes in the project with our group members. We can easily revert our project back to an earlier state which makes our job way easier because otherwise, we would have to constantly store copies of the whole project in various locations, and tracking the contributions of other team members would be extremely difficult. Version control systems fall into two categories: Centralized and Distributed. Git is an example of a distributed version control system. 
 
![indir (2)](https://user-images.githubusercontent.com/71488784/157112386-a43329a8-8883-42d2-aae3-a505a3bb24c5.png)

On the other hand, Github is a Git repository hosting service, which provides a web-based graphical interface and it helps every team member to work together on the project from anywhere and makes it easy for them to collaborate. 


# Useful Git Commands

## Setup
First, set up your environment to use Git.<br>
* ```git config --global user.name "[name]"”```: Configure your Git user name. <br>
* ```git config --global user.email "[email]"```: Configure your Git email address you will be using.<br>
* ```git config --global color.ui auto```: Set automatic command line coloring for Git for easy reviewing.<br>

## Init
Initialize your working directory.<br>
* ```git init```: Initialize an existing directory as a Git repository.
* ```git clone [url]```: Retrieve an entire repository from a hosted location via URL.

## Commit and Push
These are the most commonly used Git commands while working on a repository.<br>
* ```git status```: Shows the status of changes as untracked, modified, or staged.
* ```git add [file]```: Add a file to commit.
* ```git commit -m “[describe what you did briefly]”```: Commit the modified files, in other words commit the staged content as a new commit snapshot.
* ```git push```: Push the committed files to the repository.
* ```git pull```: Fetch the updated content in the remote repository to your local environment.

## Branch & Merge
* ```git branch```: List your branches. Currently active branch will be marked with a ```*```.
* ```git branch [branch]```: Create a new branch with the given branch name.
* ```git checkout [branch]```: Change your currently active branch to the branch with the given name.
* ```git merge [branch]```: Merge the history of the specified branch the into currently active one.
* ```git log```: Shows the commit history of the current branch.


# Useful Video Tutorials on Git and Github 📺 
* [Git For Ages 4 and Up](https://www.youtube.com/watch?v=1ffBJ4sVUb4&t=58s)
* [Git - Command Line Basics](https://www.youtube.com/watch?v=HVsySz-h9r4)
* [Git vs. Github: What's the difference?](https://www.youtube.com/watch?v=wpISo9TNjfU)
* [Github Tutorial For Beginners](https://www.youtube.com/watch?v=0fKg7e37bQE) -Very good introduction to git&github. -Explains the motivation behind git. -Gives easy to understand practical examples.

# Miscellaneous 👾 
* [An interactive playground to learn git branching](https://learngitbranching.js.org/)
* [Git Documentation](https://git-scm.com/docs)

# References 🧾 
* [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)
* [Github Docs](https://docs.github.com/en/get-started/using-git/about-git)
* [Git - 50 Git Commands You Should Know](https://www.freecodecamp.org/news/git-cheat-sheet/)
* [An Intro to Git and GitHub for Beginners (Tutorial)](https://product.hubspot.com/blog/git-and-github-tutorial-for-beginners) -Concise yet intuitive explanations. -Step by step instructions with visuals of the code. -Could be a great starting point to follow along, when trying one's hand at git. -Also offers additional advice and links at the end for common difficulties and further improvement.