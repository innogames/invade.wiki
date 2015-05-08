# InVaDE - The configuration injector for Vagrant

A set of options are given to personalize your Vagrant Development Environment to your needs. Listed in categories below.

## Test1
## Test
## General
| Setting                         	| Description                                                                                                                                                      	| Type    	| Default                 	|
|---------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------	|---------	|-------------------------	|
| $vagrant_general_vm_name        	| Name of the virtual machine inside VirtualBox, VMWare, KVM and other providers                                                                                   	| string  	| vagrant_invade_[rand()] 	|
| $vagrant_general_vbguest        	| Updates version of VirtualBox Guest Additions of the base box to fit to the hosts machine version                                                                	| boolean 	| false                   	|
| $vagrant_general_vagrant_folder 	| Folder path to your vagrant box                                                                                                                                  	| string  	| vagrant                 	|
| $vagrant_general_package_state  	| Packages state to install through APT  - present - No update if alreadyinstalled - latest - Installs & replace to latest available version                       	| string  	| latest                  	|
| $vagrant_general_composer       	| Option to enable the use of composer through puppet.This option is a option given through Facter into puppet to control the behavior                             	| boolean 	| true                    	|
| $vagrant_general_box_url        	| URL Vagrant will load the box from if not already exists on your local machine                                                                                   	| string  	| puphpet/ubuntu1404-x64  	|
| $vagrant_general_box_name       	| Name of the box you want to use for this Development Environment(Will load and use the box from the URL set with $vagrant_general_box_url if not already exists) 	| string  	| puphpet/ubuntu1404-x64  	|