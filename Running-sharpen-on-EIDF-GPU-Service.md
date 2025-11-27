
# Introduction

This document describes how to deploy sharpen on the EIDF GPU Service.

NB In all the examples in this document, take care to replace my username, `gp-eidfstaff`, with your own username, and replace my project code, `eidf114`, with your own project code.

## Overview of the GPU Service

The EIDF GPU Service uses nvidia GPUs: 32 H100 80GB GPUs and 223 A100 GPUs, where the latter is in various multi-use and single-use GPU configurations.

It is hosted on multiple HPE Apollo 6500 Gen10 servers, each of which offers 8 GPUs, 1TiB of RAM and 256 CPU cores. Kubernetes is employed its a container management system, and Ceph pools provide storage. 

Users can employ 8 GPUs at most, with access to both MIG-enabled (multi-instance GPU) and full GPUs.



## General GPU application development workflow

The following workflow seeks to replicate the traditional HPC application development workflow.

1. Create and publish a docker image to execute a bash script.  
2. Login into your GPU-enabled VM  
3. Create a persistent volume (PV) - a file space the VM and your container share between them - using a PVC YAML files and apply them using kubectl  
4. Submit a YAML batch script for a long-running lightweight pod to enable the PV before and after the main jobs have been run
5. Create a Yaml batch script to pull and deploy your container image  
6. Stage files to the PV as required  
    i. myscript.sh and input file  
    ii. source files and Makefile if re-compiling  
7. Edits/compilations/test runs/etc  
    i. edit source and Makefile files for the PV
    ii. edit myscript.sh to reflect work required: `make`, `run`, or `make && run`.  
8. Repeatedly submit YAML scripts to pull and deploy your image 
9. Retrieve results from the PV
10. If there's remaining work, return to 6.
9. Clean up the persistent and any stale containers     

## Sharpen exercise

Here we detail each step in the workflow above using sharpen as the exercise.

If you wish to **use an existing container image** built for this sharpen exercise, jump to the subsection below entitled "Login into your GPU-enabled VM".

The stages are as follows
* Create and publish docker image  
* Login into your GPU-enabled VM    
* Creating a shared file space  
* Submit lightweight job to enable shared file space  
* Submit sharpen job to pull and deploy sharpen image 
* Access output  
* Clean up  

# Create and publish a docker image to execute a bash script.

If you wish to use the provided Docker image, you may skip this Section and jump to **Login into your GPU-enabled VM**.

## Install docker

First, you must install docker locally on your laptop: https://docs.docker.com/get-started/get-docker/.

Now create an account with docker so you can publish your own images.

## Create your image

Firstly, create a folder to hold the files that are required by your docker.  For this exercise, this must include the 6 source files, 2 header files, the makefile, the input file `fuzzy.pgm`, and the `myscript.sh` file. 

NB all these files must not be in DOS format.

Then create a docker file in this folder, named `Dockerfile` (no extension), and copy in the text below to build your container image for the sharpen exercise.
```
FROM nvidia/cuda:11.8.0-devel-ubuntu22.04
# update and install
RUN apt-get update && apt-get install -y \
    build-essential valgrind \
    && rm -rf /var/lib/apt/lists/*
# container changes directory to its /app directory
WORKDIR /app
# Copy the current local directory contents into the container at /app
COPY . /app
# Compile the CUDA code when building the container
RUN make
# Command to run when the container is launched
CMD ["./myscript.sh"]

```

where

* `FROM` employs an existing docker container from nvidia.  This one is larger than other images as it includes compilers and libraries to build executables. Compilation _could_ be done in the VM; however, building within the container avoids any probable mismatches between the container environment and the VM environment.

* The first `RUN` command ensures the container is up-to-date and includes valgrind for debugging.

* The `WORKDIR` command creates a working directory within the container (namely `/app`) and changes directory to `/app`.

* The `COPY` command copies all files and directories from the current directory on your host machine (where the Docker build is executed) into the `/app` directory inside the Docker container. This should include the sharpen source code, Makefile, and any other necessary files.

* The `RUN` command executes the `make` command when building the container, which uses your Makefile to compile the code and the resultant executable is placed in the `/app` directory.

* The `CMD` command specifies the command to run.  It can only be one command.  Here, this one command is your own script which itself can include multiple commands.  The script cannot be in DOS format. 

For this example, myscript.sh contains
```
#!/bin/bash
# all these commands run in the /app directory of the image.

# stage files from PV to the image
# mv /mnt/ceph/* .

# make the executable
# make clean;make

# default stack size too small, so this 8 MB is here doubled
ulimit -s 16384

# Run the executable
./sharpen

# move the output file, sharpened.pgm, to the PV
mv sharpened.pgm /mnt/ceph/.

```
which runs the executable, then moves the output file to the PV.  For this exercise, it was found the default 8MB stack size had to be doubled. The script can also be used to stage data to the image and/or `make` the binary before executing the binary. Make sure to set the permissions on the script to be executable.

## Build the Docker image

Navigate to the directory containing your Dockerfile and run the following command, which builds the Docker image and tags it as my-sharpen-app:
```
docker build -t my-sharpen-app .
```

The docker daemon needs to be running. On MacOS the easiest way to ensure that is to start the docker desktop app. 

## Publish your docker image.

Publishing your Docker image involves pushing it to a container registry.  For this example, we shall use the Docker Hub.  To create your own Docker Hub account, visit: https://app.docker.com/signup

Firstly, update your tag with your repository name, remembering to replace `gavinjpringle` with your own dockerhub username.
```
docker tag my-sharpen-app gavinjpringle/my-sharpen-app:latest
```

Secondly use the docker login command to log in to your Docker Hub account, where you will be prompted to enter your Docker Hub username and password.
```
docker login
```

Thirdly, use the docker `push` command to upload your image to the specified repository on Docker Hub, remembering to replace `gavinjpringle` with your own docker hub username.
```
docker push gavinjpringle/my-sharpen-app:latest
```
This command reports something like `The push refers to repository [docker.io/gavinjpringle/my-sharpen-app]`. Note the name of the repository as you will need this later.

Finally, verify that your image has been successfully pushed by browsing your Docker Hub repository page.



# Login into your GPU-enabled VM  

Using ssh from a terminal on your laptop:
```
ssh -J <username>@eidf-gateway.epcc.ed.ac.uk <username>@<VM-IP>
```
e.g.
```
ssh -J gp-eidfstaff@eidf-gateway.epcc.ed.ac.uk gp-eidfstaff@10.24.5.32
```

Now attend to any ubuntu maintenance as required, e.g. update, upgrade, but remember to prepend `apt-get` with `sudo`, e.g.,
```
sudo apt-get update
```
Note your the name of your project-namespace, as you will need it later.

# Creating a shared file space 

Our VM and our image do not, by default, share file space; however, we would like to retrieve any output, at the very least.

This shared file space is known as a Kubernetes' Persistent Volume (PV), which is a storage resource in the cluster that provides storage to Kubernetes "pods", where a pod is a set of one or more docker containers (and their storage volumes) that share resources.

To create a PV, we need to make a Persistent Volume Claim (PVC), which specifies the size and access modes (e.g., read/write) needed. NB This storage persists even after the pod has completed.

## Create a PV via a PVC

A PVC must be submitted to Kubernetes to request the shared storage resources.

Copy the following example PVC into a YAML file named, say, `pvc-spec.yml`, remembering to update your username.  This will create a PV named `sharpen-pvc-<your username>`

```
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
 name: sharpen-pvc-<username>
spec:
 accessModes:
  - ReadWriteMany
 resources:
  requests:
   storage: 2Gi
 storageClassName: csi-cephfs-sc
```
and now create the PV via the kubectl command:
```
kubectl -n <project-namespace> create pvc-spec.yml
```
for example
```
kubectl -n eidf114ns create -f pvc-spec.yml
```
The PV can be verified or deleted using
```
kubectl -n <project-namespace> get pvc sharpen-pvc-<username>
kubectl -n <project-namespace> delete pvc sharpen-pvc-<username>
```
NB all files in the same project namespace are shared with all its members: please avoid deleting anything you have not created.

# Create a yaml file to pull and deploy your image  

We now create a Kubernetes deployment YAML file. For those with HPC experience, this is akin to creating a batch job script.  This YAML file is called the "pod template".

Create a YAML file, say sharpen.yml, containing the following text, taking care to ensure both your project-namespace and your PV name is updated.  

If you have created your own docker image, replace the image name `docker.io/gavinjpringle/my-sharpen-app` with the name of the repository reported by the `docker push` command.

```
apiVersion: batch/v1
kind: Job
metadata:
  generateName: sharpen-job-
  labels:
    kueue.x-k8s.io/queue-name:  <project-namespace>-user-queue
spec:
  completions: 1
  backoffLimit: 1
  ttlSecondsAfterFinished: 1800
  template:
   metadata:
     name: my-sharpen
   spec:
     containers:
     - name: my-sharpen-app
       image: docker.io/gavinjpringle/my-sharpen-app
       resources:
         requests:
           cpu: 2
           memory: '1Gi'
         limits:
           cpu: 2
           memory: '4Gi'
       volumeMounts:
         - mountPath: /mnt/ceph
           name: volume
     restartPolicy: Never
     volumes:
       - name: volume
         persistentVolumeClaim:
           claimName: sharpen-pvc-<username>

```

## Deploy image. 

In this example, this will run ./myscript.sh, as set in our docker file via its CMD instruction.
```
kubectl -n <project-namespace> create -f sharpen.yml
```
Display your jobs and take note of their given job ids, listed under the NAME heading: 
```
kubectl -n <project-namespace> get jobs
```
You may inspect your job further using the following command, remembering to update both the project-namespace and the job id.
```
kubectl -n <project-namespace> describe job sharpen-job-<id>
```
You may delete your job with 
```
kubectl -n <project-namespace> delete job sharpen-job-<id>
```

## Alias `mykubectl`

Repeatedly typing using your project-namespace can be avoided if you set-up an alias:
```
alias mykubectl='kubectl -n project-namespace'
```
then calling kubectl becomes shorter, e.g., `mykubectl create -f sharpen.yml`

# Retrieve results from your PV

To access the output file from this sharpen example, copy the sharpened.pgm file from the PV to your VM.  

NB the user must have a pod running at the time to make the PV accessible from the VM.  This might be the pod with the sharpen image, as our example ensures it runs for 1800 seconds after the sharpen executable has completed.

To display your running pods and their given names: 
```
kubectl -n <project-namespace> get pods
```
If your sharpen image pod is still running, then you may now check what files are available in the PVC, remember to update their given names.
```
kubectl -n <project-namespace> exec sharpen-job-<id1>-<id2> -- ls /mnt/ceph
```
To retrieve the sharpened.pgm output file from the PV, use the following command:
```
kubectl -n <project-namespace> cp sharpen-job-<id1>-<id2>:/mnt/ceph/sharpened.pgm sharpened.pgm
```
If your sharpen image pod has completed, you must submit another pod using a so-called "lightweight pod".

## Submit a lightweight pod to access the PV

Create a pod description YAML file for a lightweight job. 

NB below, remember to change both the project-namespace, your PVC name, and the pod's job id.

Copy the following script into a file named `lightweight-job.yml`:
```
apiVersion: batch/v1
kind: Job
metadata:
  generateName: lightweight-job-
  labels:
    kueue.x-k8s.io/queue-name: <project-namespace>-user-queue
spec:
  completions: 1
  backoffLimit: 1
  ttlSecondsAfterFinished: 1800
  template:
    metadata:
      name: lightweight-pod
    spec:
      containers:
      - name: data-loader
        image: busybox
        args: ["sleep", "infinity"]
        resources:
          requests:
            cpu: 1
            memory: '1Gi'
          limits:
            cpu: 1
            memory: '1Gi'
        volumeMounts:
          - mountPath: /mnt/ceph
            name: volume
      restartPolicy: Never
      volumes:
        - name: volume
          persistentVolumeClaim:
            claimName: sharpen-pvc-<username>


```
Submit this lightweight job: 
```
kubectl -n <project-namespace> create -f lightweight-job.yml
```
You may check what files are available in the PVC:
```
kubectl -n <project-namespace> exec lightweight-job-<id> -- ls /mnt/ceph
```
To retrieve the sharpened.pgm file from the PV:
```
kubectl -n <project-namespace> cp sharpen-job-<id>:/mnt/ceph/sharpened.pgm sharpened.pgm
```
You can safely ignore the resultant output: `tar: removing leading '/' from member names`.

You can then view the sharpened.pgm by first running the following command on your laptop:
```
scp -J <username>@eidf-gateway.epcc.ed.ac.uk <username>@<VM-IP>:sharpened.pgm .
```

Back on the EIDF GPU Service, remember to delete the lightweight job:
```
kubectl -n <project-namespace> delete job lightweight-job-<id>
```

# Clean up the PV and any stale containers     

```
kubectl -n <project-namespace> delete pvc sharpen-pvc-<username>
kubectl -n <project-namespace> delete job sharpen-pvc-job-<id>
```
NB `delete job` will delete all its associated pods and their associated containers.

***

# For Course Coordinators

This section describes notes on the process of porting the sharpen exercise from the Cirrus GPUs to EIDF GPUs.

## EIDF Accounts creation

When creating accounts for this exercise, please request a single GPU-enabled VM, where all users (students and the course admin) will all have accounts; however, only the course admins should have sudo access.  

The project PI or manager should install both kubeconfig and kubectl onto the VM via the EIDF Portal.

All users within the same project necessarily share the same project-namespace, as such all its pods and PVs have "linux group permissions".  Thus, users must not
* use -A as a kubectl flag as this refers to very pod in the project-namespace
* forget their username in the PVC name field (required to differentiate PVs)
* delete anything they did not create.

## Choosing the starting image

The current image provided was build from `nvidia/cuda:11.8.0-devel-ubuntu22.04`, as this is one of the two most commonly used base images on the service. The other, a 'cuda12' version, is now deprecated.  

NB Nvidia has its own image library outside of the docker library, namely `https://catalog.ngc.nvidia.com/orgs/nvidia/containers/nvhpc/tags` and, at the time of writing, this provides a more up-to-date devel image `nvcr.io/nvidia/nvhpc:25.1-devel-cuda12.6-ubuntu22.04`; however, this is more than twice the size and, as such, takes a long time to push/pull.

## Default GPU node.

The default GPU node is shared use, so performance will vary.  The student can specify specific exclusive-use GPU from this list
* nvidia.com/gpu.product: 'NVIDIA-A100-SXM4-80GB'
* nvidia.com/gpu.product: 'NVIDIA-A100-SXM4-40GB'
* nvidia.com/gpu.product: 'NVIDIA-A100-SXM4-40GB-MIG-3g.20gb'
* nvidia.com/gpu.product: 'NVIDIA-A100-SXM4-40GB-MIG-1g.5gb'
* nvidia.com/gpu.product: 'NVIDIA-H100-80GB-HBM3'

Simply add the key `nodeSelector` at the bottom of the job submission yaml file, indented to the `restartPolicy` key, e.g.:
```
      nodeSelector:
        nvidia.com/gpu.product: NVIDIA-A100-SXM4-80GB
```

## Alias `mykubectl`

Repeatedly typing `-n project-namespace` is a pain, but the workaround currently suggested by the user guide is fiddly and involves sudo editing the kubernetes/config file. As such, we suggest students use an alias: 
```
alias mykubectl='kubectl -n project-namespace'
```
then calling kubectl becomes shorter, e.g., `mykubectl create -f sharpen.yml`.

## Downloading images

Each job has to download the image before running it, which can take 10 minutes or more; however, the image is then cached locally on that particular GPU node, thereby speeding up execution time.

## Moving large datafiles to/from the PV

In the example above, the data is retrieved from the PV using `kubectl cp`. NB this command can only move one file at a time, so consider using tar.  Further, users should employ rsync when moving large datafiles.

## Rapid edit/compile/test cycle

The workflow above is clunky to resubmit each time to compile and run when performing a rapid edit/compile cycle.  As such, first create a new image which permits ssh access, then change myscript.sh and use a `sleep` command.  This will keep the container running and then you can use another terminal to ssh into the container and then edit/compile on the command line.  Note, containers persist until CMD returns or the associated wall clock is reached (5 days default).  NB enabling ssh access comes with its own security issues and is not recommended.

## Staging data to the PV

If the image is not ssh-enabled, then files can be staged to the PV before running the image; however, there must a pod running to make the PV caccessible. Such a pod typically runs a light-weight job, as detailed above. Once this extra pod is running, the students who wish to edit the source code, remake the executable, update myscript.sh, change the input file, etc., can then copy (`kubectl cp`) the relevant file to the PV. NB the kubectl cp command can only move one file at a time; workaround: tar. The lightweight job can persist until the PV is no longer required, although the lightweight job will be automatically killed after 5 days.

The steps are
* Create a PV
* Submit lightweight job with PV-mounted pod
* Update then stage files to PV
* Submit job image 
* Copy output files from PV
* Cleanup

### Update myscript.sh

Before staging your files to the PVC, remember to update the myscript.sh script. NB this file must not be in DOS format. The default (below) will only run the sharpen executable, which required the stack to be doubled: 

```
#!/bin/bash
# all these commands run in the /app directory of the image.

# stage files from PV to the image
# mv /mnt/ceph/* .

# make the executable
# make clean;make

# default stack size too small, so this 8 MB is here doubled
ulimit -s 16384

# Run the executable
./sharpen

# move the output file, sharpened.pgm, to the PV
mv sharpened.pgm /mnt/ceph/.


```
## Segmentation Violation

Some students may try to run on their laptops and may run out of memory: `segmentation violation`.  To avoid this, increase the stack from 8MB to 16MB: `ulimit -s 16384`.

CUDA code requires static memory allocation which, in turn, requires a modest amount of stack space.  Often, stack is small (8MB), as threads require their own stack; however, HPC often forces single thread execution.

