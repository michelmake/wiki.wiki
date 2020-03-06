# Git 

- [A basic intro to submodules (external link)](https://longair.net/blog/2010/06/02/git-submodules-explained/)
- [Adding Existing Repo to GitHub](## Adding Existing Repo to GitHub)
## Adding Existing Repo to GitHub

This is a handy way of migrating an existing repo from, let's say, GitLab to GitHub. This will maintain the commit history. 

 1. First, create a new repo for your GitHub account. **Make sure to set your privacy preferences before you proceed! **

 2. Add your newly created repo on GitHub as a remote to repo you want to migrate:

```
git remote add github https://<user-name>@github.com/<user-name>/<new-repo-name>.git
```

 3. Now push the content of the existing repo to the newly created repo:
 
```
git push --merge github
```

 4. If you would like to keep both repositories completely separate, you might want to remove the GitHub remote from the original repository and clone it again freshly from GitHub. For this you first need to remove the github remote from the original repo:
```
git remote remove github
```
 Cloning the new repo from GitHub, I hope, doesn't need an explanation.
