Welcome to the onieztp wiki! **This is a licensed tool for pluribus customers only!**

**Chose any Linux Machine Preferably Ubuntu**

**Install Docker** 

* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

* sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

* apt-get update && sudo apt-get install -y docker-ce

**Getting the Pluribus ONIE Install ZTP Docker Image**

**Build the image**

**Clone the GitHub repo to build the image:**

docker build -t pluribus-onie-ztp 'https://github.com/amitsi/onieztp.git#:onie/docker'

**Run the image**

docker run --net=host pluribus-onie-ztp

By default, the webserver runs on port 4000. To change that, pass the HTTP_PORT environment variable to the run command:

docker run --net=host -e HTTP_PORT=4050 pluribus-onie-ztp

Manage the DHCP server after launching the container

**###Advanced Options#######**

CONTAINER=$( docker ps --format '{{.ID}} {{.Image}}' | awk '$2 == "pluribus-onie-ztp" { print $1 }' )

docker exec ${CONTAINER:-NOTRUNNING} supervisorctl status dhcpd
docker exec ${CONTAINER:-NOTRUNNING} supervisorctl start dhcpd
docker exec ${CONTAINER:-NOTRUNNING} supervisorctl stop dhcpd

####

NOTE: On Mac OSx, the --net=host parameter is ignored. You can check the web interface by explicitly mapping ports using the following command, but DHCP won't work:

docker run -p 4000:4000 pluribus-onie-ztp
Open the webpage by navigating to http://localhost:4000