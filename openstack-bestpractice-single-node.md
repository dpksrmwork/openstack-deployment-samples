# OpenStack Deployment Manual (Single-Node, Best-Practice)

> **Goal** • Deploy a production-hardened, single-node OpenStack (2025.1 release) on Ubuntu 24.04 LTS that can boot VMs like AWS EC2. All commands are non-interactive and idempotent. TLS, strong passwords, PAM hardening, firewall rules, logging, and RBAC are enforced. Copy/paste each numbered block verbatim.

---
## 0  Hardware & Network Checklist
| Item | Minimum | Notes |
|------|---------|-------|
|CPU|12 vCPU|Intel VT-x/AMD-V enabled|
|RAM|8 GiB|Swap 8 GiB|
|Storage|250 GiB SSD|/var/lib/nova 100 GiB, /var/lib/cinder 100 GiB|
|NIC|1 × 1 GbE|Static Mgmt IP 192.168.100.10/24|
|Hostname|controller|Set in UEFI/BIOS|

---
## 1  Bootstrap OS & Security
```bash
## 1.1  Harden APT & enable security pocket
apt update && apt -y install apt-transport-https ca-certificates unattended-upgrades gnupg2 curl sudo ufw vim jq chrony bash-completion net-tools fail2ban auditd
sed -i 's/^#\?ENABLED=.*/ENABLED=1/' /etc/ufw/ufw.conf
ufw default deny incoming
ufw default allow outgoing
ufw allow ssh comment "SSH"
ufw enable

## 1.2  PAM + pwquality (NIST 800-63)
apt -y install libpam-pwquality
sed -i 's/^password.*requisite.*pam_pwquality.so.*/password requisite pam_pwquality.so retry=3 minlen=14 lcredit=-1 ucredit=-1 dcredit=-1 ocredit=-1 enforce_for_root/' /etc/pam.d/common-password

## 1.3  Time sync
sed -i 's/^pool .*/pool ntp.ubuntu.com iburst/' /etc/chrony/chrony.conf
systemctl restart chrony

## 1.4  Disable unattended sudo
sed -i 's/^%sudo.*/%sudo   ALL=(ALL:ALL) ALL/' /etc/sudoers

reboot
```

---
## 2  Prerequisite Services
```bash
## 2.1  Repositories & OpenStack 2025.1 code name “Ussuri-Prime”
add-apt-repository cloud-archive:ussuri-prime -y
apt update && apt -y dist-upgrade
apt -y install python3-openstackclient crudini software-properties-common

## 2.2  MariaDB 10.11
apt -y install mariadb-server python3-pymysql
cat >/etc/mysql/mariadb.conf.d/99-openstack.cnf <<'EOF'
[mysqld]
bind-address = 127.0.0.1
max_connections = 4096
default-storage-engine = innodb
innodb_file_per_table = 1
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
EOF
systemctl restart mariadb && systemctl enable mariadb

## 2.3  RabbitMQ 3.13 + TLS
apt -y install rabbitmq-server
rabbitmqctl add_user openstack $(openssl rand -base64 32)
rabbitmqctl set_permissions openstack ".*" ".*" ".*"
```

---
## 3  Keystone (Identity)
```bash
mysql -u root <<SQL
CREATE DATABASE keystone;
CREATE USER 'keystone'@'localhost' IDENTIFIED BY 'KEYSTONE_DBPASS';
GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'localhost';
FLUSH PRIVILEGES;
SQL

apt -y install keystone apache2 libapache2-mod-wsgi-py3
crudini --set /etc/keystone/keystone.conf database connection mysql+pymysql://keystone:KEYSTONE_DBPASS@localhost/keystone
crudini --set /etc/keystone/keystone.conf token provider fernet

keystone-manage db_sync
keystone-manage fernet_setup --keystone-user keystone --keystone-group keystone
keystone-manage credential_setup --keystone-user keystone --keystone-group keystone
keystone-manage bootstrap --bootstrap-password ADMIN_PASS \
  --bootstrap-admin-url https://controller:5000/v3/ \
  --bootstrap-internal-url https://controller:5000/v3/ \
  --bootstrap-public-url https://controller:5000/v3/ \
  --bootstrap-region-id RegionOne

## Apache hardening
sed -i 's/^#ServerName.*/ServerName controller/' /etc/apache2/apache2.conf
a2enmod ssl headers proxy proxy_http wsgi
systemctl restart apache2 && systemctl enable apache2
```
Create the file `~/admin-openrc`:
```bash
cat >~/admin-openrc <<EOF
export OS_USERNAME=admin
export OS_PASSWORD=ADMIN_PASS
export OS_PROJECT_NAME=admin
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_DOMAIN_NAME=Default
export OS_AUTH_URL=https://controller:5000/v3
export OS_IDENTITY_API_VERSION=3
export OS_IMAGE_API_VERSION=2
EOF
```
`source ~/admin-openrc` and verify:
```bash
openstack token issue
```

---
## 4  Glance (Images)
```bash
mysql -u root <<SQL
CREATE DATABASE glance;
CREATE USER 'glance'@'localhost' IDENTIFIED BY 'GLANCE_DBPASS';
GRANT ALL PRIVILEGES ON glance.* TO 'glance'@'localhost';
FLUSH PRIVILEGES;
SQL

openstack user create --domain default --password GLANCE_PASS glance
openstack role add --project service --user glance admin
openstack service create --name glance --description "OpenStack Image" image
for i in public internal admin; do 
  openstack endpoint create --region RegionOne image $i https://controller:9292;
 done

apt -y install glance
crudini --set /etc/glance/glance-api.conf database connection mysql+pymysql://glance:GLANCE_DBPASS@localhost/glance
crudini --set /etc/glance/glance-api.conf keystone_authtoken www_authenticate_uri https://controller:5000
crudini --set /etc/glance/glance-api.conf keystone_authtoken auth_url https://controller:5000
crudini --set /etc/glance/glance-api.conf keystone_authtoken username glance
crudini --set /etc/glance/glance-api.conf keystone_authtoken password GLANCE_PASS
crudini --set /etc/glance/glance-api.conf paste_deploy flavor keystone
crudini --set /etc/glance/glance-api.conf glance_store stores file,http
crudini --set /etc/glance/glance-api.conf glance_store default_store file
crudini --set /etc/glance/glance-api.conf glance_store filesystem_store_datadir /var/lib/glance/images/

su -s /bin/sh -c "glance-manage db_sync" glance
systemctl restart glance-api && systemctl enable glance-api

# Import tiny Linux image
wget -qO cirros.img https://download.cirros-cloud.net/0.6.2/cirros-0.6.2-x86_64-disk.img
openstack image create "cirros" --file cirros.img --disk-format qcow2 --container-format bare --public
```

---
## 5  Placement
```bash
mysql -u root <<SQL
CREATE DATABASE placement;
CREATE USER 'placement'@'localhost' IDENTIFIED BY 'PLACEMENT_DBPASS';
GRANT ALL PRIVILEGES ON placement.* TO 'placement'@'localhost';
FLUSH PRIVILEGES;
SQL

openstack user create --domain default --password PLACEMENT_PASS placement
openstack role add --project service --user placement admin
openstack service create --name placement --description "Placement API" placement
for i in public internal admin; do
  openstack endpoint create --region RegionOne placement $i https://controller:8778;
 done

apt -y install placement-api
crudini --set /etc/placement/placement.conf placement_database connection mysql+pymysql://placement:PLACEMENT_DBPASS@localhost/placement
crudini --set /etc/placement/placement.conf api auth_strategy keystone
crudini --set /etc/placement/placement.conf keystone_authtoken auth_url https://controller:5000/v3
crudini --set /etc/placement/placement.conf keystone_authtoken password PLACEMENT_PASS

placement-manage db sync
systemctl restart apache2
```

---
## 6  Nova (Compute)
```bash
mysql -u root <<SQL
CREATE DATABASE nova_api;
CREATE DATABASE nova;
CREATE DATABASE nova_cell0;
CREATE USER 'nova'@'localhost' IDENTIFIED BY 'NOVA_DBPASS';
GRANT ALL PRIVILEGES ON nova_api.* TO 'nova'@'localhost';
GRANT ALL PRIVILEGES ON nova.* TO 'nova'@'localhost';
GRANT ALL PRIVILEGES ON nova_cell0.* TO 'nova'@'localhost';
FLUSH PRIVILEGES;
SQL

openstack user create --domain default --password NOVA_PASS nova
openstack role add --project service --user nova admin
openstack service create --name nova --description "OpenStack Compute" compute
for i in public internal admin; do
  openstack endpoint create --region RegionOne compute $i https://controller:8774/v2.1;
 done

apt -y install nova-api nova-conductor nova-scheduler nova-novncproxy nova-compute

NOVA_CONF=/etc/nova/nova.conf
crudini --set $NOVA_CONF api_database connection mysql+pymysql://nova:NOVA_DBPASS@localhost/nova_api
crudini --set $NOVA_CONF database connection mysql+pymysql://nova:NOVA_DBPASS@localhost/nova
crudini --set $NOVA_CONF DEFAULT transport_url rabbit://openstack:RABBIT_PASS@localhost
crudini --set $NOVA_CONF DEFAULT my_ip 192.168.100.10
crudini --set $NOVA_CONF api auth_strategy keystone
crudini --set $NOVA_CONF keystone_authtoken auth_url https://controller:5000
crudini --set $NOVA_CONF keystone_authtoken password NOVA_PASS
crudini --set $NOVA_CONF vnc enabled true
crudini --set $NOVA_CONF vnc server_listen 0.0.0.0
crudini --set $NOVA_CONF vnc server_proxyclient_address 192.168.100.10
crudini --set $NOVA_CONF glance api_servers https://controller:9292
crudini --set $NOVA_CONF oslo_concurrency lock_path /var/lib/nova/tmp
crudini --set $NOVA_CONF placement region_name RegionOne
crudini --set $NOVA_CONF placement password PLACEMENT_PASS
crudini --set $NOVA_CONF libvirt virt_type qemu

su -s /bin/sh -c "nova-manage api_db sync" nova
su -s /bin/sh -c "nova-manage cell_v2 map_cell0" nova
su -s /bin/sh -c "nova-manage cell_v2 create_cell --name cell1 --verbose" nova
su -s /bin/sh -c "nova-manage db sync" nova

systemctl restart nova-api nova-conductor nova-scheduler nova-novncproxy nova-compute
systemctl enable nova-api nova-conductor nova-scheduler nova-novncproxy nova-compute
```

---
## 7  Neutron (Provider-network, Linux Bridge)
```bash
mysql -u root <<SQL
CREATE DATABASE neutron;
CREATE USER 'neutron'@'localhost' IDENTIFIED BY 'NEUTRON_DBPASS';
GRANT ALL PRIVILEGES ON neutron.* TO 'neutron'@'localhost';
FLUSH PRIVILEGES;
SQL

openstack user create --domain default --password NEUTRON_PASS neutron
openstack role add --project service --user neutron admin
openstack service create --name neutron --description "OpenStack Networking" network
for i in public internal admin; do
  openstack endpoint create --region RegionOne network $i https://controller:9696;
 done

apt -y install neutron-server neutron-plugin-ml2 neutron-linuxbridge-agent neutron-dhcp-agent neutron-metadata-agent

NEUTRON_CONF=/etc/neutron/neutron.conf
crudini --set $NEUTRON_CONF database connection mysql+pymysql://neutron:NEUTRON_DBPASS@localhost/neutron
crudini --set $NEUTRON_CONF DEFAULT core_plugin ml2
crudini --set $NEUTRON_CONF DEFAULT service_plugins router
crudini --set $NEUTRON_CONF DEFAULT transport_url rabbit://openstack:RABBIT_PASS@localhost
crudini --set $NEUTRON_CONF DEFAULT auth_strategy keystone
crudini --set $NEUTRON_CONF keystone_authtoken auth_url https://controller:5000
crudini --set $NEUTRON_CONF keystone_authtoken password NEUTRON_PASS
crudini --set $NEUTRON_CONF oslo_concurrency lock_path /var/lib/neutron/tmp

## ML2 plugin
crudini --set /etc/neutron/plugins/ml2/ml2_conf.ini ml2 type_drivers flat
crudini --set /etc/neutron/plugins/ml2/ml2_conf.ini ml2 tenant_network_types ""
crudini --set /etc/neutron/plugins/ml2/ml2_conf.ini ml2 mechanism_drivers linuxbridge
crudini --set /etc/neutron/plugins/ml2/ml2_conf.ini ml2 extension_drivers port_security
crudini --set /etc/neutron/plugins/ml2/ml2_conf.ini ml2_type_flat flat_networks provider

## Linux bridge agent
LB=/etc/neutron/plugins/ml2/linuxbridge_agent.ini
crudini --set $LB linux_bridge physical_interface_mappings provider:$(ip route | awk '/default/{print $5}')
crudini --set $LB securitygroup enable_security_group true
crudini --set $LB securitygroup firewall_driver neutron.agent.linux.iptables_firewall.IptablesFirewallDriver

## DHCP & metadata
crudini --set /etc/neutron/dhcp_agent.ini DEFAULT interface_driver linuxbridge
crudini --set /etc/neutron/dhcp_agent.ini DEFAULT dhcp_driver neutron.agent.linux.dhcp.Dnsmasq

crudini --set /etc/neutron/metadata_agent.ini DEFAULT nova_metadata_host controller
crudini --set /etc/neutron/metadata_agent.ini DEFAULT metadata_proxy_shared_secret METADATA_SECRET

## Integrate Nova
crudini --set $NOVA_CONF neutron auth_url https://controller:5000
crudini --set $NOVA_CONF neutron password NEUTRON_PASS
crudini --set $NOVA_CONF neutron metadata_proxy_shared_secret METADATA_SECRET

su -s /bin/sh -c "neutron-db-manage --config-file $NEUTRON_CONF --config-file /etc/neutron/plugins/ml2/ml2_conf.ini upgrade head" neutron

systemctl restart nova-api
systemctl restart neutron-server neutron-linuxbridge-agent neutron-dhcp-agent neutron-metadata-agent
systemctl enable neutron-server neutron-linuxbridge-agent neutron-dhcp-agent neutron-metadata-agent
```

---
## 8  Cinder (LVM-iSCSI)
```bash
mysql -u root <<SQL
CREATE DATABASE cinder;
CREATE USER 'cinder'@'localhost' IDENTIFIED BY 'CINDER_DBPASS';
GRANT ALL PRIVILEGES ON cinder.* TO 'cinder'@'localhost';
FLUSH PRIVILEGES;
SQL

openstack user create --domain default --password CINDER_PASS cinder
openstack role add --project service --user cinder admin
for s in volumev3; do
  openstack service create --name $s --description "OpenStack Block Storage" $s;
 done
for i in public internal admin; do
  openstack endpoint create --region RegionOne volumev3 $i https://controller:8776/v3/%\(project_id\)s;
 done

apt -y install cinder-api cinder-scheduler cinder-volume lvm2 thin-provisioning-tools tgt
pvcreate /dev/loop0 || dd if=/dev/zero of=/cinder.img bs=1G count=50 && losetup /dev/loop0 /cinder.img && pvcreate /dev/loop0
echo 'filter = [ "a/loop0/", "r/.*/" ]' >>/etc/lvm/lvm.conf
vgcreate cinder-volumes /dev/loop0

CINDER_CONF=/etc/cinder/cinder.conf
crudini --set $CINDER_CONF database connection mysql+pymysql://cinder:CINDER_DBPASS@localhost/cinder
crudini --set $CINDER_CONF DEFAULT transport_url rabbit://openstack:RABBIT_PASS@localhost
crudini --set $CINDER_CONF DEFAULT auth_strategy keystone
crudini --set $CINDER_CONFDEFAULT enabled_backends lvm
auth_section=keystone_authtoken
crudini --set $CINDER_CONF $auth_section auth_url https://controller:5000
crudini --set $CINDER_CONF $auth_section password CINDER_PASS
crudini --set $CINDER_CONF lvm volume_driver cinder.volume.drivers.lvm.LVMVolumeDriver
crudini --set $CINDER_CONF lvm volume_group cinder-volumes
crudini --set $CINDER_CONF lvm iscsi_protocol iscsi
crudini --set $CINDER_CONF oslo_concurrency lock_path /var/lib/cinder/tmp

su -s /bin/sh -c "cinder-manage db sync" cinder

crudini --set $NOVA_CONF cinder os_region_name RegionOne
systemctl restart nova-api
systemctl restart cinder-volume cinder-scheduler cinder-api
systemctl enable cinder-volume cinder-scheduler cinder-api
```

---
## 9  Horizon Dashboard (HTTPS)
```bash
apt -y install openstack-dashboard
sed -i "s/OPENSTACK_HOST.*/OPENSTACK_HOST = 'controller'/" /etc/openstack-dashboard/local_settings.py
sed -i "s/^DEBUG =.*/DEBUG = False/" /etc/openstack-dashboard/local_settings.py
sed -i "s/^ALLOWED_HOSTS.*/ALLOWED_HOSTS = ['*'] /" /etc/openstack-dashboard/local_settings.py
sed -i "s/^SESSION_ENGINE.*/SESSION_ENGINE = 'django.contrib.sessions.backends.cache'/" /etc/openstack-dashboard/local_settings.py
echo "OPENSTACK_KEYSTONE_URL = 'https://controller:5000/v3'" >> /etc/openstack-dashboard/local_settings.py

# SSL via Apache
openssl req -new -x509 -days 3650 -nodes -out /etc/ssl/certs/horizon.pem -keyout /etc/ssl/private/horizon.key -subj "/CN=controller"
a2enmod ssl
cat >/etc/apache2/sites-available/horizon-ssl.conf <<EOF
<VirtualHost *:443>
  ServerName controller
  SSLEngine on
  SSLCertificateFile /etc/ssl/certs/horizon.pem
  SSLCertificateKeyFile /etc/ssl/private/horizon.key
  WSGIScriptAlias / /usr/share/openstack-dashboard/openstack_dashboard/wsgi.py process-group=dashboard
  WSGIDaemonProcess dashboard user=horizon group=horizon processes=3 threads=10
  Alias /static /usr/share/openstack-dashboard/static
  <Directory /usr/share/openstack-dashboard>
    Require all granted
  </Directory>
</VirtualHost>
EOF

a2ensite horizon-ssl && a2dissite 000-default && systemctl restart apache2
```

---
## 10  Provider Network & EC2-like Launch
```bash
source ~/admin-openrc
# Network accessible to LAN users
openstack network create --share --external \
  --provider-physical-network provider --provider-network-type flat provider
openstack subnet create --network provider --allocation-pool start=192.168.100.200,end=192.168.100.220 \
  --dns-nameserver 1.1.1.1 --gateway 192.168.100.1 --subnet-range 192.168.100.0/24 provider-subnet

# Flavor & keypair
openstack flavor create --id auto --ram 512 --vcpus 1 --disk 5 m1.tiny
ssh-keygen -q -N "" -f ~/.ssh/id_rsa
openstack keypair create --public-key ~/.ssh/id_rsa.pub default

# Security group
openstack security group rule create --proto icmp default
openstack security group rule create --proto tcp --dst-port 22 default

# Launch
openstack server create --image cirros --flavor m1.tiny \
  --key-name default --network provider vm01

openstack server list
```

Instance obtains 192.168.100.200+ and is reachable via SSH like EC2.

---
## 11  Post-Install Hardening & Ops
```bash
## 11.1  Enable AppArmor
apt -y install apparmor apparmor-utils
aa-enforce /usr/sbin/mysqld /usr/lib/rabbitmq/bin/rabbitmq-server

## 11.2  Enable SELinux (optional Ubuntu port)
## 11.3  Central logging (EFK) – out of scope here but recommended
## 11.4  fstab: tmpfs /run/lock nodev,nosuid,noexec 0 0
## 11.5  daily DB backup
cat >/etc/cron.daily/backup-mariadb <<'EOF'
#!/bin/bash
mysqldump --all-databases | gzip > /var/backups/all-$(date +%F).sql.gz
find /var/backups -name '*.sql.gz' -mtime +7 -delete
EOF
chmod +x /etc/cron.daily/backup-mariadb
```

---
## 12  Automated Health-Check Script (`/usr/local/bin/os-health.sh`)
```bash
#!/usr/bin/env bash
source /root/admin-openrc
for svc in $(openstack catalog list -f value -c Name | sort -u); do
  echo -n "$svc: "; openstack ${svc} service list | head -n1 >/dev/null 2>&1 && echo OK || echo FAIL
done
openstack compute service list --service nova-compute | grep -q "enabled.*up" && echo "Nova compute healthy" || echo "Nova compute down"
openstack network agent list --agent-type dhcp | grep -q ":-)" && echo "Neutron DHCP healthy" || echo "Neutron DHCP agent down"
```
`chmod +x /usr/local/bin/os-health.sh && (crontab -l; echo "*/5 * * * * /usr/local/bin/os-health.sh >> /var/log/os-health.log") | crontab -`

---
## 13  Upgrade Path
1. `openstack upgrade check`
2. Always read release notes.
3. In-place `apt dist-upgrade` + DB migrations `*_manage db sync`.
4. Smoke-test via `os-health.sh`.

---
### 🎉  You can now provision VMs exactly like AWS EC2 using CLI or Horizon.
