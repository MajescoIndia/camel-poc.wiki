This document walk you through setting up git and cloning the repository through a proxy server.

## For Setting up proxy to connect to a repository:

### For Windows:




    C:\> set HTTP_PROXY=http://proxy.mycompany:80
    C:\> git config --global http.proxy %HTTP_PROXY%

### For Linux:




    $ HTTP_PROXY=http://proxy.mycompany:80
    $ git config --global http.proxy $HTTP_PROXY

Still it will show some error like : `SSL certificate problem: unable to get local issuer certificate`

to suppress the error you need to set GIT_SSL_NO_VERIFY=true
eg. `GIT_SSL_NO_VERIFY=true git clone https://github.com/biplabnayak/Camel-POCs.git`

after that local repository directory and set http.sslVerify property to false.

eg:



        cd Camel-POCs
        git config http.sslVerify "false"
