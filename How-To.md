A Complete List of Helpful Documents in How To Use, Work And Contribute to the Project

- [[Home]]
  - [[How To]]
    - [Update-Your-Fork](#update-your-fork)
    - [Create-a-new-branch-detached-from-upstream](#create-a-new-branch-detached-from-upstream)

## Update Your Fork

### Steps

1. Add UpStream

```sh
git remote add upstream https://github.com/CollabCodeTech/training-frontend.git
```

2. Pull UpStream Branch

```sh
git pull upstream develop
```

3. Update your Local Develop Repo Branch

```sh
git checkout develop
git reset --hard upstream/develop
```

> If you have any conflicts with your local branch, checkout to master and delete local branch develop

```sh
git checkout master
git branch -D develop
git checkout develop
git reset --hard upstream/develop
```


4. Update Your Remote Fork

```sh
git push origin develop --force
```
5. Update Your Local Repo from Origin

```sh
git fetch origin
```

## Create a New Branch Detached From Upstream

1. Checkout Upstream Develop Detached Branch

```sh
git checkout upstream/develop
```

2. Create a new Local Branch

```sh
git checkout -b Feature/<branchname>
```

3. Push your local Branch to Origin

```sh
git push -u origin Feature/<branchname> 
```