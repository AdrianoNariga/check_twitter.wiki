## Preparando ambiente:
### Instalando dependencias
#### Debian
```shell
-> apt install libsasl2-dev libldap2-dev libssl-dev \
         python-dev build-essential python-virtualenv \
         python-pip libssl-dev sshpass -y
```
#### Ubuntu
```shell
-> add-apt-repository universe -y
-> add-apt-repository -y \
        "deb http://archive.ubuntu.com/ubuntu $(lsb_release -sc) universe"
-> apt update
-> apt install libsasl2-dev libldap2-dev libssl-dev \
         python-dev build-essential python3-venv \
         libffi-dev python3-pip libssl-dev sshpass -y
```
#### CentOS
```shell
-> yum install epel-release -y
-> yum install \
        python-virtualenv python-pip \
        python-devel gcc gcc-c++ make \
        cmake python-simplejson openssl-devel \
        libffi libffi-devel pyOpenSSL pycryptopp \
        libselinux-python python2 python-simplejson \
        python-devel openldap-devel -y
```
### Atualizando pip do Sistama Operacional
```shell
-> pip install --upgrade pip
```
### Criando virtualenv para instalar o Ansible
```shell
-> virtualenv $HOME/venvs/ansible2.8
```
### Carregando virtualenv e instalando pacotes
```shell
-> source $HOME/venvs/ansible2.8/bin/activate
-> pip install --upgrade pip
-> pip install --upgrade \
        setuptools paramiko requests PyYAML Jinja2 httplib2 \
        six markupsafe ecdsa shade apache-libcloud \
        boto PyOpenSSL python-ldap sklearn joblib pyparsing \
        wrapt debtcollector pytz debtcollector monotonic \
        netaddr shade functools32 python-openstackclient \
        python-neutronclient ansible==2.8.3
```