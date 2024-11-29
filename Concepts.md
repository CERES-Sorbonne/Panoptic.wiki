# Project

Projects are in panoptic a way to store your work. You could for instance create different projects on a same corpus if you aim to make different annotations or import different data along the images, or even mix different image corpuses in the same project. 

For instance, it could be interesting to work on an historical photographs dataset to make annotations and explore the reccurent themes, but it could also be interesting to mix the same corpus with an internet scrapped corpus to see if some of these historical images can be found around websites and if yes in which context they appear.

## Data

When you create a project you must select a folder in which the project data will be stored. 
Each project stores its data separately in a sqlite database [(if you want to see the detailled schema)](https://github.com/CERES-Sorbonne/Panoptic/wiki/Concepts).

## Parameters

A project can be configured with parameters allowing to configure each plugin default values per project, but also for instance to store a copy of the images directly in the database, allowing easy share of the panoptic project by just sending a single file to someone.

# Images and Instances

One of the hardest concept to understand in panoptic in the difference between images and instances. 
To understand the necessity of such difference, we must consider the case of an image that was found on twitter, but posted by two different users, at different times, and with very different messages. It means that it's technically the same image, but since the contexts they appear in are so dissimilar, we might argue they are not semantically the same.
Which means that if we want to observe images in panoptic with their contexts stored in properties, a same image can appear multiple times in panoptic if it was found several times in the corpus with different properties. 

So long story short, an image is only the group of pixels, and an image instance is the occurence of this group of pixels in a specific context. Therefore an image can have several instances, but an instance can only be bound to one image only.

# Properties
## Types
## Tags
## Import
## Export
# Filters, Sorts, Groups
## Search
# Tabs
# Views
# Clusters
# Similarity
# Execute
# Plugins