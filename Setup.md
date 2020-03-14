# Setup
### Installing Docker (linux):
1. Open up terminal and run the following command:\
`curl -fsSL https://get.docker.com -o get-docker.sh`\
This will fetch the script that you will execute in the next step
2. Now execute the script using the command:
`sh get-docker.sh`
3. Now add your user to the "docker" group with the following command and reboot your system for it take effect:\
`sudo usermod -aG docker username`
4. After your system reboots open up terminal once again and run:\
`docker version`\
If installed properly you will get an output specifying details relevant to your docker installation

### Installing Docker Machine:
1. Visit `https://docs.docker.com/machine/install-machine` and find out the command specific to your OS and paste in the terminal and run

### Installing Docker Compose:
1. Visit `https://docs.docker.com/compose/install-compose` and find out the command specific to your OS and paste in the terminal and run

**N.B.** For Machine and Compose you can also visit Docker's github repo and from there find the latest release and install