# important commands
To push:  
git status  
git add .  
git commit -m '<message>'  
git push -u origin master  

To pull:  
git pull

You want to nuke commit C and never see it again. You do this:  
git reset --hard HEAD~1


## and also
git log
:q to exit the log
g log –oneline


# previous issues

trying git commit
fatal> empty ident name
git config --global user.email "aurelienbr@hotmail.com"
git config --global user.name "RobertoBalamino"
git commit again
commit_editmsg in console

git remote add origin https://github.com/RobertoBalamino/aminoRepo



Since you are learning Git, know that this has little to do with git but with the text editor configured for use. In vim, you can press i to start entering text and save by pressing esc and :wq and enter, this will commit with the message you typed. In your current state, to just come out without committing, you can do :q instead of the :wq as mentioned above.
