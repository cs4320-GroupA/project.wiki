**Every-time you start working on your project**:  
git checkout master  
git pull  
git checkout *yourDevBranch*   
git pull origin master    
<now both of you master branch and development branch is up to date>     
**!!It's always good to stay current, pull often and frequently!!**     
   
**When you are ready to push**     
git checkout *yourDevBranch*     
git status (shows all files and status)     
git add (all files you make changes to)    
git commit    
git checkout master    
git pull     
git merge *yourDevBranch*     
(There shouldn't really be a merge conflict as long as you dev station is always up to date)     
(But if there is then fix them)    
git push   
git push github master   
git checkout *yourDevBranch*    
git push github *yourDevBranch*     
**(The web site should be running your changes by now!!!)**