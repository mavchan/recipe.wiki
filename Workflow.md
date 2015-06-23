### Pulling changes from GitHub
1. Open terminal and type `cd ~/recipe`
2. If you have any uncommitted changes, you must either commit them (steps 1-3 below) or stash them (`git stash`)
3. Pull changes: `git pull origin master`
4. If you stashed changes, run `git stash pop`


### Pushing your changes to GitHub
1. Open terminal and type `cd ~/recipe`
2. Add the files you've modified/created. You can run `git status` to see what files you've changed. In general, you should be pushing frequently to the repo, so you can usually do `git add -A`
3. Commit your files: `git commit -m "Message about your commit"`
4. Push to the remote branch: `git push -u origin master` (note, if you run this once, subsequent pushes can be done by calling `git push`)