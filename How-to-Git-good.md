## Cheat sheet  

- `git fetch` to sync your version with [Github](https://github.com/Holandsoest/art-to-music)  
- `git status` compares your version with [Github](https://github.com/Holandsoest/art-to-music)  
- `git merge origin/develop` to merge `develop` back into your chosen branch.

## The general idea  

Git is a tool to synchronistische code across multiple software developers.  
[Github](https://github.com/Holandsoest/art-to-music) is a tool that does this via a cloud. *And it is free so that is also nice.*  

Git uses the idea of a tree-like structure.  
2 branches are the most important.  

- `Master` (sometimes also called `main` or `release`) *It holds the latest demo that a person from the outside can use.* ***You may not upload to this branch unless it is a proper release of the entire software***    
- `develop` (sometimes also called `debug`) *It holds the latest version of the software with all the features that are done* **If it does not build you should report this to your teammates as that is not the intention**  

![Git](https://user-images.githubusercontent.com/103452406/219382481-615318d5-30bd-463b-9852-0dde676ffe0b.png)

In case you want to make a new feature for example `feature-leds` wherein you want to add leds to your project: (see above)  

### new branch  

1. Select the `develop` branch at the bottom-left of vs-code  
![image](https://user-images.githubusercontent.com/103452406/219387155-e2a59089-bc3f-4edb-97a6-0d444403dfd0.png)
2. `git fetch` in the terminal to update your version with the server.  
3. Click the branches menu again and select `Create new branch from ...` and then select `develop` and give your branch a logical name like: `add-leds`  
4. Publish your branch quickly as now your teammates know that you have started  
![image](https://user-images.githubusercontent.com/103452406/219388829-22309378-21f0-4290-9776-91664be018bd.png)
5. `git fetch` in the terminal to update your version with the server.  

### How often to commit  

Every time you want to made a change you need to `ctrl + s` to save your work,  
and then write a clear short description like: `define led pin-numbers`.  
![image](https://user-images.githubusercontent.com/103452406/219390118-b4b81c6a-25ec-4dc5-b766-1ae722c00b68.png)
Add the files to the "stage" and **then** press commit.  
A message pops up if you want to sync with the server so also use that button to fetch.

*Note: Commits don't cost anything so use them whenever you are happy with your progress. Whenever somebody hovers over code it is posible to see what commit it was apart of so that is super nice*  
**Note: Do make sure that your code works, before you commit. Pollution in commits is very stressful**  

### Prepare for merge

1. `git fetch` to sync.
2. `git merge origin/develop` to merge any missed changes from develop back into your branch.  
3. Solve any merge conflicts  
4. Quickly test your branch if it still works.  
5. Create a [`pull request` on Github](https://github.com/Holandsoest/art-to-music/compare/develop...develop) `develop` <- `your-branch`  

## Git housekeeping  

### Local
*Your personal responsibility to do the housekeeping*  
![image](https://user-images.githubusercontent.com/103452406/230896161-e0b916db-689d-4a9b-8bbd-b73acbb9dacf.png)  
Local branches look like this `your-branch-name` and have a cute tree-like/ git-like pictogram.  
These branches are on your computer.  
If you do not want to keep a branch you made/had you can delete it.  
**Make sure to first upload it to GitHub if you would like to keep changes**  
`git branch -d your-branch-name` to ask Git politely to remove a branch.  
> `-d` Politely ask Git to remove the branch. Git might help you with if you messed something up and stop you from doing something stupid.  
> `-D` Demand Git to remove the branch. It will not stop you. You might break things...  
#### It don work?
`> git branch -d Git-housekeeping-test` might return: `error: Cannot delete branch 'Git-housekeeping-test' checked out at 'C:/Program Files/GitHub/art-to-music'`  
You cannot remove the branch that you are currently inside.  You can of course just enter another branch and that is solved.  
  
Report any other problems to me and i will add them --Koen  


### References to a remote branch
*Your personal responsibility to do the housekeeping*  
![image](https://user-images.githubusercontent.com/103452406/230894306-35b3debe-ccf5-45f5-88ee-7a19a65f5d98.png)  
References to remote repositories look like this `origin/your-branch-name` and they have a cute cloud pictogram.  
These are references to GitHub.  
You can remove all broken references (those are references to branches that do not longer exists on GitHub) by typing the following command in your terminal.  
`git remote prune origin`  

If you want to do this every time you `git fetch` you can also do `git fetch -p --all`  
> `-p`: Prune stale branches  
> `--all`: Fetch all branches and not just the one i have selected at the moment.  

### remote branches  
*Ask me anytime to help you maintain the GitHub*  
![image](https://user-images.githubusercontent.com/103452406/230904424-45e06fab-89a7-47e6-9c2a-6da767c99e97.png)  
Remote branches are on our GitHub page in: [all branches -> Yours](https://github.com/Holandsoest/art-to-music/branches/yours)  
You can click the trashcan to ***PERMINATNLY DELETE THE BRANCH***  
![image](https://user-images.githubusercontent.com/103452406/230904859-1e625b67-d793-4f2d-abaa-2abc319513a1.png)  
It will still be able to revert for a few moments, but after that it is gone. FOREVER.  
Nobody will not be able to `commit`, `push` & `sync` to it anymore.  