## Setup Nginx on Hosts using Ansible

### Setup requirements
1. You have to install ansible on your worker host (localhost for testing scenarios)
2. Install the python libraries from the ``requirements.txt`` file
```bash
pip install -r requirements.txt
```
3. Install ansible extra plugins for dynamic inventory construction.
```bash
ansible-galaxy collection install -r requirements.yml
``` 

### Here a step by step how to accomplish this task :
1. Inventory configuration with the hosts that are gonna be used for this task. We will create two different use cases: 
    * Static inventory: Fixed hosts with fixed information and credentials.
    * Dynamic inventory: Gathering the hosts dynamically using ansible plugins.  
        * I am using the ansible ec2 plugin to gather dynamically instances from AWS and create 'proxy' group. 

2. Initialize the ansible role using ``ansible-galaxy`` command. (Create it under roles folder)
```bash
ansible-galaxy role init nginx
```

3. Define the nginx role :
    * Define simple index.html file inside the files to serve it from our nginx reverse proxy.
    * Define some ansible handlers to be called after the role execution.
    * Define the nginx.conf file as jinja2 template inside templates to be generated and populated automatically by ansible at runtime.
    * Create the necessary variables to configure nginx reverse proxy in the vars folder.
    * Define the tasks to execute in order to install nginx on the destination hosts.

4. Create the playbook and call the nginx ansible role defined before.

5. Do some final ansible configuration by overriding some ansible properties in the ansible.cfg file.

### Time to Run the playbook
If you want to use the static inventory directly, you can just replace the IP addresses and the user of the destination hosts. Then run the following command :
```bash
ansible-playbook -i inventory.ini playbook.yml --private-key /path/to/private/key.pem
```

If you want the sexy thing with dynamic inventory host fetching, you have to :
- Gather AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY and export them as variables.
```bash
export AWS_ACCESS_KEY_ID=yourKey
export AWS_SECRET_ACCESS_KEY=yourValue
```
- Modify the ``aws_ec2.yml`` file to filter for your wanted EC2 instances.
    * Specify the region where the instances are running.
    * The name of the hosts group you want to construct.
    * In the filters section, define which instances you want to include as hosts for the ansible-playbook.
- After modification to see if you configuration will work execute the command below to see the graph of the hosts that you will have :
```bash
ansible-inventory -i aws_ec2.yml --graph
```  
- Run the playbook :
```bash
ansible-playbook -i inventory.ini playbook.yml --private-key /path/to/private/key.pem
```