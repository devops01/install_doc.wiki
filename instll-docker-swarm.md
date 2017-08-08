# 安装docker-swarm
  - sudo yum -y remove docker docker-common container-selinux
  - sudo yum -y remove docker-selinux
  - mkdir -p /letv/downloads && cd /letv/downloads && wget https://yum.dockerproject.org/repo/main/centos/7/Packages/docker-engine-17.03.0.ce-1.
el7.centos.x86_64.rpm
  - sudo yum -y install docker-engine-17.03.0.ce-1.el7.centos.x86_64.rpm
  - sudo yum -y install docker-engine-17.03.0.ce-1.el7.centos.x86_64.rpm
  - sudo systemctl start docker
  - 