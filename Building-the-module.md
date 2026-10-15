The rmw_desert module is publicly available in its github repository, and if no binary packages are provided for your system you may want to run this procedure. To install it in your Robot Operating System you need to build the source code with a specific package manager and then load it while running client applications.

## Colcon packages

The middleware must be compiled using colcon, a command line tool which improves the workflow of building, testing and using multiple software packages. It automates the set-up procedure of external modules and you can install it from the official apt repositories.

```console
sudo apt install python3-colcon-common-extensions
```

## Create a workspace

A ROS workspace is a directory with a particular structure. Commonly there is a `src` subdirectory. Inside that subdirectory is where the source code of ROS packages will be located. Typically the directory starts otherwise empty.

First, create the directory `ros2_desert_ws` to contain our workspace.

```console
mkdir -p ./ros2_desert_ws/src
cd ./ros2_desert_ws
```

Now the workspace contains a single empty directory `src`.

## Get the source code

Move to the `src` folder and download the source code by executing the following commands.

```console
cd src
git clone https://github.com/signetlabdei/rmw_desert.git
```

Checkout to the branch corresponding to your ROS distro. After that return to the root of the workspace and then invoke colcon in this way.

```console
cd ..
colcon build --symlink-install
```
At this point you should see the `build` directory containing the shared library of the ROS Middleware for DESERT, ready to be loaded in any robot application.

## Enable the module

The shared library is built, but the system does not know where it is located. In order to make it available in the current shell session you have to locate the file named `setup.bash` in the `install` folder and source it.

```console
cd install
source setup.bash
```

Once you close the terminal this operation has to be repeated, otherwise you have to add this last command with the absolute path of the file to your bashrc.
