## Install Docker on Windows 7/8

Download and install Docker Toolbox: 
https://download.docker.com/win/stable/DockerToolbox.exe

Download and install ConEmu:
https://www.fosshub.com/ConEmu.html

Run ConEmu and choose tools: Docker

* when starting container it is started in virtual machine, so the port option (-p) maps virtual machine port to container port. E.g. when starting mysql with -p 3306:3306, then it is not possible to log in to it with localhost:3306, but vm ip host must be provided  
>  
 vm IP host can be checked with:  
 docker-machine ip default
