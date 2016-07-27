This document walk you through setting up git and cloning the repository through a proxy server.

## For Setting up proxy to connect to a repository:





      git config --global http.proxy host:port
      
      git config --global http.proxy http://proxyuser:proxypwd@proxy.server.com:8080
      git config --global https.proxy https://proxyuser:proxypwd@proxy.server.com:8080

Still it will show some error like : `SSL certificate problem: unable to get local issuer certificate`

to suppress the error you need to set GIT_SSL_NO_VERIFY=true

or use flag {{ git config --global http.sslVerify false}}
eg. 



     GIT_SSL_NO_VERIFY=true git clone https://github.com/biplabnayak/Camel-POCs.git

after that local repository directory and set http.sslVerify property to false.

eg:



        cd Camel-POCs
        git config http.sslVerify "false"

Undo proxy setting :



     git config --global --unset https.proxy
     git config --global --unset http.proxy


## Pull from remote Ignoring Local Changes :

If you mean you want the pull to overwrite local changes, doing the merge as if the working tree were clean, well, clean the working tree:




       git reset --hard
       git pull
If there are untracked local files you could use git clean to remove them. Use git clean -f to remove untracked files, -df to remove untracked files and directories, and -xdf to remove untracked or ignored files or directories.


If on the other hand you want to keep the local modifications somehow, you'd use stash to hide them away before pulling, then reapply them afterwards:




       git stash
       git pull
       git stash pop
I don't think it makes any sense to literally ignore the changes, though - half of pull is merge, and it needs to merge the committed versions of content with the versions it fetched.

If you want to fully reset to the remote's state, 



       git fetch --all
       git reset --hard origin/<branch>
