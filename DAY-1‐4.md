Welcome to the 29 wiki!


**DAY-1 & 2**



sudo su
password (root @kali)-[/home/tenet]
ls (does least out the folder)
pwd (print the current)
mousepad sahika.txt
cat sahika.txt
rwx-U (read write execute for users)
rwx-G (read write execute for group)
rwx-O(read write execute for others)
chmod u+rwx,g+rwx,o+rwx (adding)
chmod u-rwx,g-rwx,o-rwx(reducing)
mkdir (make directory)
cd (change directory)
cd.. (are help for jump to previous directory/folder) 
ls -a: Display hiddden files. Hidden files starts with a period(.) at the beginning.
ls -l: Displays permission to files and directories also displays otheradditional information. including owner name,group,file size. and the time of last modification.
ls -la: Displays permissions to files and directories,including hidden files.This is a combination of the other two options. 



 ** DOCKER**
  In DevOps,Docker is a platform that utilizes containerization to package and deploy applications. It allows developers to bundle their application code,runtime,system tools,libraries,and dependencies into a single unit called a container.
FROM alpine
run apk add-no-cache curl
CMD ["echo"' "Hello from Docker!]

docker build-t may-alpine-app
docker run my-alpine-app

docker build -t flask-app .
docker run -p 5000:5000 flask-app
1)mkdir myapp
2)cd myapp
3)touch Dockerfile
4)paste this code in Dockerfile

FROM python:3
WORKDIR /app
COPY./app
RUN

FROM python:
3WORKDIR / appCOPY
/ APPrun PIP INSTALL FLASKcmd
["python", "app.py"]
5)c reate app.py and paste the following content
from flask import Flask
app= Flask(_name_)

@app.rout("/")
defindex():
return "Hello, web from Docker!"

if_name_== "_main_":
app.run(host="0.0.0.0")

6)docker build -t flask-app.
docker run -p 5000:5000 flask-app 


**GIT**
   Git it is a free and open-source distributed version control system used for tracking changes in source code during software development.it allows developers to collaborate on projects,manage different versions of their code and easily revert to previous states. Git is the most popular version control system and is considered the standard of software development. 






**DAY-3**




code
1) mkdir gitdemo
2) cd gitdemo
3) touch index.html app.css
4) git init
5) git add index.html or git add .
6) git commit -m 'Adding html and css'
7) rm index.html, touch app.js ans ls
8) git add .
9) git commit -m 'delete and update'
10) git log
11) git checkout "hash"
12) git branch

git config --list  git config --global user.name "My github username"
 git config --global user.email "My github Email"
 
1) docker container run -d --name nginx-1 -p 80:80 nginx
2) docker container ls
3) docker swarm init --advertise-addr=192.168.0.23
4) Copy the Swan command prompted!
5) Copy paste the swan command new instances
6) docker node ls

GIT: Git is a distributed version control system used to track changes in source code during software development. It allows multiple developers to work on project simultaneously, manage code history,collaborate efficiently.

GIT HUB: GitHub is a cloud-based platform that hosts Git repositories and provides tools for collaboration,version control,and project management.It supports features like pull requests,issues,and GitHub actions for CI/CD.

DOCKER: Docker is a platform that enables developers to package applications into containers-lightweight,portable,and self-sufficient units that include everything needed to run the applications (code, runtime, libraries, etc..).

VIRTUALIZATION: Virtualization is the process of creating virtual instances of computing resources, such as operating system,servers,or storage, on a single physical hardware system using a hypervisor.

CONTAINER: A container is a lightweight, portable, and isolated environment that runs a piece of software and all its dependencies. Unlike virtual machines, containers share the host OS kernel, making then faster and more resources efficient.

HYPERVISOR A hypervisor (also called a Virtual Machine Monitor or VMM) is a software layer that enables the creation and management of Virtual Machines (VMs) by allocating physical resources to each VM.








**DAY-4**



SPLINTER CODE name: Super-Linter

on: push

permissions: # Explicit permissions (recommended by Checkov) contents: read

jobs: super-lint: name: Lint code base runs-on: ubuntu-latest

steps:
  - name: Checkout code
    uses: actions/checkout@v2

  - name: Run Super-Linter
    uses: github/super-linter@v6
    env:
      DEFAULT_BRANCH: main
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
OR name: Super-Linter

on: push

permissions: contents: read

jobs: super-lint: name: Lint code base runs-on: ubuntu-latest

steps:
  - name: Checkout code
    uses: actions/checkout@v4

  - name: Run Super-Linter
    uses: github/super-linter@v6
    env:
      DEFAULT_BRANCH: main
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      VALIDATE_ALL_CODEBASE: true
HTML CODE :

<title>Welcome</title>
Welcome
VS CODE: 1)first create a folder name "micro services". 
2)In VS code, click on a file.
 3)click on "open folder".
 4)then select the folder "micro services".
 5)Click the extension
 6)and search there "go".
 7)then we file the option go ,click on this. 
8)install the go in chrome "go download".
 9)login in go. 
10) create a file name "main.go". 
11) in main.go file write the code, CODE: import (### "fmt" "log" "net/http" ) func main() { http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) { switch r.URL.Path { case "/hello": fmt.Fprintf(w, "Hello, World!") case "/name": fmt.Fprintf(w, "Sahika pathan") case "/RegNumber": fmt.Fprintf(w, "18") case "/Department": fmt.Fprintf(w, "BCA") case "/Color": fmt.Fprintf(w, "Black") default: http.NotFound(w, r) } })

fmt.Printf("Server running (port=8080), route: http://localhost:8080/hello\n")
if err := http.ListenAndServe(":8080", nil); err != nil {
	log.Fatal(err)
}}
Step1- cd/var/www/html Step2- Add an index.html file in this directory Step3- systemctl start apache2 Step4- ifconfig Step5- systemd/system/apache2.service;en> Active Step6- systemctl stop apache2 Step7- service apache2 start Step8- service apache2 status Step9- service apache2 stop

/ - The top-level directory is the root file system and contains all the files required to boot the operating system before other file systems are mounted, as well as the file required to boot other file systems. After boot, all of the other file system are mounted are standard mount points as sub directories of the root.

/bin- contains essential commands.
 /boot- consists of the static boot loader, kernel executable, and files required to boot the Linux OS.
 /dev - contains device files to facilitate access to every hardware device attached to the system.
 /etc- local system configuration files. configuration files for installed applications may be saved here as well.
 /home- Each user on the system has a sub directory here for the storage.
 /lib- Shared library files that are required for system boot.
 /mnt- Temporary mount point for regular file system.
 /opt- optional files such as third-party tools can be saved here.
 /root- The home directory for the root user.
 /sbin- The directory contains executable used for system administration(binary system files).
 /tmp- The operating system and many programs use this directory to store temporary files. This directory is generally cleared upon system boot and may be deleted at other times without any warning.

