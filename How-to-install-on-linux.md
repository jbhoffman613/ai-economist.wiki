I am running this package in python 3.11 on a Linux server. When installing on Poseidon, it errored out and this seems to be the fix. Run the following three commands in this order to `pip` install the package:
1. `$ pip install "cython<3.0.0" wheel`
1. `$ pip install "pyyaml==5.4.1" --no-build-isolation`
1. `sudo apt install libjpeg-dev zlib1g-dev` This is needed for pillow 
1. [Follow the instructions here to install Pillow](https://pillow.readthedocs.io/en/latest/installation.html)
1. `pip install --no-binary pyzmq pyzmq`
1. `$ pip install -e .`

Additionally, I also installed the following packages. I am not sure if they are needed, but I did install them. If the above fails, you may also want to run the following two commands:
1. `sudo apt-get install python3-distutils`
1. `python3 -m pip install setuptools==59.5.0`
