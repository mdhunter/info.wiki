[Note: Many of these were generated over years of development, working in a closed development environment where access to the latest and greatest tools and methodologies was not available. It may be that some of this guidance is obsolete and will be updated.]

## Useful aliases
co = checkout  
br = branch  
ci = commit  
st = status  
unstage = reset HEAD --  
last = log -l HEAD  
lg = log --color --graph --pretty-format:'%Cred%h%Creset - %C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit  

## Useful commands to remember
### Diffing a whole tree
Using the gitk client:  
 gitk  

### Diffing a file between current and previous revisions
 git diff HEAD^..HEAD -- <file>  
Or, using the gitk client:  
 gitk <file>  

### Listing branches
To list all branches:  
 git branch -a  
To list only remote branches:  
 git branch -r  

### Finding who last modified a line
 git blame <file>  

## Merging a branch without creating a commit
While the standard merge is perfectly fine, it generates a meaningless commit comment (e.g., "merge of branch 'foobar'). I wanted to be able to work on a local feature branch and merge it in, with the ability to create a single commit with the gist of the changes on the branch. As it turns out, the way to do this is to "squash" the merge via:  
 git merge --squash <branch>  
This is roughly equivalent to creating a path from the named branch and applying it to the current branch. From there, you can commit as normal and supply a meaningful commit comment that describes the overall work of the feature branch. However, it does leave the branch in an unmerged state, and you will have to force a delete of the branch with:  
 git branch -D <branch>  

## Committing and pushing cleanly
A typical pattern of working with git (at least as I've seen) is:  
 git pull  
 <make changes>  
 git add  
 git commit  
 git push  

If there are others working on a given branch, that last push will often by accompanied by a message saying that it is not possible to push because the remote is already ahead by one or more commits. So, then, the usual guidance is to do the following:  
 git pull  
 git push  

The pull then performs a merge and generates a merge commit. This is expected behavior, but leads to a very messy graph, which can be hard to follow. A good strategy to smooth out the branchiness is to 1) frequently pull, up to just before committing; or, 2) plan to commit complete features and strategically roll back a single commit. A pattern that I've developed along the lines of #2 looks like the following:  
 git pull  
 <make changes>  
 git pull  
 git add  
 git commit  
 git push  
 <receive error message>  
 git reset HEAD~1  
 git pull  
 git commit  
 git push  

An even better pattern of behavior is the one-line commit/push:  
 git pull && git commit -m "<commit comment>" && git push  

## To generate an apply a patch
 git format-patch --ignore-all-space -1 (will generate a file like 0001_<comment>.patch)  
 git checkout <branch_to_merge_into>  
 git apply --reject --ignore-whitespace <patch_file>  
 rm <patch_file>  