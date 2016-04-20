Welcome to the xrt-pollycapillary wiki!
* [Installation](#installation)
* [Usage](#user-guidance)

### Installation

Currently the easiest way to get this module running is using the [git command line interface](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). To get just the snapshot of the latest version (without git history):

    git clone --recursive --depth=1 https://github.com/PanTomaszRoszczynialski/xrt-pollycapillary.git

If You get a SSL authentication error (which is probable), easiest way around it is to turn it off:

    git config --global http.sslVerify false

If You have SSH authentication configured with github, this should work straight away:

    git clone --recursive --depth=1 git@github.com:PanTomaszRoszczynialski/xrt-pollycapillary.git

After that, `cd xrt-pollycapillary` should take You into the working directory, where `python main.py` will run ray-traycing for currently prepared configuration.

***
### User guidance

Throughout this wiki it is assumed that You are in the project directory, where _main.py_ file is located. 

Currently available pages:

* **[[Lens simulations | Simulations]]**
* **[[Lens containers | Lens]]**
* **[[Distribution of capillaries in the XZ plane at the lens entrance| Entrance-Structure]]**

Most examples are in the IPython format: `In [xx]: output = some_command(arguments)`. All of those commands should work inside a python script as well.