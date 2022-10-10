# Checklist for starting a task in git:

## 1. Update git remote information to your local repo  
`git fetch ` 

## 2. Grab the updated development branch to your local repo  
`git checkout development`  
`git pull development`  

## 3. Update your US branch with the new development  
`git checkout US#`  
`git rebase development`  

## 4. Create your task branch  
`git checkout -b Task#`  
