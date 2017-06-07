This page will explain the role of important files in the Ansible project.

Note, project structure is as per [Ansible recommended Directory structure](http://docs.ansible.com/ansible/playbooks_best_practices.html#directory-layout)
  
Let starts with files first
  
File: **hosts**  
It the file where you would list **target** machine, where ansible would install or make changes. In Ansible terminology, it know as [Inventory](http://docs.ansible.com/ansible/intro_inventory.html). Here, you can specify single machine as well as club multiple machines into a group.  
Here in this project, window2 is as single machine with all credential information to connect to it. While, there is [windows] group which list just one IP. But, you can list multiple one below the other.  
Same goes for the [linux] group, which target localhost, i.e. same machine where Ansible is running. Good part of grouping is, you can run fire same commands to one all machine in group. In Ansible terminology, this known as running the playbook against Inventory. Group machine has group variables, which is common set of properties to the group. In this project, these are declare in the **group_vars** directory. 
By the way, the machine from which you would run ansible playbook is known as **[Control machine](http://docs.ansible.com/ansible/intro_installation.html#installing-the-control-machine)** in Ansible terminology.  
You can find more information in Ansible documentation http://docs.ansible.com/ansible/intro_inventory.html  
  
File: **ansible.cfg**  
This is ansible configuration file. In this project, I can't change much from the default configuration file which Ansible provides. I had copied the directory from /etc/ansible/** and got ansible.cfg along with host file. Default Ansible.cfg would point to /etc/ansible/, I change it to    
inventory      = hosts  
i.e. "hosts" file in same directory as ansible.cfg file  

Directory: **group_vars**  
This directory would keep group variables for inventory in host file. Name of the file need to match the group name define in host. It good way to separate out configuration from the host file. This project uses Windows and Linux group vars. You would find configuration information in windows.yml and linux.yml, since our group name were [windows] and [linux]  
  
Directory: **roles**  
This is the where the meat and potatoes lies. Here were the configuration of change are. roles directory could have following directories files, handlers, meta, templates, tasks, vars. You could read more about each directory function over this [link](https://www.digitalocean.com/community/tutorials/how-to-use-ansible-roles-to-abstract-your-infrastructure-environment#create-a-skeleton-playbook). In this project, I have just files and tasks.  
  
**files**: This directory contains regular files that need to be transferred to the hosts. I have use to copy msu installation and project code
  
**tasks**: This is most important part of the role. This contain tasks which playbook via roles refer. Each task directory need to contain **main.yml**. If task is complex, it could contain more yamls file which main.yml could reference. In this project, if you check the powershell5 role, it has two yaml file, rest of the roles, mostly it has just one yaml file (main.yml). main.yml contains the tasks for that role. 
  
File: **playbook.yml**
This is the file, where everything get aggregated. It the entry point where ansible will look for all roles and it's corresponding task it need perform on target machine. It also get the target machines which it need to run this task against from the host node in playbook. Note, this file doesn't need to called playbook.yml, it would be named anything, e.g. prepdotnetcore.yml. You need to pass this to ansible-playbook command. Example, 
$ ansible-playbook prepdotnetcore.yml
  
  
This directory structure gives enough flexibility to manage medium to large tasks list. 