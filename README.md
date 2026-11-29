# Devops-git-project
Devops-git-project


| Content |
|---|
| 01-Devops Theory |
| 02-Git |
| 03-Github |






Git commands 

Local Repository 
--
git config --global user.name "username"
git config --global user.email "user@gmail.com "

git 

```
git add <file.name>

git commit -m "message"

git status 

git logs

```

------------------------------------------------------

Difference

git diff < filename >

![[Pasted image 20261126075343.png]]

Git Restore

cmd :

```
git restore <filename>
``` 

- to restore the file from the changes 
![[Pasted image 20261126080414.png]]

- if the file staged , for unstage use below command 

```
git restore --staged <filename>
```

 - To restrore the commited changes  to stage area (local directory to stage area)

```
git reset --soft HEAD~1
```

- to delete the code completly from the commit

```
git reset --hard HEAD~1
```

