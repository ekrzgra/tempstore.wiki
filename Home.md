## Install Docker on Windows 7/8

Download and install Docker Toolbox: 
https://download.docker.com/win/stable/DockerToolbox.exe

Run docker-quick start terminal. Possible need to disable Hyper-V in Windows.

**In Cygwin**  
edit **.bashrc**, and append:  
> 
    export DOCKER_HOST=tcp://192.168.99.100:2376  
    export DOCKER_MACHINE_NAME=default  
    export DOCKER_TLS_VERIFY=1  
    export DOCKER_CERT_PATH=c:\\Users\\${USER}\\.docker\\machine\\machines\\default      
    export TERM=cygwin  
> 

## Limitations

* In Cygwin -t option doesn't work. There are some workarounds, but it doesn't work out of the box. It works with conEmu:  
> 
https://www.fosshub.com/ConEmu.html

* when starting container it is started in virtual machine, so the port option (-p) maps virtual machine port to container port. E.g. when starting mysql with -p 3306:3306, then it is not possible to log in to it with localhost:3306, but vm ip host must be provided  
>  
 vm IP host can be checked with:  
 docker-machine ip default
