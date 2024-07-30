The currently defined pipeline should be to upload all new changes to `development` (represented by [https://dev.sotn.io/](https://dev.sotn.io/)), test them there and then if they're fully functional merge them into `master` (represented by [https://sotn.io/](https://sotn.io/)). To upload changes into `master`, the only thing needed is to merge `development` into `master`. But to upload changes to the dev page, the process is different.
The [dev.sotn.io repository](https://github.com/3snowp7im/dev.sotn.io) has all the minimum files to create a Github Page. But this repository does not have the code itself. Instead it uses a [submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) which is basically a pointer to a given commit in another project. This is useful to implement code from other projects into one, and in this case it's used to create a different Github Page (which you can have one per repository). So from Github you will see that the "folder" is actually highlighted in blue, which means it's a link to a commit in another repo, in this example it's commit 0ed4c9b from the development branch.
![](https://i.imgur.com/5PVMeEv.png)

* You will need access to the [https://github.com/3snowp7im/dev.sotn.io](https://github.com/3snowp7im/dev.sotn.io) repository in order to upload any changes.

Once you finished committing and pushing all your progress to development and are ready to let users test them out, follow these instructions:

1. Go to the [dev.sotn.io repository](https://github.com/3snowp7im/dev.sotn.io) 
2. Clone it locally. There is only one branch, `master`. 
3. Update the submodule. This is how you can do it from the Git Bash console:

```
# Step 1: Update the submodule
git submodule update --init
git submodule update --remote --merge

# Step 2: Add the submodule changes to the staging area
git add .

# Step 3: Commit the changes
git commit -m "Update submodule to latest commit"

# Step 4: Push the changes to the remote repository
git push origin master
```
4. You're done! If the submodule updated successfully you will see that the submodule is now pointing to the latest commit in [SotN-Randomizer's development branch](https://github.com/3snowp7im/SotN-Randomizer/tree/development), and you should also see a running/completed deployment in the [dev.sotn.io repository](https://github.com/3snowp7im/dev.sotn.io). 
You can see the commit id in the top bar:
![Commit ID](https://i.imgur.com/TqGu7Vi.png)

And the deployments on the right-side menu:
![](https://i.imgur.com/bFNGwzA.png)