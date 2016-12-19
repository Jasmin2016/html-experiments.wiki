1. Open html-experiments in Atom
2. Make some changes
3. Open terminal
4. Navigate to the html-experiments folder (this is the git repository)
```
cd Desktop
cd html-experiments
```
5. Pull any changes (there probably won't be any, but it's good to get in the habit of pulling first)
```
git pull
```
6. Check on the status of the files in the repository. This will list any changes that have been made. 
```
git status
```
7. At this point, you must decide which changes you want to save as a checkpoint (commit). This will probably be all of them, but maybe not

To add ALL changes
```
git add .
```

To add specific changes
```
git add file1
git add file2
git add file3
...
```
8. Now that you've added some changes, you should commit them. *Don't forget* the `-m` or the quotes around the description!!
```
git commit -m "A description of the changes"
```
9. Now you've made a commit (checkpoint) on your local clone of the repository. In order for others to see it, you must push it back to github
```
git push
```
10. You're done! You can go to github.com to see the changes.