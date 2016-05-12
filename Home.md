# VoxelPrinter Demo

## Purpose
This project is meant as a demo application for review by potential clients.

## Description
VoxelPrinter is a small fun app that allows you to build a 3d model, just like a 3d printer would do it: voxel by voxel, layer by layer, with no possibility to go back and repair any errors. 

Try it out and if you create something beautiful save a snapshot for other to admire.

The app can be tested here (a little slow because of free hosting):

http://voxelprinter-654e5030-1.b2da4299.cont.dockerapp.io/

## Technology
* Bootstrap 3 based responsive design
* AngularJS single page application
* Symfony2 PHP backend
* Doctrine ODM (object document mapper)
* MongoDB for storing _creation snapshots_
* Docker based autodeploys via Dockercloud and Digitalocean.
* External stlviewer 