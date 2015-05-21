# **Installation**

## **The SUPERSMART virtual research environment**

The SUPERSMART pipeline requires many different software and analysis tools, of which some of them are not trivial to install. Therefore, SUPERSMART and all its dependencies can be installed automatically as a virtual research environment, downloadable as a *virtual machine*. One can think of a virtual machine as a *guest* computer with its own operating system, which is running on and is accessible from your *host* computer. This ensures that SUPERSMART always runs under similar conditions, regardless of the operating system (e.g. Windows, Linux, MacOS) you are running the guest on.

To run SUPERSMART on its virtual machine, two prerequisites are necessary:
* **VirtualBox**, freely available at [www.virtualbox.com](www.virtualbox.com)
* **vagrant**, freely available at [www.vagrantup.com](www.vagrantup.com)

Once you have installed the newest versions of VirtualBox and Vagrant, you can proceed to install the ready-made virtual machine.


## **Installing and running the SUPERSMART virtual machine**

First of all, you will have to open a command-line window. This program to open is called *Command Prompt* or *PowerShell* on Windows and *Terminal* on Mac OS X. Linux users should be familiar with the command-line. We will now create a directory (folder) in which the virtual machine will be installed by typing the command:



```bash
mkdir my-supersmart
```

```
## mkdir: cannot create directory ‘my-supersmart’: File exists
```

which creates a directory named `my-supersmart`. The name of the directory does not matter, you can give it any name you want (Note that special characters and spaces in directory names can cause trouble, however). We will then change into the newly created directory:


```bash
cd my-supersmart
vagrant init Naturalis/supersmart
```

```
## `Vagrantfile` already exists in this directory. Remove it before
## running `vagrant init`.
```

and subsequently issue the command

which will place a file named `Vagrantfile`, into the directory. The `Vagrantfile` holds miscellaneous information about the virtual machine to be downloaded. We can check if the file is present by looking at the contents of our directory:


```bash
ls
```

```
## exemplars_examl.pl
## manual.md
## manual.Rmd
## my-supersmart
## test.md
## test.Rmd
```
(Note that in Window's Command Prompt, the command is `dir` instead of `ls`). Now we are ready to download and eventually install the virtual machine, which is accomplished by one single command:


```bash
vagrant up 
```

```
## Bringing machine 'default' up with 'virtualbox' provider...
## ==> default: Checking if box 'puppetlabs/ubuntu-14.04-64-puppet' is up to date...
## ==> default: VirtualBox VM is already running.
```

Depending on your internet connection, this might take a while since a file larger than 10 GB will be downloaded.

If the `vagrant up` command finished without errors, you are ready to log on to the virtual machine:
