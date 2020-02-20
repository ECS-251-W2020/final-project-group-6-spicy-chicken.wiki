# Details of our Dev setup for the Ethereum ring

## How to Setup:
1. In your VM of choice, clone this repo.  
    `git clone https://github.com/ECS-251-W2020/final-project-group-6-spicy-chicken`

2. Then provision it with the right software.  
     `sh ./dev-nodes/vm_provision.sh`  
  This will install the necessary docker software.

3. Start your docker services from within your VM  
    `cd ./dev-nodes/`  
    `docker-compose up -d`



### Tech Details:  

* IP Range: 172.25.0.0/24

### Bootnode:
* Hostname: spck-bootnode
* Nodekey: 801d91e4b21bbe29608936845fde6ebacf920ff2a533676bdba229ab69df9d13
* Ports: 30301/udp and 30303/udp


