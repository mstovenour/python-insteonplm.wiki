The instructions here assume you are interested in development with the insteonplm module.  You will probably want to clone the repository in GitHub before cloing your repository.  The instructions below clone the main repository but you should replace the URL with your repository URL in GitHub.  There are a lot of ways to setup the environment including Docker containers; what's below is very basic and tested on a recent Debian distribution.

#Install and Setup git

There are many great tutorials on [configuring git](http://lmgtfy.com/?q=git+configuration)

#Fork the github repository

    cd ~
    git clone https://github.com/nugget/python-insteonplm.git python-insteonplm.git

#Create Python Virtual environment

    cd ~
    mkdir insteonplm
    cd insteonplm
    python3 -m venv .
    source bin/activate
    python3 -m pip install wheel

#Install the insteonplm package in the virtual environment

    cd ~/insteonplm
    source bin/activate
    cd ~/python-insteonplm.git
    pip install -e .

See [Getting Started](Getting-Started) for how to use the insteonplm interactive mode