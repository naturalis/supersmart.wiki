### By topic
**[smrt](#smrt)**   
**[VirtualBox](#virtualbox)**   
**[Vagrant](#vagrant)**   
**[Miscellaneous](#miscellaneous)**

# `smrt`

##### How do the command line arguments work, I see short and long ones?

Whenever you come across mention of either short or long form command line arguments, here's how they work:

- If the short argument takes a value, then the argument and the value are separated by a space. The argument is prefixed by a single '-'. Example:
 
    `smrt bbreroot -g Peperomia`

- If the long argument takes a value, then the argument and the value are separated by an '=' sign. The argument is prefixed by two '--'. Equivalent to the short form example:
 
    `smrt bbreroot --outgroup=Peperomia`

This is a more or less standard convention for UNIX-like command line programs.

##### How do I avoid having to edit the config file?

There are good reasons why you might not want to edit the configuration file. For example, you may want to run multiple analyses at the same time, with different settings. Or, you are using some kind of multi-user install
of SUPERSMART, and so on. You can override any variable in the configuration file by setting an environment variable with the same name as the variable in the configuration file, prefixed with `SUPERSMART_`. For example, to override which aligner you use (i.e. the variable `MSA_TOOL`) you would add something like this to your environment:

    export SUPERSMART_MSA_TOOL=muscle

<!--
##### What is `Error in tempfile() using template /tmp/XXXXXXXXXX`?

I get the following error:

    Error in tempfile() using template /tmp/XXXXXXXXXX: Have exceeded the maximum number of attempts (1000) to open temp file/dir at /vagrant/supersmart/lib/Bio/SUPERSMART/App/smrt/Command/Consense.pm line 66.

This happens sometimes when a previous process didn't clean up the temporary files it created. Until we have
developed a more elegant way to manage this it is perfectly safe and effective to do:

    rm -rf /tmp/*
-->

## Taxize

##### Running `smrt taxize`, I get the warning `WARN: found more than one taxon for name XXX`

In some cases, the same name occurs multiple times in the NCBI taxonomy database. For instance the taxon name *Eleutherodactylus*, both used for the nested genus ([8380](http://www.ncbi.nlm.nih.gov/taxonomy/8380)) and subgenus ([228650](http://www.ncbi.nlm.nih.gov/taxonomy/228650)). In addition, there are cases of true homonyms, such as the plant genus [Aotus](http://www.ncbi.nlm.nih.gov/taxonomy/114498) and the animal genus [Aotus](http://www.ncbi.nlm.nih.gov/taxonomy/9504). If such a name is input to `smrt taxize`, SUPERSMART does not know which one to choose from the database. Most of the time this will have no effect, since these are nested higher-level taxa (e.g. a genus and a subgenus). However, we have in the past encountered duplicate species names in different domains. It is therefore useful to check the taxa file produced by `smrt taxize` (by default `species.tsv`) if the entry found is correct.

##### I get connection errors when I run `smrt taxize`. What now?

The `smrt taxize` command connects to a remote web service called [TaxoSaurus](http://taxosaurus.org/), which performs taxonomic name resolution. Occasionally this service throws an error, which looks something like this:

    ERROR: http://taxosaurus.org/submit?query=Acanthocereus_pentagonus%20 - 500 Can't connect to taxosaurus.org:80 (timeout)
    WARN: couldn't resolve name Acanthocereus_pentagonus

Unfortunately, there is very little we can do about that on our end other than re-run `smrt taxize`. Luckily the command runs fairly quickly. _If this happens for every single name your are attempting to resolve there must be something more serious going on: probably a bad network configuration on your VM or your host._

## smrt-utils prunetree

##### Prune command utility is not working when pruning specific species.

This error is correlated to the previous one.

Although you might be able to prune a whole genus e.g. 
`smrt-utils prunetree -t final.nex -g Acanthocereus`    
when it comes to species level e.g. 
`smrt-utils prunetree -t final.nex -g Acanthocereus_pentagonus` you will get the same error as before :

`ERROR: http://taxosaurus.org/submit?query=Acanthocereus_pentagonus%20 - 500 Can't connect to taxosaurus.org:80 (timeout)`.

You will also notice that you are unable to connect to www.taxosaurus.org. 
What you can do is to check regularly the connection to this site. As soon as the connection is restored you will be 
able to use this command again. Fortunately this issue may last only a few days and is quite rare to happen.


## Align

##### I am getting "out of memory" errors during `smrt align`. What do I do?

These errors happen under the following combination of conditions: 
- you are mining data that results in large candidate alignments because you are studying a a taxonomic group that has high sequence coverage;
- you are using "mafft" as the multiple sequence alignment program;
- you haven't assigned more RAM to your VM; 

Assigning more resources to the VM is discussed in the section on [VirtualBox](#virtualbox). In addition, you might consider updating your configuration (`smrt-config`) to use a less memory-intensive alignment program, such as "muscle". 

<!--

##### How can I keep the explosion of alignment files in my working directory more organized?

The `smrt align` step takes as an optional, additional argument (-d or --dirname) a directory name inside your working directory where alignments will be written. This directory will be created if it doesn't exist yet.

-->

## BBcalibrate

##### What does `TreePL failed, reconsider your calibration points.` mean?

The program that we use for tree calibration, [treePL](https://github.com/blackrim/treePL), is quite sensitive to the combinations of calibration points (i.e. fossils) that you feed into it: under some hard to predict circumstances the optimizer fails to arrive at good starting values after ten attempts. In these cases, some other combination of calibration points (e.g. fewer) is likely to work. Try removing some points from the fossil table and re-run `smrt bbcalibrate`.

## Cladegraft

##### I get a fatal error: `Something goes wrong here: MRCA of exemplar species [...] in backbone is the backbone root!`

We have observed this error in the following case: a list of taxa - instead of a single root taxon - was specified at the start of the pipeline, and each taxon in that list belonged to its own genus (either because they were selected as such, or they were monotypic). These conditions defeat the two-step approach for tree inference using a backbone of exemplars on which genus-level clades are expanded further in the second step, because now the backbone and the single clade that the algorithm selects for expansion span the same taxa. It is not obvious what the pipeline is supposed to do in this case. If you encounter this situation as a user you have two options: either you prefer the backbone, which is calibrated using treePL but inferred using a less sophisticated algorithm, or the result for the single clade, which is inferred using *BEAST and scaled to the same depth as the backbone, but not calibrated. The former result, the backbone, is by default the file `consensus.nex`, the latter result is the file `clade0/clade0-consensus.dnd`.

# VirtualBox

##### My VM doesn't boot. What do I do?

The symptoms of this issue are as follows:

- You are on a recent Windows, such as 8, or on [Ubuntu](https://github.com/naturalis/supersmart/issues/109)
- `vagrant up` appears to work but SSH timeouts (or "connection reset by peer") occur
- Booting the VM by clicking the 'Start' button in VirtualBox ends in a blank screen with an inactive cursor (`_`), possibly after clicking through a menu to select between 'Ubuntu' and 'Ubuntu advanced options'
- **Importantly**: under VirtualBox when you click on the settings for the VM > 'General' > 'Basic' the only options for guest operating systems are 32bit.

What is happening is a combination of two things, the second of which is optional:

- Virtualization is disabled in your BIOS. You need to restart your computer, click F10 to get in the BIOS and make sure `Virtualization technology` is `enabled`.
- Possibly, if on Windows, the OS is using virtualization for its own ends using `Hyper-V`. This is a Windows Feature that you need to turn off in the control panel. If `Hyper-V` is not shown as a Windows Feature you can ignore this.

Once these changes are made you then need to make sure that VirtualBox has the VM set as *Ubuntu (64 bit)*, under 'Setting' > 'General' > 'Basic'.

##### How do I increase resources (RAM, CPU) for my virtual machine?

To change resources for your VM it has to be _powered off_. When you are ready to do so, issue `vagrant halt` on the host. Then, open VirtualBox, and click on the icon for the SUPERSMART VM (which is called something like 'supersmart-vagrant_default_xyz'). Click the 'Settings' button at the top of the window. A popup window will open. Select the 'System' tab. Under 'Motherboard', move the slider to assign more RAM. You probably want to stay in the green zone, i.e. don't assign so much RAM that your host computer starts struggling. Under 'Processor', move the slider to assign more CPUs, if you have them. Click 'OK' to close the popup, and restart the VM with `vagrant up`.

When you are logged back in on the VM (i.e. `vagrant ssh`), launch the SUPERSMART configuration with `smrt-config`. Move the cursor down to the line that says `NODES=4` and change the value to match the number of processors you assigned in VirtualBox. To exit the configuration utility, click `ctrl+x`, then `Y`, then just hit enter to save the config file.

##### I have an issue with VirtualBox, what do I do?

VirtualBox is a very complex and rapidly evolving product developed by the Oracle corporation. We unfortunately don't have the resources to address all the issues you might encounter with it. The following resources might be of use to you:

- The VirtualBox [user manual](https://www.virtualbox.org/manual/UserManual.html), especially the [troubleshooting and FAQ section](https://www.virtualbox.org/manual/ch12.html)
- VirtualBox [HOWTos and tutorials](https://www.virtualbox.org/wiki/User_HOWTOS)
- The community [forums](http://forums.virtualbox.org/)
- The user [mailing list](https://lists.sourceforge.net/lists/listinfo/vbox-users-community) 
- The VirtualBox [issue tracker](https://www.virtualbox.org/wiki/Bugtracker)
- The IRC channel `#box` on Freenode. IRC provides a real-time chat environment for getting help. Note that the quality and availability of assistance depends largely on the time of day and who is currently active in the channel.

# Vagrant

##### How can I exchange data between the SUPERSMART environment running on the virtual machine and my computer? 

To exchange data between the virtual machine and your host computer (e.g. to upload data or to retrieve your analysis results), all you have to do is to copy files to or from the `/vagrant/` directory on the virtual machine. All files present in this directory are accessible on your host computer in the directory in which you issued the commands `vagrant init` and `vagrant up` to start the virtual machine. Example: If you want to copy a file myfossils.tsv to the virtual machine - which was created in the directory `~/my-supersmart/` - place the file in that directory, as `~/my-supersmart/myfossils.tsv`. Logging onto the virtual machine (vagrant ssh), you can then acces the file as `/vagrant/myfossils.tsv`.

##### How do I do a clean re-install?

We have noticed that the `vagrant box update` functionality doesn't always work correctly. If you are running an old version of the VM it is for now therefore best to do a clean re-install. This involves three steps:

1. Vagrant needs to purge all local copies that it has of the VM. This is done by issuing `vagrant box remove Naturalis/supersmart`. If you have multiple old versions of the VM, vagrant will notice this and warn you to be explicit about which version you want to remove. Remove all of them.

2. If you are planning to do a re-install in the same folder where you did your previous install (the "install folder"), make sure that that folder is completely empty: both the old Vagrantfile in that folder, and the hidden subfolder `.vagrant` must be deleted. If you have trouble deleting hidden subfolders, just back up whatever data you had in there, remove the entire install folder and create a new one.

3. In your clean install folder, issue the same commands as for a fresh install: `vagrant init Naturalis/supersmart` and then `vagrant up`.

##### I get logged out from `vagrant ssh`. What do I do?

SSH connections can be lost for a variety of reasons depending on how your host machine is configured, so there is no single fix for this. However, to make sure that at least your long-running analysis continues even if the connection is lost, put `nohup` in front of the command you want to run, and `&` after it. For example:

    nohup smrt bbinfer -b 100 -i examl &

When you do this, you will get two messages: 

1. Some numbers get printed, e.g. `[2] 2406`. 

2. The message: `nohup: ignoring input and appending output to ‘nohup.out’`. 

The second number that is printed (in this example, 2406) is the process ID of your job. You can see if this job is still running by issuing the `top` command. Meanwhile, all logging messages that normally are printed to the terminal now end up in a log file called `nohup.out`. You can inspect this file, for example by checking once in a while with `tail nohup.out`, which prints the last ten lines of the file, whether the final "DONE" message has been printed yet for this job. 

##### I get the error `* The box 'Naturalis/supersmart' could not be found.` after issuing `vagrant up`

This error occurs most likely because you have an outdated version of vagrant. Download the newest vagrant [here](http://www.vagrantup.com/downloads.html)

##### `vagrant ssh` is timing out: I can't login. What do I do?

Similar to the issue of getting logged out unexpectedly, there could be many reasons why this is happening so a
one-size-fits-all solution doesn't exist. The first thing to keep in mind is that vagrant starts its attempts to connect to the VM while it is still booting. For this reason, you can expect to see the following appear a few times until the booting process has completed, and this in itself is normal:

    default: Warning: Connection timeout. Retrying...

However, in some cases this doesn't resolve itself, as the booting process never completes. This can be because the virtual machine has decided it needs manual intervention during the booting stage. One way to find out whether that is the case is to start the virtual machine inside VirtualBox (i.e. by clicking the 'Start' button for the SUPERSMART VM). This should spawn a GUI window that you can interact with. If all is well the boot sequence will simply proceed to a login prompt, at which point `vagrant ssh` should work. If the boot sequence stalls before that by asking for user input you can provide this input in the VirtualBox window to see if that resolves the issue. _This can happen, for example, if the previous session didn't shut down correctly and now the boot sequence wants to know if you want to boot into "safe mode"._

##### Vagrant gets stuck on `default: Warning: Authentication failure. Retrying...`. What do I do?

Different from timeouts, this is an actual failure. It can occur during the boot sequence of `vagrant up`. Typically, you are able to break out of the boot sequence with `ctrl+c` and can then still login by issuing `vagrant ssh` afterwards, in which case you will be prompted for a password (which is "vagrant"). In other words, password-less SSH with public/private key pairs is failing. We have seen this happen on machines that already have some number of public/private SSH key pairs installed (in ~/.ssh on the host). The workaround has been to copy the public key of the _host_ (this was in ~/.ssh/id_rsa.pub) and use it to replace the contents of ~/.ssh/authorized_keys on the _guest_, which you should be able to access with password SSH. The last column of ~/.ssh/authorized_keys should be the user name, i.e. `vagrant` (and not whatever was previously in that column on the host). 

**Note:** A side effect of this issue is that vagrant itself was also not able to login on the VM and make the final adjustments, such as creating the `/vagrant` folder. Therefore, once you have ensured that `vagrant ssh` allows you to log in without a password you should shut down and restart the VM, i.e. `vagrant halt` and `vagrant up`. 

##### I have some other issue with Vagrant, what do I do?

Unfortunately we don't have the resources or expertise to address all issues that might arise with Vagrant, which 
is a very large and rapidly evolving software project (much larger than SUPERSMART). For problems you have that
are specifically related to `vagrant` commands, such as launching and shutting down the VM, logging in and out, synchronizing folders, try any of these resources:

- the Vagrant documentation at [docs.vagrantup.com](http://docs.vagrantup.com/)
- the community mailing list [vagrant-up](http://groups.google.com/group/vagrant-up)
- the Vagrant [issue tracker](https://github.com/mitchellh/vagrant/issues)
- the IRC channel `#vagrant` on Freenode. IRC provides a real-time chat environment for getting help. Note that the quality and availability of assistance depends largely on the time of day and who is currently active in the channel.

# Miscellaneous

##### How do I cite SUPERSMART? 

SUPERSMART has been published in [Systematic Biology](http://sysbio.oxfordjournals.org/content/early/2016/10/13/sysbio.syw066) and can be cited as follows:

Antonelli A., Hettling H., Condamine F.L., Vos, K. Nilsson R.H., Sanderson, M.J., Sauquet, H., Scharn, R., Silvestro, D., Töpel, M., Bacon, C.D., Oxelman, B. Vos, R.A. 2016. Toward a Self-Updating Platform for Estimating Rates of Speciation and Migration, Ages, and Relationships of Taxa. _Systematic Biology_ first published online September 10, 2016, [doi:10.1093/sysbio/syw066](http://dx.doi.org/10.1093/sysbio/syw066).
