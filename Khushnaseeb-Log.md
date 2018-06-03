On Fridays, please devote at least a half hour to reflect on the work you've done over the previous week. Please use this format:

## Week-1
### Monday, May 21, 2018
* Took a Reprozip overview and tried unnpacking the digits-sklearn-opencv example on the local machine from the reprozip-examples repository.
* Went through Reprozip developer doc and tried to understand how to write an unpacker. Reported a broken link in the documentation on the Dynamic discovery of Services and Plugins.

### Tuesday, May 22, 2018
* Went through the following links and videos to understand Containers and Docker
  - https://jvns.ca/blog/2016/10/10/what-even-is-a-container/ 
  - https://www.youtube.com/watch?v=EnJ7qX9fkcU

### Wednesday, May 23, 2018
* Jumpstarted with the official Docker documentation to get hands-on on Docker.
* Learned to how to create images and containers, run a container and publishing an image to Docker Hub.
* Created services using docker-compose and scaled the application using it.
* Learned how to put placement constraints and attach volumes so as to persist data even when the container is destroyed
* Learned what a swarm is, how nodes in swarms can be managers or workers, created a swarm, and deployed an application on it
* Created and configure a Stack(a group of interrelated services) using Docker compose and added services to it

### Friday, May 25, 2018
* Tried to get a basic understanding of Singularity via following videos:
  - https://www.youtube.com/watch?v=DA87Ba2dpNM
* Tried to understand the key differences between Singularity and Docker and why the former is a good choice for HPC. Related links:
  - https://www.reddit.com/r/docker/comments/7y2yp2/why_is_singularity_used_as_opposed_to_docker_in/
  - http://geekyap.blogspot.com/2016/11/docker-vs-singularity-vs-shifter-in-hpc.html 
* Went through Singularity official documentation to try out some examples.

## Week-2
### Tuesday, May 22, 2018
* Jump started with Singularity official documentation to try out the following
  - building a singularity container image fro docker, shub, and directory
  - building a writable image
  - Understanding and writing a singularity recipe file
  - Understanding the singularity workflow and building apps
  - creating and running singularity services/instances

### Wednesday, May 23, 2018
* Making persistent singularity overlays and learning how to bind mounts and paths to enable read and write files on the host system from within the container.
* learned how to make singularity apps and how they share environment variables
* understanding singularity's environment variables 
* had a discussion to come with a design to leverage singularity for reprozip:
  -- reproducing singularity image directory from reperozip by adding additional singularity files 
  --- using app structure in singularity  for replicating runs in reprozip








