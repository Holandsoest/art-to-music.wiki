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
