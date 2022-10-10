# Checklist for finishing a task in git:

## 1. Update git remote information to your local repo  
`git fetch`  

## 2. Grab the updated development branch to your local repo  
`git checkout development`  
`git pull development`  

## 3. Update your US branch with the new development  
`git checkout US#`  
`git rebase development`  

## 4. Update your task branch with the new US#  
`git checkout Task#`  
`git rebase US#`  
`git push -u origin Task#`  