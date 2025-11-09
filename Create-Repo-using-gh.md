# Create GitHub repo using gh CLI

## Step 1
Open your terminal and use the `cd` command to navigate to your working directory `email-free`.
```shell
cd email-free
```

## Step 2
Create a new Git repository in that folder. Use the `-b main` flag to set the name of the default branch to "main"
```shell
git init -b main
```

## Step 3
Stage all your existing files for the first commit.
```shell
git add .
```

## Step 4
Create the first commit with your files
```shell
git commit -m "Initial commit"
```

## Step 5
Create a new repository on GitHub, set the remote, and push your code
```shell
gh repo create --source=. --public --push
```