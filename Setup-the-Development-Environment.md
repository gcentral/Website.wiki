> [Setting up a Virtual Machine (VM)](#setting-up-a-virtual-machine)
> 
> [Software to Install](#software-to-install)
> 
> [Getting the GCentral Source](#getting-the-gcentral-source)
> 
> [Configuring the Development Server](#configuring-the-development-server)

# Setup your environment

The GCentral Package Website & API is currently written in PHP with [Symfony](https://symfony.com) with website frontend developed with [VueJS](https://vuejs.org). A LabVIEW wrapper for the APIs is in development with other languages planned for the future.

## Setting up a Virtual Machine

We recommend you start by setting up a Virtual Machine (VM) first.  While using virtual machines isn't required,  Sam Taggart, CLA and LabVIEW Champion of [SAS](https://www.sasworkshops.com/w) presents some good reasons you should:

* [Using Virtual Machines Part 1](https://www.sasworkshops.com/using-virtual-machines-part-1/)
* [Using Virtual Machines Part 2](https://www.sasworkshops.com/using-virtual-machines-part-2/)

Setup depends on the Virtualization software you choose.  As Sam stated the two major virtualization technologies are:
* [VMWare](https://www.vmware.com/)
  * [VMWare Workstation Player](https://www.google.com/url?q=https%3A%2F%2Fwww.vmware.com%2Fproducts%2Fworkstation-player%2Fworkstation-player-evaluation.html&sa=D&sntz=1&usg=AFQjCNH_lDng8RYdG3nTm_MdFRHLo4M2kg)
  * ''The free version is available for non-commercial, personal and home use. We also encourage students and non-profit organizations to benefit from this offering.''
    * [Download & Install](https://www.vmware.com/support/ws5/doc/ws_newguest_setup_simple_steps.html)
    * [Setup Instruction](https://www.vmware.com/support/ws5/doc/ws_newguest_setup_simple_steps.html)

* [Oracle VM VirtualBox](https://www.virtualbox.org/)
  * [VirtualBox](https://www.virtualbox.org/wiki/Contributor_information)
  * ''VirtualBox is a general-purpose full virtualizer for x86 hardware, targeted at server, desktop and embedded use. VirtualBox is free, open source software.''
    * [Download](https://www.virtualbox.org/wiki/Downloads)
    * [Online Manual](https://www.virtualbox.org/manual/)

### Creating Initial VMs
From Sam's blog:

"There are basically 2 ways to create the initial VM to use for your base VM. One way is to create a VM from scratch and install Windows using an iso.  In VMWare, it is pretty straightforward and there are plenty of tutorials online if you get stuck.  A quicker way is if you already have a physical machine is to use a [free tool](https://www.vmware.com/products/converter.html)  from VMWare.  It takes a physical machine and converts it into a virtual machine. "

For instructions on using  VirtualBox to set up your first VM, see the online manual [here](https://www.virtualbox.org/manual/ch01.html#gui-createvm).  After you have one VM up and running, you can clone it using the Clone Virtual Machine wizard.  (See the [online manual here](https://www.virtualbox.org/manual/ch01.html#clone)). 

Again quoting Sam:

"Whichever one you use, you want to be conscious of the size of the hard drive. You want to make it as small as possible and yet have enough space to do whatever development you need to do.  Somewhere in the 50-100Gb range seems to work well. NOTE: You can expand it later. Also there may be an option to preallocate the entire harddrive space.  Don’t do that.  We want it to grow as we fill it to save space on the host."

## Software to Install
Be sure to consider what software you want installed on your base VM.  It is recommended that once you get an empty Windows installation completed that you clone the VM before you add additional software to it. You may also want to include common software in this base VM such as your web browser of choice, fancier text editors, Git tools, etc. This way if you need to change software versions you can start cleanly without all the gremlins that get left behind when uninstalling software or having to sit through setting up a VM from scratch again.

Also note that this guide will be focused on Windows development but the web development can be performed in a Linux environment just as well. We won't hold your hand for getting that setup though some of the additional tooling created for the Windows environment will obvious not be available or work slightly differently in Linux.

We'll also be posting videos to YouTube to help guide you through the setup process, so stay tuned for those!

### Minimum Software
* [Git for Windows](https://gitforwindows.org)
  * You may also want to use a graphical interface for Git such as [SourceTree](https://sourcetreeapp.com), [GitKraken](https://www.gitkraken.com/), [TortoiseGit](https://tortoisegit.org/), etc.
  * We'll be providing instructions using SourceTree though you're free to use your tool of choice.
* [VS Code](https://code.visualstudio.com) *or your text editor / IDE of choice*
  * VS Code is a full-featured lightweight IDE for working with a variety of languages and also provides a plethora of plugins to make development easier.
  * If using VS Code you'll want the following extensions for working with this project:
    * `nadim-vscode.symfony-extension-pack` - PHP Intellisense and basic features for Symfony
    * `tmrdh.symfony-helper` - Additional tools for Symfony development
    * `whatwedo.twig` - Twig template engine formatting & tools
    * `octref.vetur` - VueJS development tools, particularly for single-file components

* [XAMPP](https://www.apachefriends.org)
  * A web server stack using Apache, PHP, & MariaDB used for development testing in your local environment.
  * Detailed setup instructions for the web server are detailed below after the source code has been cloned.
* [Composer](https://getcomposer.org/)
  * Composer is a package manager for PHP libraries used in this project.
* [npm / Node.js](https://nodejs.org)
  * npm is used to manage JavaScript dependencies and Node.js is used to build the Vue components.
  * npm is included in the Node.js install.

### API Wrapper Development Software
These downloads are necessary to help contribute to the various wrappers for the GCentral APIs
* [LabVIEW Community Edition](https://www.ni.com/en-us/shop/labview/select-edition/labview-community-edition.html) - NI's free version of their development environments that our official API wrappers are developed in.
    * Community Editions of LabVIEW are free for non-commercial and non-academic uses!

## Getting the GCentral Source
GCentral uses the [Forking](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow) workflow which is similar to the [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) workflow but feature branches are developed in your own forked repository and you setup a secondary remote for your local copy that's typically named "upstream" to merge in updates that took place while you were working on your new feature. Developers can also collaborate on features in development by pulling/pushing each others' forks in addition to the upstream official repository.

### Fork the repo to your own account:
Open the GCentral GitHub repo in a browser.  The repository is located on GitHub at:  https://github.com/gcentral/Website where you can get your own fork of the repository.
![Fork the Repo](https://raw.githubusercontent.com/gcentral/Website/feature/wiki/wiki/images/Step%202%20Fork%20the%20Repo.png)
[Read this GitHub article](https://help.github.com/en/enterprise/2.13/user/articles/fork-a-repo) to understand the importance of forking a branch.

### Copy the clone URL to your new fork of the repo:

![Copy the clone URL to your forked Repo](https://github.com/gcentral/Website/raw/feature/wiki/wiki/images/Step%203%20Copy%20the%20URL%20to%20the%20Repo.png)

### Clone your fork
#### Create the clone in SourceTree
Select `File`--->`Clone / New...`

![Clone / New in SourceTree](https://github.com/gcentral/Website/raw/feature/wiki/wiki/images/Step%205%20Select%20Clone.png)

#### Fill in the Clone information
* Enter the Clone URL
* Set your local directory on your hard drive
* Click `Clone`

![Enter clone URL](https://github.com/gcentral/Website/raw/feature/wiki/wiki/images/Step%206%20Clone%20the%20repo.png)


## Configuring the development server