You can follow this [tutorial](https://medium.com/@paul.pietzko/mirroring-a-github-repository-keep-your-fork-updated-automatically-3dcc199b647c)

# Sum-up : 

You'll need to create a folder on your local machine (or container) to update manually your repository. 

## Steps : 

1. Clone the Original Repository as a Bare Mirror

```
git clone --mirror https://github.com/corentin-P/Portfolio.git
```

2. Create a repository on your github account

3. Push the Mirror to Your GitHub Repository
```
cd abc-repo.git
git remote set-url --push origin https://github.com/your-username/mirror-repo.git
git push --mirror
```

4. Fetch Updates from the Original Repository
```
git fetch -p origin
git push --mirror
```

5. Then you can add the different config files you want to create your own portfolio