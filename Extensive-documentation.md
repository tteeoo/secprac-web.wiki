# Prerequisites

### The server

First off, you will need a Linux computer to act as the server.

It could be running any Linux distribution, though this guide will show setup with Ubuntu; a few commands may differ if you are running something else, and those will be addressed.

This computer must be accessible via the network from the competitors computers.

### Installing the necessary software

On the server you will need some additional software installed to run `secprac`; namely `docker`, `git`, and `python3`.

The easiest way to install these is through your distribution's package manager.

For example, on a distribution that uses the `apt` package manager (Ubuntu, Debian, etc.) the command to install them would be:

```
sudo apt install git docker python3
```

If you are using a different distribution, you should see which package manager you have to install these programs.

# Setting up secprac

### Downloading the secprac server

Now you will need to download secprac.

To do this we will you one of the programs that we installed earlier: `git`.

Run the following command:

```
git clone https://github.com/blueberry-jam/secprac-web
```

If you look with `ls` you should see a new directory `secprac-web`.

Move into that directory with:

```
cd secprac-web
```

### Getting vulnerability scripts