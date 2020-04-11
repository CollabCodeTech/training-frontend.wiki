A Complete List of Helpful Documents in How To Use, Work And Contribute to the Project

- [[Home]]
  - [[How To]]
    - [Update-Your-Fork](#update-your-fork)

## Update Your Fork

### Steps

1. Add UpStream

- If you Use SSH

```sh
git remote add upstream git@github.com:CollabCodeTech/training-frontend.git
```

- If you Use HTTPS

```sh
git remote add upstream https://github.com/CollabCodeTech/training-frontend.git
```

2. Update UpStream

```sh
git fetch upstream
```

3. Update your Local Repo

```sh
git rebase upstream/develop
```

4. Update Your Remote Fork

```sh
git push -f origin develop
```