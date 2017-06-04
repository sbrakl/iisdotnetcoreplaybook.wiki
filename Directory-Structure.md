Following is the directory structure of the project.

Note, project structure is as per [Ansible recommended Directory structure](http://docs.ansible.com/ansible/playbooks_best_practices.html#directory-layout)

Important directories are 
- group_vars
- roles

Important files are
- hosts
- playbook.yml

├── ansible.cfg  
├── detectpowershellversion.yml  
├── **group_vars**  
│   ├── linux.yml  
│   └── windows.yml  
├── **hosts**  
├── LICENSE  
├── **playbook.yml**  
├── README.md  
### └── **roles**  
    ├── dotnetcore  
    │   └── tasks  
    │       └── main.yml  
    ├── iis  
    │   └── tasks  
    │       └── main.yml  
    ├── initprep  
    │   └── tasks  
    │       └── main.yml  
    ├── powershell5  
    │   ├── files  
    │   │   └── Win7AndW2K8R2-KB3134760-x64.msu  
    │   └── tasks  
    │       ├── installps.yml  
    │       └── main.yml  
    ├── publishcode  
    │   ├── files  
    │   │   └── testaspnetcore.zip  
    │   └── tasks  
    │       └── main.yml  
    └── setupwebsite  
        └── tasks  
            └── main.yml  