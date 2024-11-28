# Installation

Installation details are already all in the [Readme](https://github.com/CERES-Sorbonne/Panoptic/blob/main/README.md)

Feel free to create an Issue if you're having trouble installing or launching panoptic. 

> Note that installing panoptic on it's own will require only a few Mo but adding the deep learning dependancies and the models will make it up to 1Go. 

# Storage

## Panoptic Data

Panoptic works only locally and does *not* modify, move nor delete your images. It only keep a reference to the images and store them in an sqlite database for each project stored in the folder you selected when creating the project in the UI. 

## Additional Plugin Data 

Plugins you install can also store data on their own and we (the panoptic dev team) cannot control directly what they data will be save and where, but the recommanded way is to store each plugin data under <your_project_dir>/plugin_data/<plugin_name>


