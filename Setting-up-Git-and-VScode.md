# Setting up Git and VScode

## Download  

- [Download Git here](https://git-scm.com/downloads)  
- [Download Python V3 here](https://www.python.org/downloads/)  
- [Download VS code here](https://code.visualstudio.com/download) *Other text-editors are also okay, however i might will not be able to support you*  

## GitHub  

1. [Go to GitHub](https://github.com/login) and login to your account / make an account.  
2. Add [this repro](https://github.com/Holandsoest/art-to-music) to your account.  

## Linking your VS code to your GitHub account  

1. Open VS code  
2. Go to extensions tab
![image](https://user-images.githubusercontent.com/103452406/221569157-b7c780f4-ba3a-4466-884d-1ed002abcdf9.png)  
3. Install Python by Microsoft
![image](https://user-images.githubusercontent.com/103452406/221569533-6d9cb317-4e9f-4296-b7a0-5e0396c4ad77.png)  

---

4. Go to the Git tab
![image](https://user-images.githubusercontent.com/103452406/221570330-9767be5a-b060-4837-a004-135135f2f977.png)  
5. Clone repository  
6. On the top is says clone from GitHub  
7. Allow VS code to open GitHub
![image](https://user-images.githubusercontent.com/103452406/221570715-4d42f595-7199-40cf-9f58-442d7424801e.png)
8. Allow GitHub to open VS code  
9. Allow VS code to recieve data from GitHub  
10. Select `/art-to-music`  
11. Choose a place to store the project on your computer ***DO NOT CHOOSE TEAMS***.  

## Config Git for the first time

Enter the following commands in a terminal for both Linux and Windows  
`git config --global user.name "My real name"`  
`git config --global user.email "My_own_emailaddress@gmail.com"`  
*Your teammembers will see this name so make it your own*  
*If you have multiple computers than you can keep these the same or slightly different (whatever you want)*  

### For Windows only

Enter the following commands in a terminal  
`git config --global core.autocrlf true` *It tells Git to remove / add **c**arage **r**eturn and **l**ine **f**eed, what is a feature of windows from back when typewriters where commonplace*  
