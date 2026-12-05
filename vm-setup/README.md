Stage 1: Virtual Machine Deployment (VirtualBox + Ubuntu + Nginx)

1. VM & Network Configuration

Hypervisor: Oracle VirtualBox

OS: Ubuntu Server (cloud-server-01)

Network Adapters:

Adapter 1 (NAT): Internet access for installing packages (apt, git).

Adapter 2 (Host-Only Adapter): Static internal IP 192.168.56.101 for SSH access and browser testing from the Windows host.

2. Software Stack Installation

sudo apt update && sudo apt install -y python3-pip python3-venv mysql-server nginx git


3. MySQL Database Configuration

Configured root authentication to match application environment settings:

sudo mysql -e "ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'root123'; FLUSH PRIVILEGES;"


4. Application Deployment

git clone https://github.com/nour123ra/CET322-Course-Notice-Board.git
cd CET322-Course-Notice-Board/app
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
nohup python3 app.py > app.log 2>&1 &


5. Nginx Reverse Proxy Configuration

Configured /etc/nginx/sites-available/default to forward port 80 traffic to Flask on port 5000:

server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}


Restarted and verified Nginx:

sudo nginx -t && sudo systemctl restart nginx


6. Verification

Accessed http://192.168.56.101 from the host browser and verified posting and storing notices in MySQL.



### Deployment & Resource Metrics Proof
<img width="1600" height="900" alt="Stage 1 Running" src="https://github.com/user-attachments/assets/61d55a25-ce39-403a-ac14-c0cdb56ba24d" />
<img width="921" height="242" alt="Stage 1 Resource Metrics" src="https://github.com/user-attachments/assets/169eaa52-7770-4180-b385-ef32cf23e997" />
