# Git 

- [A basic intro to submodules](https://longair.net/blog/2010/06/02/git-submodules-explained/)

#### Adding Existing Repo to GitHub

This is a handy way of migrating an existing repo from, let's say, GitLab to GitHub. This will maintain the commit history. 

 1. First, create a new repo for your GitHub account. **Make sure to set your privacy preferences before you proceed! **

 2. add your newly created repo on GitHub as a remote to repo you want to migrate:

```
git remote add github https://<user-name>@github.com/<user-name>/<new-repo-name>.git
```

 3. Now push the content of the existing repo to the newly created repo:
 
```
git push --merge github
```

 4. Now remove the github remote from the original repo:

```
git remote remove github
```
