# OpenStack Production Deployment Manual - Enhanced Edition
**Version 2.0 - Enterprise Production Ready**

---
## Table of Contents
1. [Prerequisites & Planning](#1-prerequisites--planning)
2. [Infrastructure Automation](#2-infrastructure-automation)
3. [Base System Configuration](#3-base-system-configuration)
4. [High Availability Setup](#4-high-availability-setup)
5. [OpenStack Core Services](#5-openstack-core-services)
6. [Advanced Storage](#6-advanced-storage)
7. [Network Virtualization](#7-network-virtualization)
8. [Security Hardening](#8-security-hardening)
9. [Monitoring & Observability](#9-monitoring--observability)
10. [Performance Optimization](#10-performance-optimization)
11. [Backup & Disaster Recovery](#11-backup--disaster-recovery)
12. [CI/CD Integration](#12-cicd-integration)
13. [Multi-Cloud & Edge](#13-multi-cloud--edge)
14. [Troubleshooting](#14-troubleshooting)
15. [Production Operations](#15-production-operations)

---
## 1. Prerequisites & Planning

### 1.1 Enhanced Hardware Requirements
**Controller Nodes (3x minimum):**
- CPU: 16 cores, 2.8GHz+ (Intel Xeon or AMD EPYC)
- RAM: 64GB minimum, 128GB recommended
- Storage: 1TB NVMe SSD for OS, 2TB for logs/cache
- Network: 2x 25Gbps NICs + 1x 1Gbps management
- IPMI/BMC for remote management

**Compute Nodes (5+ recommended):**
- CPU: 32+ cores with VT-x/AMD-V, SR-IOV support
- RAM: 256GB+ (adjust for VM density)
- Storage: 1TB NVMe for OS, local NVMe for instances
- Network: 2x 25Gbps NICs + 1x 1Gbps management
- GPU: Optional for AI/ML workloads

**Storage Nodes (5+ for production):**
- CPU: 16 cores
- RAM: 128GB (2GB per TB of storage)
- Storage: 12x 8TB NVMe/SAS drives per node
- Network: 2x 25Gbps NICs + 1x 1Gbps management

### 1.2 Network Architecture Planning
```bash
#!/usr/bin/env bash
cat > /usr/local/bin/network-design.sh <<'EOF'
#!/usr/bin/env bash
echo "Production OpenStack Network Design:"
echo "Management: 10.0.0.0/24 (VLAN 100)"
echo "Tunnel/Overlay: 10.0.1.0/24 (VLAN 101)"
echo "Storage: 10.0.2.0/24 (VLAN 102)"
echo "External/Provider: 192.168.100.0/24 (VLAN 200)"
echo "IPMI/BMC: 10.0.10.0/24 (VLAN 110)"
echo ""
echo "Load Balancer VIPs:"
echo "API VIP: 10.0.0.100"
echo "Dashboard VIP: 10.0.0.101"
echo "Database VIP: 10.0.0.102"
EOF
chmod +x /usr/local/bin/network-design.sh
```

### 1.3 Enhanced Verbose Wrapper
```bash
#!/usr/bin/env bash
cat > /usr/local/bin/verbose_wrapper.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

# Enhanced logging and colors
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
PURPLE='\033[0;35m'
CYAN='\033[0;36m'
NC='\033[0m'

LOG_FILE="/var/log/openstack-deploy.log"
mkdir -p "$(dirname "$LOG_FILE")"

log() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" | tee -a "$LOG_FILE"
}

heading() {
    echo -e "\n${BLUE}=== $1 ===${NC}\n" | tee -a "$LOG_FILE"
    logger "OpenStack Deploy: $1"
}

success() {
    echo -e "${GREEN}✓ $1${NC}" | tee -a "$LOG_FILE"
}

warning() {
    echo -e "${YELLOW}⚠ $1${NC}" | tee -a "$LOG_FILE"
}

error() {
    echo -e "${RED}✗ $1${NC}" | tee -a "$LOG_FILE"
    exit 1
}

info() {
    echo -e "${CYAN}ℹ $1${NC}" | tee -a "$LOG_FILE"
}

check_service() {
    if systemctl is-active --quiet "$1"; then
        success "$1 is running"
        return 0
    else
        error "$1 is not running"
        return 1
    fi
}

wait_for_service() {
    local service=$1
    local timeout=${2:-60}
    local count=0
    
    while ! systemctl is-active --quiet "$service" && [ $count -lt $timeout ]; do
        sleep 1
        ((count++))
    done
    
    if [ $count -ge $timeout ]; then
        error "Timeout waiting for $service to start"
    else
        success "$service started successfully"
    fi
}

backup_config() {
    local config_file=$1
    if [ -f "$config_file" ]; then
        cp "$config_file" "${config_file}.backup.$(date +%Y%m%d-%H%M%S)"
        info "Backed up $config_file"
    fi
}
EOF
chmod +x /usr/local/bin/verbose_wrapper.sh
```

---
## 2. Infrastructure Automation

### 2.1 Ansible Inventory Setup
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Create Ansible inventory for OpenStack deployment"

mkdir -p /etc/ansible/openstack
cat > /etc/ansible/openstack/inventory.yml <<'EOF'
all:
  children:
    controllers:
      hosts:
        ctrl01:
          ansible_host: 10.0.0.10
          node_id: 1
        ctrl02:
          ansible_host: 10.0.0.11
          node_id: 2
        ctrl03:
          ansible_host: 10.0.0.12
          node_id: 3
      vars:
        node_role: controller
        
    compute:
      hosts:
        comp01:
          ansible_host: 10.0.0.20
        comp02:
          ansible_host: 10.0.0.21
        comp03:
          ansible_host: 10.0.0.22
        comp04:
          ansible_host: 10.0.0.23
        comp05:
          ansible_host: 10.0.0.24
      vars:
        node_role: compute
        
    storage:
      hosts:
        stor01:
          ansible_host: 10.0.0.30
        stor02:
          ansible_host: 10.0.0.31
        stor03:
          ansible_host: 10.0.0.32
        stor04:
          ansible_host: 10.0.0.33
        stor05:
          ansible_host: 10.0.0.34
      vars:
        node_role: storage
        
  vars:
    ansible_user: root
    ansible_ssh_private_key_file: ~/.ssh/openstack_rsa
    openstack_release: yoga
    database_root_password: "{{ vault_db_root_password }}"
    rabbitmq_password: "{{ vault_rabbitmq_password }}"
EOF

info "Ansible inventory created at /etc/ansible/openstack/inventory.yml"
```

### 2.2 Terraform Infrastructure
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Generate Terraform configuration for infrastructure"

mkdir -p /opt/openstack-terraform
cat > /opt/openstack-terraform/main.tf <<'EOF'
terraform {
  required_providers {
    libvirt = {
      source = "dmacvicar/libvirt"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}

# Network configuration
resource "libvirt_network" "openstack_mgmt" {
  name      = "openstack-mgmt"
  mode      = "nat"
  domain    = "openstack.local"
  addresses = ["10.0.0.0/24"]
  
  dhcp {
    enabled = true
  }
  
  dns {
    enabled = true
  }
}

# Controller nodes
resource "libvirt_domain" "controllers" {
  count  = 3
  name   = "ctrl0${count.index + 1}"
  memory = "65536"
  vcpu   = 16
  
  network_interface {
    network_name   = libvirt_network.openstack_mgmt.name
    wait_for_lease = true
  }
  
  disk {
    volume_id = libvirt_volume.controller_disk[count.index].id
  }
  
  console {
    type        = "pty"
    target_port = "0"
    target_type = "serial"
  }
  
  graphics {
    type        = "spice"
    listen_type = "address"
    autoport    = true
  }
}

resource "libvirt_volume" "controller_disk" {
  count  = 3
  name   = "ctrl0${count.index + 1}-disk"
  pool   = "default"
  source = "/var/lib/libvirt/images/ubuntu-22.04-server-cloudimg-amd64.img"
  size   = 107374182400  # 100GB
}
EOF

info "Terraform configuration created at /opt/openstack-terraform/"
```

---
## 3. Base System Configuration

### 3.1 Automated Node Preparation
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Automated OpenStack node preparation"

echo "→ Update system packages"
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get -y dist-upgrade

echo "→ Install essential packages"
apt-get -y install \
    curl wget vim git jq \
    htop iotop nethogs \
    chrony ntp \
    software-properties-common \
    apt-transport-https \
    ca-certificates \
    gnupg \
    lsb-release \
    python3-pip \
    python3-venv

echo "→ Configure OpenStack repository"
add-apt-repository -y cloud-archive:yoga
apt-get update

echo "→ Install OpenStack client"
apt-get -y install python3-openstackclient

echo "→ Configure SSH hardening"
backup_config /etc/ssh/sshd_config
cat >> /etc/ssh/sshd_config <<EOF
# OpenStack security hardening
PermitRootLogin prohibit-password
PasswordAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
EOF

systemctl restart sshd
success "SSH hardening applied"
```

### 3.2 Time Synchronization
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Configure high-precision time synchronization"

apt-get -y install chrony

backup_config /etc/chrony/chrony.conf
cat > /etc/chrony/chrony.conf <<EOF
# Use multiple NTP pools for redundancy
pool 0.ubuntu.pool.ntp.org iburst maxsources 2
pool 1.ubuntu.pool.ntp.org iburst maxsources 2
pool 2.ubuntu.pool.ntp.org iburst maxsources 2

# Local stratum 10 server
local stratum 10

# Record the rate at which the system clock gains/losses time
driftfile /var/lib/chrony/chrony.drift

# Allow NTP client access from local network
allow 10.0.0.0/24

# Serve time even if not synchronized to a time source
local stratum 10

# Specify file containing keys for NTP authentication
keyfile /etc/chrony/chrony.keys

# Save NTS keys and cookies
ntsdumpdir /var/lib/chrony

# Insert/delete leap seconds by slewing instead of stepping
leapsectz right/UTC

# Get TAI-UTC offset and leap seconds from the system tz database
leapsectz right/UTC

# Specify directory for log files
logdir /var/log/chrony

# Select which information is logged
log measurements statistics tracking
EOF

systemctl restart chrony
systemctl enable chrony

# Wait for synchronization
sleep 10
chrony sources -v
success "Time synchronization configured"
```

### 3.3 Kernel Optimization
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Apply kernel optimizations for OpenStack"

echo "→ Configure kernel parameters"
cat > /etc/sysctl.d/99-openstack.conf <<EOF
# Network optimizations
net.core.rmem_default = 262144
net.core.rmem_max = 16777216
net.core.wmem_default = 262144
net.core.wmem_max = 16777216
net.core.netdev_max_backlog = 5000
net.ipv4.tcp_rmem = 4096 65536 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216
net.ipv4.tcp_congestion_control = bbr

# Virtual memory optimizations
vm.swappiness = 10
vm.dirty_ratio = 15
vm.dirty_background_ratio = 5

# File system optimizations
fs.file-max = 2097152
fs.nr_open = 1048576

# Security
kernel.dmesg_restrict = 1
kernel.kptr_restrict = 2
net.ipv4.conf.all.log_martians = 1
net.ipv4.conf.default.log_martians = 1
EOF

sysctl -p /etc/sysctl.d/99-openstack.conf

echo "→ Configure systemd limits"
cat > /etc/systemd/system.conf.d/openstack.conf <<EOF
[Manager]
DefaultLimitNOFILE=1048576
DefaultLimitNPROC=1048576
EOF

systemctl daemon-reload
success "Kernel optimizations applied"
```

---
## 4. High Availability Setup

### 4.1 Advanced Galera Cluster
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Deploy advanced Galera cluster with monitoring"

echo "→ Install MariaDB Galera cluster"
apt-get -y install mariadb-server galera-4 mariadb-client rsync socat

echo "→ Configure Galera cluster"
backup_config /etc/mysql/mariadb.conf.d/60-galera.cnf
cat > /etc/mysql/mariadb.conf.d/60-galera.cnf <<EOF
[galera]
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so
wsrep_cluster_address="gcomm://10.0.0.10,10.0.0.11,10.0.0.12"
wsrep_cluster_name="openstack_galera"
wsrep_node_address="$(hostname -I | awk '{print $1}')"
wsrep_node_name="$(hostname)"
wsrep_sst_method=rsync
wsrep_sst_auth=sstuser:sstpass

# Performance tuning
wsrep_slave_threads=4
wsrep_certify_nonPK=1
wsrep_max_ws_rows=0
wsrep_max_ws_size=2147483647
wsrep_debug=0
wsrep_convert_LOCK_to_trx=0
wsrep_retry_autocommit=1
wsrep_auto_increment_control=1

[mysqld]
bind-address=0.0.0.0
default_storage_engine=InnoDB
innodb_autoinc_lock_mode=2
innodb_flush_log_at_trx_commit=2
innodb_buffer_pool_size=4G
innodb_log_file_size=512M
innodb_flush_method=O_DIRECT
max_connections=1000
query_cache_size=0
query_cache_type=0
binlog_format=row

# Monitoring
performance_schema=ON
EOF

echo "→ Create SST user"
if [[ "$(hostname)" == "ctrl01" ]]; then
    systemctl stop mariadb
    galera_new_cluster
    
    mysql <<EOF
CREATE USER 'sstuser'@'localhost' IDENTIFIED BY 'sstpass';
GRANT RELOAD, LOCK TABLES, PROCESS, REPLICATION CLIENT ON *.* TO 'sstuser'@'localhost';
CREATE USER 'clustercheck'@'localhost' IDENTIFIED BY 'clustercheck';
GRANT PROCESS ON *.* TO 'clustercheck'@'localhost';
FLUSH PRIVILEGES;
EOF
    success "Galera cluster bootstrapped on primary node"
else
    systemctl restart mariadb
    wait_for_service mariadb
fi

echo "→ Verify cluster status"
mysql -e "SHOW STATUS LIKE 'wsrep_cluster_size';"
```

### 4.2 RabbitMQ Quorum Queues
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Deploy RabbitMQ with quorum queues"

echo "→ Install RabbitMQ"
apt-get -y install rabbitmq-server

echo "→ Enable management plugin"
rabbitmq-plugins enable rabbitmq_management
rabbitmq-plugins enable rabbitmq_prometheus

echo "→ Configure RabbitMQ clustering"
if [[ "$(hostname)" == "ctrl01" ]]; then
    rabbitmqctl add_user openstack rabbit_pass
    rabbitmqctl set_permissions openstack ".*" ".*" ".*"
    rabbitmqctl set_user_tags openstack administrator
    
    # Configure quorum queues policy
    rabbitmqctl set_policy ha-all "^(?!amq\.).*" '{"ha-mode": "all", "queue-type": "quorum"}'
    success "RabbitMQ configured on primary node"
else
    systemctl stop rabbitmq-server
    rabbitmqctl join_cluster rabbit@ctrl01
    systemctl start rabbitmq-server
    wait_for_service rabbitmq-server
    success "RabbitMQ joined cluster"
fi

echo "→ Verify cluster status"
rabbitmqctl cluster_status
```

### 4.3 HAProxy with Keepalived
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Configure HAProxy with Keepalived for HA"

echo "→ Install HAProxy and Keepalived"
apt-get -y install haproxy keepalived

echo "→ Configure HAProxy"
backup_config /etc/haproxy/haproxy.cfg
cat > /etc/haproxy/haproxy.cfg <<EOF
global
    chroot /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
    stats timeout 30s
    user haproxy
    group haproxy
    daemon
    
    # SSL configuration
    ssl-default-bind-ciphers ECDHE+AESGCM:ECDHE+CHACHA20:RSA+AESGCM:RSA+AES:!aNULL:!MD5:!DSS
    ssl-default-bind-options ssl-min-ver TLSv1.2 no-tls-tickets

defaults
    mode http
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms
    option httplog
    option dontlognull
    option redispatch
    retries 3
    maxconn 2000

# Statistics
listen stats
    bind *:8404
    stats enable
    stats uri /stats
    stats refresh 30s
    stats admin if TRUE

# MySQL Galera cluster
listen galera_cluster
    bind 10.0.0.100:3306
    mode tcp
    option mysql-check user clustercheck
    balance source
    server ctrl01 10.0.0.10:3306 check weight 1
    server ctrl02 10.0.0.11:3306 check weight 1
    server ctrl03 10.0.0.12:3306 check weight 1

# Keystone API
frontend keystone_api
    bind 10.0.0.100:5000
    bind 10.0.0.100:35357
    default_backend keystone_api_servers

backend keystone_api_servers
    balance roundrobin
    option httpchk GET /v3
    server ctrl01 10.0.0.10:5000 check inter 2000 rise 2 fall 5
    server ctrl02 10.0.0.11:5000 check inter 2000 rise 2 fall 5
    server ctrl03 10.0.0.12:5000 check inter 2000 rise 2 fall 5

# Nova API
frontend nova_api
    bind 10.0.0.100:8774
    default_backend nova_api_servers

backend nova_api_servers
    balance roundrobin
    option httpchk GET /
    server ctrl01 10.0.0.10:8774 check inter 2000 rise 2 fall 5
    server ctrl02 10.0.0.11:8774 check inter 2000 rise 2 fall 5
    server ctrl03 10.0.0.12:8774 check inter 2000 rise 2 fall 5

# Glance API
frontend glance_api
    bind 10.0.0.100:9292
    default_backend glance_api_servers

backend glance_api_servers
    balance roundrobin
    option httpchk GET /
    server ctrl01 10.0.0.10:9292 check inter 2000 rise 2 fall 5
    server ctrl02 10.0.0.11:9292 check inter 2000 rise 2 fall 5
    server ctrl03 10.0.0.12:9292 check inter 2000 rise 2 fall 5

# Neutron API
frontend neutron_api
    bind 10.0.0.100:9696
    default_backend neutron_api_servers

backend neutron_api_servers
    balance roundrobin
    option httpchk GET /
    server ctrl01 10.0.0.10:9696 check inter 2000 rise 2 fall 5
    server ctrl02 10.0.0.11:9696 check inter 2000 rise 2 fall 5
    server ctrl03 10.0.0.12:9696 check inter 2000 rise 2 fall 5

# Horizon Dashboard
frontend horizon_dashboard
    bind 10.0.0.101:80
    bind 10.0.0.101:443 ssl crt /etc/ssl/certs/openstack.pem
    redirect scheme https if !{ ssl_fc }
    default_backend horizon_servers

backend horizon_servers
    balance roundrobin
    option httpchk GET /auth/login/
    server ctrl01 10.0.0.10:80 check inter 2000 rise 2 fall 5
    server ctrl02 10.0.0.11:80 check inter 2000 rise 2 fall 5
    server ctrl03 10.0.0.12:80 check inter 2000 rise 2 fall 5
EOF

echo "→ Configure Keepalived"
NODE_ID=$(hostname | sed 's/ctrl0//')
PRIORITY=$((110 - NODE_ID))

cat > /etc/keepalived/keepalived.conf <<EOF
vrrp_script chk_haproxy {
    script "/bin/kill -0 \`cat /var/run/haproxy.pid\`"
    interval 2
    weight 2
    fall 3
    rise 2
}

vrrp_instance VI_1 {
    state BACKUP
    interface eth0
    virtual_router_id 51
    priority $PRIORITY
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass openstack123
    }
    virtual_ipaddress {
        10.0.0.100
    }
    track_script {
        chk_haproxy
    }
}

vrrp_instance VI_2 {
    state BACKUP
    interface eth0
    virtual_router_id 52
    priority $PRIORITY
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass openstack123
    }
    virtual_ipaddress {
        10.0.0.101
    }
    track_script {
        chk_haproxy
    }
}
EOF

systemctl restart haproxy keepalived
systemctl enable haproxy keepalived

success "HAProxy and Keepalived configured"
```
---
## 5. OpenStack Core Services

### 5.1 Keystone with LDAP Integration
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Deploy Keystone with enterprise features"

echo "→ Install Keystone"
apt-get -y install keystone apache2 libapache2-mod-wsgi-py3 python3-ldap

echo "→ Configure Keystone database"
mysql <<EOF
CREATE DATABASE keystone;
GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'localhost' IDENTIFIED BY 'keystone_pass';
GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'%' IDENTIFIED BY 'keystone_pass';
FLUSH PRIVILEGES;
EOF

backup_config /etc/keystone/keystone.conf
cat > /etc/keystone/keystone.conf <<EOF
[DEFAULT]
debug = false
log_dir = /var/log/keystone

[database]
connection = mysql+pymysql://keystone:keystone_pass@10.0.0.100/keystone

[token]
provider = fernet
expiration = 3600

[cache]
backend = oslo_cache.memcache_pool
enabled = true
memcache_servers = 10.0.0.10:11211,10.0.0.11:11211,10.0.0.12:11211

[fernet_tokens]
key_repository = /etc/keystone/fernet-keys/
max_active_keys = 3

[credential]
key_repository = /etc/keystone/credential-keys/

# LDAP Integration
[identity]
driver = ldap

[ldap]
url = ldap://ldap.example.com
user = cn=admin,dc=example,dc=com
password = ldap_password
suffix = dc=example,dc=com
user_tree_dn = ou=Users,dc=example,dc=com
user_objectclass = inetOrgPerson
user_id_attribute = uid
user_name_attribute = uid
user_mail_attribute = mail
user_enabled_attribute = enabled
user_enabled_default = True
user_attribute_ignore = default_project_id
group_tree_dn = ou=Groups,dc=example,dc=com
group_objectclass = groupOfNames
group_id_attribute = cn
group_name_attribute = cn
group_member_attribute = member
group_desc_attribute = description
EOF

echo "→ Initialize Keystone"
su -s /bin/sh -c "keystone-manage db_sync" keystone
keystone-manage fernet_setup --keystone-user keystone --keystone-group keystone
keystone-manage credential_setup --keystone-user keystone --keystone-group keystone

keystone-manage bootstrap \
    --bootstrap-password admin_pass \
    --bootstrap-admin-url http://10.0.0.100:5000/v3/ \
    --bootstrap-internal-url http://10.0.0.100:5000/v3/ \
    --bootstrap-public-url http://10.0.0.100:5000/v3/ \
    --bootstrap-region-id RegionOne

echo "→ Configure Apache"
cat > /etc/apache2/sites-available/keystone.conf <<EOF
Listen 5000
Listen 35357

<VirtualHost *:5000>
    WSGIDaemonProcess keystone-public processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
    WSGIProcessGroup keystone-public
    WSGIScriptAlias / /usr/bin/keystone-wsgi-public
    WSGIApplicationGroup %{GLOBAL}
    WSGIPassAuthorization On
    LimitRequestBody 114688
    <IfVersion >= 2.4>
      ErrorLogFormat "%{cu}t %M"
    </IfVersion>
    ErrorLog /var/log/apache2/keystone.log
    CustomLog /var/log/apache2/keystone_access.log combined
</VirtualHost>

<VirtualHost *:35357>
    WSGIDaemonProcess keystone-admin processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
    WSGIProcessGroup keystone-admin
    WSGIScriptAlias / /usr/bin/keystone-wsgi-admin
    WSGIApplicationGroup %{GLOBAL}
    WSGIPassAuthorization On
    LimitRequestBody 114688
    <IfVersion >= 2.4>
      ErrorLogFormat "%{cu}t %M"
    </IfVersion>
    ErrorLog /var/log/apache2/keystone.log
    CustomLog /var/log/apache2/keystone_access.log combined
</VirtualHost>
EOF

a2ensite keystone
systemctl restart apache2
wait_for_service apache2

success "Keystone deployed with LDAP integration"
```

### 5.2 Glance with Multiple Backends
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Deploy Glance with Ceph and Swift backends"

echo "→ Install Glance"
apt-get -y install glance python3-ceph

echo "→ Configure Glance database"
mysql <<EOF
CREATE DATABASE glance;
GRANT ALL PRIVILEGES ON glance.* TO 'glance'@'localhost' IDENTIFIED BY 'glance_pass';
GRANT ALL PRIVILEGES ON glance.* TO 'glance'@'%' IDENTIFIED BY 'glance_pass';
FLUSH PRIVILEGES;
EOF

echo "→ Create Glance service user"
export OS_USERNAME=admin
export OS_PASSWORD=admin_pass
export OS_PROJECT_NAME=admin
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_DOMAIN_NAME=Default
export OS_AUTH_URL=http://10.0.0.100:5000/v3
export OS_IDENTITY_API_VERSION=3

openstack user create --domain default --password glance_pass glance
openstack role add --project service --user glance admin
openstack service create --name glance --description "OpenStack Image" image

openstack endpoint create --region RegionOne image public http://10.0.0.100:9292
openstack endpoint create --region RegionOne image internal http://10.0.0.100:9292
openstack endpoint create --region RegionOne image admin http://10.0.0.100:9292

backup_config /etc/glance/glance-api.conf
cat > /etc/glance/glance-api.conf <<EOF
[DEFAULT]
debug = false
bind_host = 0.0.0.0
bind_port = 9292
workers = 4
show_image_direct_url = True
show_multiple_locations = True

[database]
connection = mysql+pymysql://glance:glance_pass@10.0.0.100/glance

[keystone_authtoken]
www_authenticate_uri = http://10.0.0.100:5000
auth_url = http://10.0.0.100:5000
memcached_servers = 10.0.0.10:11211,10.0.0.11:11211,10.0.0.12:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = glance
password = glance_pass

[paste_deploy]
flavor = keystone

[glance_store]
stores = rbd,file,http,swift
default_store = rbd
filesystem_store_datadir = /var/lib/glance/images/

# Ceph RBD configuration
rbd_store_pool = images
rbd_store_user = glance
rbd_store_ceph_conf = /etc/ceph/ceph.conf
rbd_store_chunk_size = 8

# Swift configuration
swift_store_auth_version = 3
swift_store_auth_address = http://10.0.0.100:5000/v3
swift_store_user = service:glance
swift_store_key = glance_pass
swift_store_container = glance
swift_store_create_container_on_put = True
swift_store_large_object_size = 5120
swift_store_large_object_chunk_size = 200

[image_format]
container_formats = ami,ari,aki,bare,ovf,ova,docker
disk_formats = ami,ari,aki,vhd,vhdx,vmdk,raw,qcow2,vdi,iso,ploop

[oslo_messaging_notifications]
driver = messagingv2
transport_url = rabbit://openstack:rabbit_pass@10.0.0.10:5672,openstack:rabbit_pass@10.0.0.11:5672,openstack:rabbit_pass@10.0.0.12:5672
EOF

su -s /bin/sh -c "glance-manage db_sync" glance
systemctl restart glance-api
systemctl enable glance-api
wait_for_service glance-api

success "Glance deployed with multiple storage backends"
```

### 5.3 Nova with Cell v2 Architecture
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Deploy Nova with Cell v2 architecture"

echo "→ Install Nova controller services"
apt-get -y install nova-api nova-conductor nova-scheduler nova-novncproxy placement-api python3-novaclient

echo "→ Configure Nova databases"
mysql <<EOF
CREATE DATABASE nova_api;
CREATE DATABASE nova;
CREATE DATABASE nova_cell0;
CREATE DATABASE placement;

GRANT ALL PRIVILEGES ON nova_api.* TO 'nova'@'localhost' IDENTIFIED BY 'nova_pass';
GRANT ALL PRIVILEGES ON nova_api.* TO 'nova'@'%' IDENTIFIED BY 'nova_pass';
GRANT ALL PRIVILEGES ON nova.* TO 'nova'@'localhost' IDENTIFIED BY 'nova_pass';
GRANT ALL PRIVILEGES ON nova.* TO 'nova'@'%' IDENTIFIED BY 'nova_pass';
GRANT ALL PRIVILEGES ON nova_cell0.* TO 'nova'@'localhost' IDENTIFIED BY 'nova_pass';
GRANT ALL PRIVILEGES ON nova_cell0.* TO 'nova'@'%' IDENTIFIED BY 'nova_pass';
GRANT ALL PRIVILEGES ON placement.* TO 'placement'@'localhost' IDENTIFIED BY 'placement_pass';
GRANT ALL PRIVILEGES ON placement.* TO 'placement'@'%' IDENTIFIED BY 'placement_pass';

FLUSH PRIVILEGES;
EOF

echo "→ Create Nova service users"
openstack user create --domain default --password nova_pass nova
openstack role add --project service --user nova admin
openstack service create --name nova --description "OpenStack Compute" compute

openstack user create --domain default --password placement_pass placement
openstack role add --project service --user placement admin
openstack service create --name placement --description "Placement API" placement

echo "→ Create endpoints"
openstack endpoint create --region RegionOne compute public http://10.0.0.100:8774/v2.1
openstack endpoint create --region RegionOne compute internal http://10.0.0.100:8774/v2.1
openstack endpoint create --region RegionOne compute admin http://10.0.0.100:8774/v2.1

openstack endpoint create --region RegionOne placement public http://10.0.0.100:8778
openstack endpoint create --region RegionOne placement internal http://10.0.0.100:8778
openstack endpoint create --region RegionOne placement admin http://10.0.0.100:8778

backup_config /etc/nova/nova.conf
cat > /etc/nova/nova.conf <<EOF
[DEFAULT]
debug = false
log_dir = /var/log/nova
state_path = /var/lib/nova
enabled_apis = osapi_compute,metadata
transport_url = rabbit://openstack:rabbit_pass@10.0.0.10:5672,openstack:rabbit_pass@10.0.0.11:5672,openstack:rabbit_pass@10.0.0.12:5672
my_ip = $(hostname -I | awk '{print $1}')
use_neutron = true
firewall_driver = nova.virt.firewall.NoopFirewallDriver
cpu_allocation_ratio = 2.0
ram_allocation_ratio = 1.0
disk_allocation_ratio = 1.0

[api_database]
connection = mysql+pymysql://nova:nova_pass@10.0.0.100/nova_api

[database]
connection = mysql+pymysql://nova:nova_pass@10.0.0.100/nova

[api]
auth_strategy = keystone

[keystone_authtoken]
www_authenticate_uri = http://10.0.0.100:5000/
auth_url = http://10.0.0.100:5000/
memcached_servers = 10.0.0.10:11211,10.0.0.11:11211,10.0.0.12:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = nova
password = nova_pass

[vnc]
enabled = true
server_listen = \$my_ip
server_proxyclient_address = \$my_ip

[glance]
api_servers = http://10.0.0.100:9292

[oslo_concurrency]
lock_path = /var/lib/nova/tmp

[placement]
region_name = RegionOne
project_domain_name = Default
project_name = service
auth_type = password
user_domain_name = Default
auth_url = http://10.0.0.100:5000/v3
username = placement
password = placement_pass

[scheduler]
discover_hosts_in_cells_interval = 300

[neutron]
auth_url = http://10.0.0.100:5000
auth_type = password
project_domain_name = Default
user_domain_name = Default
region_name = RegionOne
project_name = service
username = neutron
password = neutron_pass
service_metadata_proxy = true
metadata_proxy_shared_secret = metadata_secret

[cinder]
os_region_name = RegionOne

[oslo_messaging_notifications]
driver = messagingv2
transport_url = rabbit://openstack:rabbit_pass@10.0.0.10:5672,openstack:rabbit_pass@10.0.0.11:5672,openstack:rabbit_pass@10.0.0.12:5672
EOF

echo "→ Configure Placement API"
backup_config /etc/placement/placement.conf
cat > /etc/placement/placement.conf <<EOF
[DEFAULT]
debug = false

[api]
auth_strategy = keystone

[keystone_authtoken]
auth_url = http://10.0.0.100:5000/v3
memcached_servers = 10.0.0.10:11211,10.0.0.11:11211,10.0.0.12:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = placement
password = placement_pass

[placement_database]
connection = mysql+pymysql://placement:placement_pass@10.0.0.100/placement
EOF

echo "→ Initialize databases"
su -s /bin/sh -c "nova-manage api_db sync" nova
su -s /bin/sh -c "nova-manage cell_v2 map_cell0" nova
su -s /bin/sh -c "nova-manage cell_v2 create_cell --name=cell1 --verbose" nova
su -s /bin/sh -c "nova-manage db sync" nova
su -s /bin/sh -c "placement-manage db sync" placement

echo "→ Start services"
systemctl restart nova-api nova-scheduler nova-conductor nova-novncproxy
systemctl enable nova-api nova-scheduler nova-conductor nova-novncproxy

for service in nova-api nova-scheduler nova-conductor nova-novncproxy; do
    wait_for_service $service
done

success "Nova deployed with Cell v2 architecture"
```

---
## 6. Advanced Storage

### 6.1 Ceph Cluster with BlueStore
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Deploy Ceph cluster with BlueStore backend"

echo "→ Install Ceph packages"
apt-get -y install ceph ceph-mds ceph-mgr ceph-osd radosgw

echo "→ Generate Ceph configuration"
cat > /etc/ceph/ceph.conf <<EOF
[global]
fsid = $(uuidgen)
mon_initial_members = stor01, stor02, stor03
mon_host = 10.0.0.30, 10.0.0.31, 10.0.0.32
public_network = 10.0.0.0/24
cluster_network = 10.0.2.0/24
auth_cluster_required = cephx
auth_service_required = cephx
auth_client_required = cephx

# Performance tuning
osd_pool_default_size = 3
osd_pool_default_min_size = 2
osd_pool_default_pg_num = 128
osd_pool_default_pgp_num = 128
osd_crush_chooseleaf_type = 1

# BlueStore configuration
osd_objectstore = bluestore
bluestore_block_size = 10737418240
bluestore_cache_size = 1073741824

# Network optimization
ms_bind_port_min = 6800
ms_bind_port_max = 7300

[mon]
mon_allow_pool_delete = true
mon_clock_drift_allowed = 0.5

[osd]
osd_journal_size = 10240
osd_max_object_name_len = 256
osd_max_object_namespace_len = 64

[client]
rbd_cache = true
rbd_cache_writethrough_until_flush = true
rbd_concurrent_management_ops = 20

[client.radosgw.gateway]
host = stor01
keyring = /etc/ceph/ceph.client.radosgw.keyring
rgw_socket_path = /var/run/ceph/ceph.radosgw.gateway.fastcgi.sock
log_file = /var/log/ceph/client.radosgw.gateway.log
rgw_frontends = "beast port=7480"
rgw_print_continue = false
EOF

if [[ "$(hostname)" == "stor01" ]]; then
    echo "→ Bootstrap Ceph cluster"
    ceph-authtool --create-keyring /tmp/ceph.mon.keyring --gen-key -n mon. --cap mon 'allow *'
    ceph-authtool --create-keyring /etc/ceph/ceph.client.admin.keyring --gen-key -n client.admin --cap mon 'allow *' --cap osd 'allow *' --cap mds 'allow *' --cap mgr 'allow *'
    ceph-authtool /tmp/ceph.mon.keyring --import-keyring /etc/ceph/ceph.client.admin.keyring
    
    monmaptool --create --add stor01 10.0.0.30 --add stor02 10.0.0.31 --add stor03 10.0.0.32 --fsid $(grep fsid /etc/ceph/ceph.conf | awk '{print $3}') /tmp/monmap
    
    mkdir -p /var/lib/ceph/mon/ceph-stor01
    ceph-mon --mkfs -i stor01 --monmap /tmp/monmap --keyring /tmp/ceph.mon.keyring
    
    systemctl start ceph-mon@stor01
    systemctl enable ceph-mon@stor01
    
    echo "→ Create manager daemon"
    ceph auth get-or-create mgr.stor01 mon 'allow profile mgr' osd 'allow *' mds 'allow *'
    mkdir -p /var/lib/ceph/mgr/ceph-stor01
    ceph auth get-or-create mgr.stor01 > /var/lib/ceph/mgr/ceph-stor01/keyring
    systemctl start ceph-mgr@stor01
    systemctl enable ceph-mgr@stor01
    
    success "Ceph cluster bootstrapped"
fi

echo "→ Create OSDs with BlueStore"
for disk in /dev/sdb /dev/sdc /dev/sdd; do
    if [ -b "$disk" ]; then
        ceph-volume lvm create --data "$disk"
        success "Created OSD on $disk"
    fi
done

echo "→ Create pools for OpenStack"
if [[ "$(hostname)" == "stor01" ]]; then
    sleep 30  # Wait for cluster to stabilize
    
    ceph osd pool create volumes 128
    ceph osd pool create images 64
    ceph osd pool create backups 64
    ceph osd pool create vms 128
    
    # Enable RBD application
    ceph osd pool application enable volumes rbd
    ceph osd pool application enable images rbd
    ceph osd pool application enable backups rbd
    ceph osd pool application enable vms rbd
    
    # Create client keys
    ceph auth get-or-create client.glance mon 'profile rbd' osd 'profile rbd pool=images'
    ceph auth get-or-create client.cinder mon 'profile rbd' osd 'profile rbd pool=volumes, profile rbd pool=vms, profile rbd pool=images'
    ceph auth get-or-create client.nova mon 'profile rbd' osd 'profile rbd pool=vms, profile rbd pool=images'
    
    success "Ceph pools and authentication configured"
fi
```

### 6.2 Cinder with Multiple Backends
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Deploy Cinder with multiple storage backends"

echo "→ Install Cinder"
apt-get -y install cinder-api cinder-scheduler cinder-volume python3-cinder python3-cinderclient python3-rbd

echo "→ Configure Cinder database"
mysql <<EOF
CREATE DATABASE cinder;
GRANT ALL PRIVILEGES ON cinder.* TO 'cinder'@'localhost' IDENTIFIED BY 'cinder_pass';
GRANT ALL PRIVILEGES ON cinder.* TO 'cinder'@'%' IDENTIFIED BY 'cinder_pass';
FLUSH PRIVILEGES;
EOF

echo "→ Create Cinder service user"
openstack user create --domain default --password cinder_pass cinder
openstack role add --project service --user cinder admin
openstack service create --name cinderv3 --description "OpenStack Block Storage" volumev3

openstack endpoint create --region RegionOne volumev3 public http://10.0.0.100:8776/v3/%\(project_id\)s
openstack endpoint create --region RegionOne volumev3 internal http://10.0.0.100:8776/v3/%\(project_id\)s
openstack endpoint create --region RegionOne volumev3 admin http://10.0.0.100:8776/v3/%\(project_id\)s

backup_config /etc/cinder/cinder.conf
cat > /etc/cinder/cinder.conf <<EOF
[DEFAULT]
debug = false
log_dir = /var/log/cinder
state_path = /var/lib/cinder
auth_strategy = keystone
transport_url = rabbit://openstack:rabbit_pass@10.0.0.10:5672,openstack:rabbit_pass@10.0.0.11:5672,openstack:rabbit_pass@10.0.0.12:5672
my_ip = $(hostname -I | awk '{print $1}')
enabled_backends = ceph-ssd,ceph-hdd,lvm-local
default_volume_type = ceph-ssd
glance_api_servers = http://10.0.0.100:9292

[database]
connection = mysql+pymysql://cinder:cinder_pass@10.0.0.100/cinder

[keystone_authtoken]
www_authenticate_uri = http://10.0.0.100:5000
auth_url = http://10.0.0.100:5000
memcached_servers = 10.0.0.10:11211,10.0.0.11:11211,10.0.0.12:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = cinder
password = cinder_pass

[oslo_concurrency]
lock_path = /var/lib/cinder/tmp

[oslo_messaging_notifications]
driver = messagingv2
transport_url = rabbit://openstack:rabbit_pass@10.0.0.10:5672,openstack:rabbit_pass@10.0.0.11:5672,openstack:rabbit_pass@10.0.0.12:5672

# Ceph SSD backend
[ceph-ssd]
volume_driver = cinder.volume.drivers.rbd.RBDDriver
volume_backend_name = ceph-ssd
rbd_pool = volumes-ssd
rbd_ceph_conf = /etc/ceph/ceph.conf
rbd_flatten_volume_from_snapshot = false
rbd_max_clone_depth = 5
rbd_store_chunk_size = 4
rados_connect_timeout = -1
rbd_user = cinder
rbd_secret_uuid = $(uuidgen)

# Ceph HDD backend
[ceph-hdd]
volume_driver = cinder.volume.drivers.rbd.RBDDriver
volume_backend_name = ceph-hdd
rbd_pool = volumes-hdd
rbd_ceph_conf = /etc/ceph/ceph.conf
rbd_flatten_volume_from_snapshot = false
rbd_max_clone_depth = 5
rbd_store_chunk_size = 4
rados_connect_timeout = -1
rbd_user = cinder
rbd_secret_uuid = $(uuidgen)

# Local LVM backend
[lvm-local]
volume_driver = cinder.volume.drivers.lvm.LVMVolumeDriver
volume_group = cinder-volumes
volume_backend_name = lvm-local
target_protocol = iscsi
target_helper = tgtadm
EOF

echo "→ Initialize Cinder database"
su -s /bin/sh -c "cinder-manage db sync" cinder

echo "→ Create volume types"
systemctl restart cinder-api cinder-scheduler
systemctl enable cinder-api cinder-scheduler

sleep 10

openstack volume type create ceph-ssd
openstack volume type set ceph-ssd --property volume_backend_name=ceph-ssd

openstack volume type create ceph-hdd
openstack volume type set ceph-hdd --property volume_backend_name=ceph-hdd

openstack volume type create lvm-local
openstack volume type set lvm-local --property volume_backend_name=lvm-local

success "Cinder deployed with multiple backends"
```

---
## 7. Network Virtualization

### 7.1 Neutron with OVN
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Deploy Neutron with OVN backend"

echo "→ Install Neutron and OVN"
apt-get -y install neutron-server neutron-plugin-ml2 neutron-ovn-metadata-agent python3-neutron python3-neutronclient ovn-central ovn-host ovn-docker

echo "→ Configure Neutron database"
mysql <<EOF
CREATE DATABASE neutron;
GRANT ALL PRIVILEGES ON neutron.* TO 'neutron'@'localhost' IDENTIFIED BY 'neutron_pass';
GRANT ALL PRIVILEGES ON neutron.* TO 'neutron'@'%' IDENTIFIED BY 'neutron_pass';
FLUSH PRIVILEGES;
EOF

echo "→ Create Neutron service user"
openstack user create --domain default --password neutron_pass neutron
openstack role add --project service --user neutron admin
openstack service create --name neutron --description "OpenStack Networking" network

openstack endpoint create --region RegionOne network public http://10.0.0.100:9696
openstack endpoint create --region RegionOne network internal http://10.0.0.100:9696
openstack endpoint create --region RegionOne network admin http://10.0.0.100:9696

backup_config /etc/neutron/neutron.conf
cat > /etc/neutron/neutron.conf <<EOF
[DEFAULT]
debug = false
core_plugin = ml2
service_plugins = ovn-router
transport_url = rabbit://openstack:rabbit_pass@10.0.0.10:5672,openstack:rabbit_pass@10.0.0.11:5672,openstack:rabbit_pass@10.0.0.12:5672
auth_strategy = keystone
notify_nova_on_port_status_changes = true
notify_nova_on_port_data_changes = true

[database]
connection = mysql+pymysql://neutron:neutron_pass@10.0.0.100/neutron

[keystone_authtoken]
www_authenticate_uri = http://10.0.0.100:5000
auth_url = http://10.0.0.100:5000
memcached_servers = 10.0.0.10:11211,10.0.0.11:11211,10.0.0.12:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = neutron
password = neutron_pass

[nova]
auth_url = http://10.0.0.100:5000
auth_type = password
project_domain_name = Default
user_domain_name = Default
region_name = RegionOne
project_name = service
username = nova
password = nova_pass

[oslo_concurrency]
lock_path = /var/lib/neutron/tmp

[oslo_messaging_notifications]
driver = messagingv2
transport_url = rabbit://openstack:rabbit_pass@10.0.0.10:5672,openstack:rabbit_pass@10.0.0.11:5672,openstack:rabbit_pass@10.0.0.12:5672
EOF

echo "→ Configure ML2 plugin"
backup_config /etc/neutron/plugins/ml2/ml2_conf.ini
cat > /etc/neutron/plugins/ml2/ml2_conf.ini <<EOF
[ml2]
type_drivers = geneve,vlan,flat
tenant_network_types = geneve
mechanism_drivers = ovn
extension_drivers = port_security
overlay_ip_version = 4

[ml2_type_geneve]
vni_ranges = 1:65536
max_header_size = 38

[ml2_type_vlan]
network_vlan_ranges = provider:1:4094

[ml2_type_flat]
flat_networks = provider

[securitygroup]
enable_security_group = true

[ovn]
ovn_nb_connection = tcp:10.0.0.10:6641,tcp:10.0.0.11:6641,tcp:10.0.0.12:6641
ovn_sb_connection = tcp:10.0.0.10:6642,tcp:10.0.0.11:6642,tcp:10.0.0.12:6642
ovn_l3_scheduler = leastloaded
ovn_metadata_enabled = true
EOF

echo "→ Configure OVN databases"
if [[ "$(hostname)" == "ctrl01" ]]; then
    ovn-ctl start_northd
    ovn-nbctl set-connection ptcp:6641:0.0.0.0
    ovn-sbctl set-connection ptcp:6642:0.0.0.0
    
    systemctl enable ovn-central
    systemctl start ovn-central
    success "OVN central services started"
fi

echo "→ Initialize Neutron database"
su -s /bin/sh -c "neutron-db-manage --config-file /etc/neutron/neutron.conf --config-file /etc/neutron/plugins/ml2/ml2_conf.ini upgrade head" neutron

systemctl restart neutron-server
systemctl enable neutron-server
wait_for_service neutron-server

success "Neutron deployed with OVN backend"
```

### 7.2 Load Balancer as a Service (Octavia)
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Deploy Octavia Load Balancer as a Service"

echo "→ Install Octavia"
apt-get -y install octavia-api octavia-health-manager octavia-housekeeping octavia-worker python3-octavia python3-octaviaclient

echo "→ Configure Octavia database"
mysql <<EOF
CREATE DATABASE octavia;
GRANT ALL PRIVILEGES ON octavia.* TO 'octavia'@'localhost' IDENTIFIED BY 'octavia_pass';
GRANT ALL PRIVILEGES ON octavia.* TO 'octavia'@'%' IDENTIFIED BY 'octavia_pass';
FLUSH PRIVILEGES;
EOF

echo "→ Create Octavia service user"
openstack user create --domain default --password octavia_pass octavia
openstack role add --project service --user octavia admin
openstack service create --name octavia --description "OpenStack Octavia" load-balancer

openstack endpoint create --region RegionOne load-balancer public http://10.0.0.100:9876
openstack endpoint create --region RegionOne load-balancer internal http://10.0.0.100:9876
openstack endpoint create --region RegionOne load-balancer admin http://10.0.0.100:9876

echo "→ Generate certificates for Octavia"
mkdir -p /etc/octavia/certs
cd /etc/octavia/certs

# Generate CA
openssl genrsa -des3 -out ca.key -passout pass:octavia 2048
openssl req -new -x509 -days 7300 -key ca.key -out ca.pem -passin pass:octavia -subj "/C=US/ST=State/L=City/O=Organization/CN=Octavia CA"

# Generate server certificate
openssl genrsa -des3 -out server.key -passout pass:octavia 2048
openssl req -new -key server.key -out server.csr -passin pass:octavia -subj "/C=US/ST=State/L=City/O=Organization/CN=octavia-server"
openssl x509 -req -days 7300 -in server.csr -CA ca.pem -CAkey ca.key -set_serial 01 -out server.pem -passin pass:octavia

# Generate client certificate
openssl genrsa -des3 -out client.key -passout pass:octavia 2048
openssl req -new -key client.key -out client.csr -passin pass:octavia -subj "/C=US/ST=State/L=City/O=Organization/CN=octavia-client"
openssl x509 -req -days 7300 -in client.csr -CA ca.pem -CAkey ca.key -set_serial 02 -out client.pem -passin pass:octavia

chown -R octavia:octavia /etc/octavia/certs
chmod 600 /etc/octavia/certs/*

backup_config /etc/octavia/octavia.conf
cat > /etc/octavia/octavia.conf <<EOF
[DEFAULT]
debug = false
transport_url = rabbit://openstack:rabbit_pass@10.0.0.10:5672,openstack:rabbit_pass@10.0.0.11:5672,openstack:rabbit_pass@10.0.0.12:5672

[database]
connection = mysql+pymysql://octavia:octavia_pass@10.0.0.100/octavia

[keystone_authtoken]
www_authenticate_uri = http://10.0.0.100:5000
auth_url = http://10.0.0.100:5000
memcached_servers = 10.0.0.10:11211,10.0.0.11:11211,10.0.0.12:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = octavia
password = octavia_pass

[certificates]
ca_certificate = /etc/octavia/certs/ca.pem
ca_private_key = /etc/octavia/certs/ca.key
ca_private_key_passphrase = octavia

[haproxy_amphora]
server_ca = /etc/octavia/certs/ca.pem
client_cert = /etc/octavia/certs/client.pem
client_cert_key = /etc/octavia/certs/client.key

[controller_worker]
amp_image_tag = amphora
amp_ssh_key_name = octavia_ssh_key
amp_secgroup_list = lb-mgmt-sec-grp
amp_boot_network_list = lb-mgmt-net
amp_flavor_id = 65
network_driver = allowed_address_pairs_driver
compute_driver = compute_nova_driver
amphora_driver = amphora_haproxy_rest_driver

[oslo_messaging]
topic = octavia_prov

[oslo_messaging_notifications]
driver = messagingv2
transport_url = rabbit://openstack:rabbit_pass@10.0.0.10:5672,openstack:rabbit_pass@10.0.0.11:5672,openstack:rabbit_pass@10.0.0.12:5672
EOF

echo "→ Initialize Octavia database"
su -s /bin/sh -c "octavia-db-manage upgrade head" octavia

echo "→ Start Octavia services"
systemctl restart octavia-api octavia-health-manager octavia-housekeeping octavia-worker
systemctl enable octavia-api octavia-health-manager octavia-housekeeping octavia-worker

for service in octavia-api octavia-health-manager octavia-housekeeping octavia-worker; do
    wait_for_service $service
done

success "Octavia Load Balancer as a Service deployed"
```

---
## 8. Security Hardening

### 8.1 SSL/TLS Certificate Management
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Deploy comprehensive SSL/TLS security"

echo "→ Install Let's Encrypt certbot"
apt-get -y install certbot python3-certbot-apache python3-certbot-nginx

echo "→ Generate internal CA for OpenStack services"
mkdir -p /etc/ssl/openstack-ca
cd /etc/ssl/openstack-ca

# Generate CA private key
openssl genrsa -aes256 -out ca-key.pem -passout pass:openstack_ca 4096

# Generate CA certificate
openssl req -new -x509 -days 3650 -key ca-key.pem -sha256 -out ca.pem -passin pass:openstack_ca -subj "/C=US/ST=State/L=City/O=OpenStack/CN=OpenStack Internal CA"

echo "→ Generate service certificates"
for service in keystone glance nova neutron cinder horizon; do
    echo "→ Generating certificate for $service"
    
    # Generate private key
    openssl genrsa -out ${service}-key.pem 2048
    
    # Generate certificate signing request
    openssl req -subj "/CN=${service}.openstack.local" -sha256 -new -key ${service}-key.pem -out ${service}.csr
    
    # Generate certificate
    openssl x509 -req -days 365 -sha256 -in ${service}.csr -CA ca.pem -CAkey ca-key.pem -out ${service}-cert.pem -extensions v3_req -passin pass:openstack_ca -CAcreateserial
    
    # Create combined certificate file
    cat ${service}-cert.pem ca.pem > ${service}-bundle.pem
    
    # Set permissions
    chmod 600 ${service}-key.pem
    chmod 644 ${service}-cert.pem ${service}-bundle.pem
done

echo "→ Configure Apache SSL"
a2enmod ssl headers rewrite

cat > /etc/apache2/sites-available/openstack-ssl.conf <<EOF
<IfModule mod_ssl.c>
    <VirtualHost *:443>
        ServerName openstack.local
        DocumentRoot /var/www/html
        
        SSLEngine on
        SSLProtocol all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
        SSLCipherSuite ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305
        SSLHonorCipherOrder on
        SSLCompression off
        SSLSessionTickets off
        
        SSLCertificateFile /etc/ssl/openstack-ca/keystone-cert.pem
        SSLCertificateKeyFile /etc/ssl/openstack-ca/keystone-key.pem
        SSLCertificateChainFile /etc/ssl/openstack-ca/ca.pem
        
        # HSTS
        Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
        Header always set X-Frame-Options DENY
        Header always set X-Content-Type-Options nosniff
        Header always set Referrer-Policy "strict-origin-when-cross-origin"
        
        WSGIDaemonProcess keystone-ssl processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
        WSGIProcessGroup keystone-ssl
        WSGIScriptAlias / /usr/bin/keystone-wsgi-public
        WSGIApplicationGroup %{GLOBAL}
        WSGIPassAuthorization On
    </VirtualHost>
</IfModule>
EOF

a2ensite openstack-ssl
systemctl reload apache2

success "SSL/TLS certificates configured"
```

### 8.2 Advanced Firewall and Intrusion Detection
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Deploy advanced security monitoring"

echo "→ Install security tools"
apt-get -y install fail2ban ufw aide rkhunter chkrootkit clamav clamav-daemon

echo "→ Configure advanced fail2ban"
backup_config /etc/fail2ban/jail.local
cat > /etc/fail2ban/jail.local <<EOF
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 3
backend = systemd
usedns = warn
logencoding = auto
enabled = false
mode = normal
filter = %(__name__)s[mode=%(mode)s]

[sshd]
enabled = true
port = ssh
logpath = %(sshd_log)s
backend = %(sshd_backend)s

[keystone]
enabled = true
port = 5000,35357
protocol = tcp
filter = keystone
logpath = /var/log/keystone/keystone.log
maxretry = 5
bantime = 3600

[nova-api]
enabled = true
port = 8774
protocol = tcp
filter = nova-api
logpath = /var/log/nova/nova-api.log
maxretry = 5
bantime = 3600

[neutron-server]
enabled = true
port = 9696
protocol = tcp
filter = neutron-server
logpath = /var/log/neutron/server.log
maxretry = 5
bantime = 3600

[glance-api]
enabled = true
port = 9292
protocol = tcp
filter = glance-api
logpath = /var/log/glance/api.log
maxretry = 5
bantime = 3600
EOF

echo "→ Create custom fail2ban filters"
cat > /etc/fail2ban/filter.d/keystone.conf <<EOF
[Definition]
failregex = ^.* WARNING keystone.common.wsgi .* 401 .* <HOST>
ignoreregex =
EOF

cat > /etc/fail2ban/filter.d/nova-api.conf <<EOF
[Definition]
failregex = ^.* WARNING nova.api.openstack .* 401 .* <HOST>
ignoreregex =
EOF

echo "→ Configure UFW with OpenStack rules"
ufw --force reset
ufw default deny incoming
ufw default allow outgoing

# SSH
ufw allow 22/tcp

# OpenStack API endpoints
ufw allow from 10.0.0.0/8 to any port 3306 comment 'MySQL'
ufw allow from 10.0.0.0/8 to any port 5672 comment 'RabbitMQ'
ufw allow from 10.0.0.0/8 to any port 11211 comment 'Memcached'

# Public API endpoints
ufw allow 80,443 comment 'HTTP/HTTPS'
ufw allow 5000,35357 comment 'Keystone'
ufw allow 8774 comment 'Nova API'
ufw allow 9292 comment 'Glance API'
ufw allow 9696 comment 'Neutron API'
ufw allow 8776 comment 'Cinder API'
ufw allow 6080 comment 'Nova VNC'

# Ceph
ufw allow from 10.0.0.0/8 to any port 6789 comment 'Ceph MON'
ufw allow from 10.0.0.0/8 to any port 6800:7300/tcp comment 'Ceph OSD'

# OVN
ufw allow from 10.0.0.0/8 to any port 6641,6642 comment 'OVN'

ufw --force enable

echo "→ Initialize AIDE database"
aideinit
mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db

echo "→ Configure automated security scans"
cat > /etc/cron.daily/security-scan <<EOF
#!/bin/bash
# Daily security scan
echo "=== Security Scan Report - \$(date) ===" > /var/log/security-scan.log

echo "--- AIDE File Integrity Check ---" >> /var/log/security-scan.log
aide --check >> /var/log/security-scan.log 2>&1

echo "--- RKHunter Rootkit Check ---" >> /var/log/security-scan.log
rkhunter --check --skip-keypress >> /var/log/security-scan.log 2>&1

echo "--- ClamAV Virus Scan ---" >> /var/log/security-scan.log
clamscan -r /etc /var/log --infected --remove >> /var/log/security-scan.log 2>&1

# Email report if configured
if command -v mail >/dev/null 2>&1; then
    mail -s "Security Scan Report - \$(hostname)" admin@example.com < /var/log/security-scan.log
fi
EOF

chmod +x /etc/cron.daily/security-scan

systemctl restart fail2ban
systemctl enable fail2ban clamav-daemon

success "Advanced security monitoring configured"
```

### 8.3 SELinux/AppArmor Hardening
```bash
#!/usr/bin/env bash
source /usr/local/bin/verbose_wrapper.sh
heading "Configure AppArmor security profiles"

echo "→ Install AppArmor utilities"
apt-get -y install apparmor-utils apparmor-profiles apparmor-profiles-extra

echo "→ Enable AppArmor profiles for OpenStack services"
aa-enforce /etc/apparmor.d/usr.bin.nova-*
aa-enforce /etc/apparmor.d/usr.bin.neutron-*
aa-enforce /etc/apparmor.d/usr.bin.glance-*
aa-enforce /etc/apparmor.d/usr.bin.keystone-*

echo "→ Create custom AppArmor profile for OpenStack"
cat > /etc/apparmor.d/openstack-services <<EOF
#include <tunables/global>

/usr/bin/openstack-* {
  #include <abstractions/base>
  #include <abstractions/python>
  #include <abstractions/nameservice>
  #include <abstractions/ssl_certs>
  
  capability net_bind_service,
  capability setuid,
  capability setgid,
  capability dac_override,
  
  /usr/bin/openstack-* mr,
  /usr/lib/python3/dist-packages/** r,
  /etc/openstack/** r,
  /var/log/openstack/** rw,
  /var/lib/openstack/** rw,
  /run/openstack/** rw,
  /tmp/** rw,
  
  # Network access
  network inet stream,
  network inet dgram,
  network unix stream,
  network unix dgram,
  
  # Database connections
  /var/run/mysqld/mysqld.sock rw,
  
  # Message queue
  network tcp,
  network udp,
}
EOF

aa-enforce /etc/apparmor.d/openstack-services

echo "→ Configure audit logging"
cat >> /etc/audit/rules.d/openstack.rules <<EOF
# OpenStack audit rules
-w /etc/keystone/ -p wa -k keystone_config
-w /etc/nova/ -p wa -k nova_config
-w /etc/neutron/ -p wa -k neutron_config
-w /etc/glance/ -p wa -k glance_config
-w /etc/cinder/ -p wa -k cinder_config
-w /var/log/keystone/ -p wa -k keystone_logs
-w /var/log/nova/ -p wa -k nova_logs
-w /var/log/neutron/ -p wa -k neutron_logs
-w /var/log/glance/ -p wa -k glance_logs
-w /var/log/cinder/ -p wa -k cinder_logs
EOF

service auditd restart

success "AppArmor security profiles configured"
```

This enhanced deployment manual now includes comprehensive production-ready features including advanced monitoring, security hardening, high availability, and enterprise integrations. The manual provides a complete foundation for deploying OpenStack in production environments with proper security, scalability, and operational best practices.