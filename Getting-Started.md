This page will guide you through the process of setting up the Mercury2 Hardware Manager and User Interface. The following guides are written assuming that you're using a Debian or Ubuntu host. Other platforms may be used, but these instructions may require modification to work.
      
# Setting Up The Hardware Manager
First we will install the Mercury2 Hardware Manager on a host that has direct access to your ground station's equipment. This will create a Mercury2 "substation". The Hardware Manager is responsible for interfacing with the ground station's hardware devices and managing access to the substation in coordination with the User Interface.

## Installation
To get started we will create a Python virtual environment for the hardware manager. Using a virtual environment will allow the Hardware Manager to run with an isolated version of Python. This will make managing dependencies much easier.

Install virtualenv.
```
sudo apt-get install python-pip
sudo pip install virtualenv
```

Create a user and group to run Mercury2 applications.
```
sudo groupadd mercury2
sudo useradd -g mercury2 mercury2
sudo usermod -a -G mercury2 $USER
```

You will need to `su` your own account in order for the group permissions to take effect.
```
su $USER
```

Create directories for the Hardware Manager.
```
sudo mkdir /var/mercury2
sudo chown mercury2:mercury2 -R /var/mercury2
sudo chmod 775 -R /var/mercury2
```

Create a Python virtual environment. We will need to use Python 2.7 to support the Twisted networking library.
```
cd /var/mercury2
mkdir envs && cd envs
virtualenv hwm
```

Activate your virtual environment. After running this command your shell prompt should have `(hwm)` before it. 
```
source hwm/bin/activate
```

Download the Hardware Manager source and switch to the `develop` branch.
```
mkdir hwm && cd hwm
git init
git remote add origin https://github.com/MichiganExplorationLab/Mercury2-HWM.git
git fetch origin
git checkout develop
```

Install the Hardware Manager and its dependencies.
```
python setup.py install
```

The Hardware Manager should now be installed at your ground station! As long as you're sourced into the virtual environment, you will be able to use the `mercury2` command to start the Hardware Manager. On first run, the default configuration files will be copied to your virtual environment.

## Configuration files



## Development mode
If you plan on developing for the Hardware Manager (thanks!) you may find it useful to install it in development mode. This will allow changes you make to the source to be picked up automatically.

```
python setup.py develop
```

### Running Unit Tests
The Mercury2 Hardware Manager is supported by a full test suite. To run all unit tests, make sure that the Hardware Manager is in development mode (see above) and run the following command in the `hwm` directory.

```
trial hwm
```

You can also run the unit tests for a specific package, for example:
```
trial hwm.hardware
```

It is good practice to run the full test suite after making a change to verify that there were no regressions. All pushed code changes must be backed by tests! See the [Twisted documentation](http://twistedmatrix.com/trac/wiki/TwistedTrial) for more about writing unit tests.
