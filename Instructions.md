# mAfrica OraQuick
This control application allows the observer to control the Android Tablet through the testing of the Android App. This page lists the various instructions to build and test the app before deploying a new release for testing. 

## Installation (Mac)
Install Node.js from https://nodejs.org/en/ and restart machine.
 
Using the Terminal.app, clone or download the repository from the master branch in Github Repo.

Type these Commands
* git clone https://github.com/sjg/mAfrica-oraquick.git
* cd mAfrica-oraquick
* npm i
* npm start

Electron Application should now be running and the server will output within the terminal 

## Run the Server Only
To run the server only for testing then run: 

`` node ora_quick.js ``

## Build and Sign App
Mac Application
* ``electron-packager . "OraQuick" --platform=darwin --arch=x64 --app-bundle-id="com.stevenjamesgray.oraquick" --app-version="1.0.0" --build-version="1.0.1" --overwrite --osx-sign ``

Windows Application
* ``electron-packager . "OraQuick" --arch=x64 --overwrite ``
* ``electron-packager . "OraQuick" --arch=x32 --overwrite ``

