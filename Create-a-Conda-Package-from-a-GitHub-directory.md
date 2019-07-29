A Conda package is a software package uploaded onto Anaconda Cloud. It is readily for the Conda users to download and install via a simple `conda install` command. In this tutorial, we assume you have written a python package and uploaded it onto Github. Following the below instructions, you can create a Conda package and upload it to Anaconda Cloud. We will use the package TreeShrink as an example.

### Install Anaconda
First, you need to [download Anaconda](https://www.anaconda.com/distribution/#download-section) and follow the instructions to install it.

### Create a local directory for your package
On your local machine, create a directory for your package

`mkdir treeshrink`

Change to the created directory. Now you need to create 3 files for your package: meta.yaml, build.sh, and bld.bat. 

### Create meta.yaml 
The file meta.yaml contains the meta data of your package. As an example, the meta.yaml for the package TreeShrink is as follow:

> package:
>>  name: treeshrink

>>  version: 1.3.1

> source:
>>  git_rev: master

>>  git_url: https://github.com/uym2/TreeShrink.git

> requirements:
>> host:
>>>    - python
>>>    - setuptools

>> run:
>>>    - python

> test:
>> imports:
>>>    - treeshrink

> about:
>>  home: https://github.com/uym2/TreeShrink

>>  license: GNU GENERAL PUBLIC LICENSE

>>  license_file: LICENSE

### Create build.sh and bld.bat

### Build, install, and upload the package
### Convert the packages to other platforms
### Locate the uploaded packages
https://anaconda.org/uym2/treeshrink