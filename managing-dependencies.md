All dependencies of the code package a managed by the `bower.json`file.

As we want to be very picky in what is shipped by default in the `libraries` folder, we use [bower-installer](https://www.npmjs.com/package/bower-installer) an extension of [bower](http://bower.io/) to have as much control as possible.


## Setup

```
$ brew install node
$ npm install -g bower-installer
```


## Update Dependencies "libraries" Folder

```
$ cd projectfolder
$ bower-installer
```