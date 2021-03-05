# インストール手順

```
sudo yum update -y
sudo yum upgrade -y

sudo yum remove docker docker-client docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate docker-engine

sudo yum install -y yum-utils device-mapper-persistent-data lvm2
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install -y docker-ce docker-ce-cli containerd.io

sudo systemctl start docker
sudo systemctl enable docker

sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
sudo usermod -aG docker $USER

docker --version
docker-compose -v
```

# provision

Vagrantを作り直す度に実行するのは時間が勿体ないので、provisionで効率化  
ついでにDocker-Compose関連もアップロード

```
Vagrant.configure("2") do |config|
  # Every Vagrant development environment requires a box. You can search for
  # boxes at https://vagrantcloud.com/search.
  config.vm.box = "centos/7"

  # Enable provisioning with a shell script. Additional provisioners such as
  # Ansible, Chef, Docker, Puppet and Salt are also available. Please see the
  # documentation for more information about their specific syntax and use.
  # 【Virtual Machine】
  config.vm.provision :shell, privileged: false, path: "bootstrap/vm_docker.sh"

  # 【Upload File】
  config.vm.provision "file", source: "./docker", destination: "$HOME/docker"
end
```

# Repository
[Vagrant-Docker-PostgreSQL-DBeaver](https://github.com/kurosawa-kuro/Vagrant-Docker-PostgreSQL-DBeaver)

# 起動方法

```
vagrant up --provision
vagrant ssh
```

[PowerShellでVagrantを制御](https://github.com/kurosawa-kuro/Vagrant-Docker-PostgreSQL-DBeaver/wiki/PowerShell%E3%81%A7Vagrant%E3%82%92%E5%88%B6%E5%BE%A1)
