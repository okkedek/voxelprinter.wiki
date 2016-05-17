#VoxelPrinter Demo
## Purpose
This project is meant as a demo application for review by potential clients.

## Description
VoxelPrinter is a small fun app that allows you to build a 3d model, just like a 3d printer would do it: voxel by voxel, layer by layer, with no possibility to go back and repair any errors. 

Please try it out and if you create something beautiful you may want to save a snapshot for others to admire:

http://146.185.151.18/

Or run it on your own server using docker:  
`sudo docker run -it -p 80:8000 --volume=/data/mongo-vp:/var/lib/mongodb ihelp/voxelprinter:master`

And browse to: [http://localhost/](http://localhost/)

## Technology
I used the following techniques to build this application:

* Bootstrap 3 responsive design
* AngularJS single page application: views, controllers, services, directives
* Symfony2 PHP backend
* PHP MVC architecture
* PHP multilayer architecture: presentation, domain model, persistance
* PHP DDD concepts: active domain model, repository pattern
* Doctrine ODM (object document mapper)
* MongoDB for storing _creation snapshots_
* Assetic asset management
* Twig templates
* Font Awesome vector icons
* Composer for PHP dependencies 
* PHPUnit tests
* Docker managed autodeployment via [Docker Cloud](https://cloud.docker.com/) and [Digital Ocean](https://www.digitalocean.com/).
* External [stlviewer](http://www.viewstl.com/)


## Code review
If you wish to review the code for this project you can
clone the repository:  
`git clone git://github.com/okkedek/voxelprinter.git`

or browse it here:  
https://github.com/okkedek/voxelprinter


An automated code review can be found here:  
https://scrutinizer-ci.com/g/okkedek/voxelprinter/