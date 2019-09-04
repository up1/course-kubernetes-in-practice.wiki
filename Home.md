# Software Requirements
* [Docker Community Edition](https://www.docker.com/get-started)
* Kubernetes
	* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
	* [MiniKube for Kubernetes cluster on development manchine](https://kubernetes.io/docs/setup/minikube/)
	* [KubeCtl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
* [Visual Studio Code](https://code.visualstudio.com/)
* [Signup Google Cloud](https://cloud.google.com/) + setting your billing (Get free 200USD)

# Check your system

### 1. Docker
Check version of docker both client and server
```
$docker version

Client:
 Version:           18.06.1-ce
 API version:       1.38
 Go version:        go1.10.3
 Git commit:        e68fc7a
 Built:             Tue Aug 21 17:21:31 2018
 OS/Arch:           darwin/amd64
 Experimental:      false

Server:
 Engine:
  Version:          18.06.1-ce
  API version:      1.38 (minimum version 1.12)
  Go version:       go1.10.3
  Git commit:       e68fc7a
  Built:            Tue Aug 21 17:29:02 2018
  OS/Arch:          linux/amd64
  Experimental:     true
```

Try to download image from [Docker Hub](https://hub.docker.com/_/nginx/)
```
$docker image pull nginx
$docker image ls
```

### 2. MiniKube
```
$minikube up
```
