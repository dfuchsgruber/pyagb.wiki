# Getting started with pymap
The core of your pymap project is the central project file. It stores a mapping from symbol to file path identifying and referencing all map files, map tileset files and external graphic resources (png files). The common suffix for project files is .pmp (pymap map project) but you can chose whatever file name you like. Each project file comes with a bunch of other files necessary to keep the project intact. We will come to those later on. First let's create the project file itself.

## Creating a project
1. Launch a python3 shell. Import the project module of pymap:

`from pymap import project`

2. Create a new project and save it to your desired path, e.g. e.g. _/my/path/file.pmp_, using this code:

`project.create_project('/my/path/file.pmp')

3. You should get confirmation that the project itself, a constants file, a configuration file and an overworld image association file have been created. You should find all those files where you specified the project to be.