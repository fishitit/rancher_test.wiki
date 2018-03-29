yum install -y yum-utils device-mapper-persistent-data  lvm2
yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
yum-config-manager --enable docker-ce-edge
yum makecache fast

yum install -y docker-ce-17.12.1.ce-1.el7.centos



groupadd docker
usermod -aG docker admin

#check version
docker version

docker info
#WARNING: bridge-nf-call-iptables is disabled
#WARNING: bridge-nf-call-ip6tables is disabled

tee -a /etc/sysctl.conf <<-EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sysctl -p

mkdir -p /etc/docker
touch /etc/docker/daemon.json
tee -a /etc/docker/daemon.json <<-EOF
{
  "registry-mirrors": ["https://rakp73hs.mirror.aliyuncs.com"]
}
EOF


systemctl enable docker
systemctl daemon-reload
service docker restart
