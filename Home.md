### Install Docker on Windows 7/8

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

