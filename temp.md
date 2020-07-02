# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|
  # The most common configuration options are documented and commented below.
  # For a complete reference, please see the online documentation at
  # https://docs.vagrantup.com.

  # Every Vagrant development environment requires a box. You can search for
  # boxes at https://vagrantcloud.com/search.
  config.vm.box = "ubuntu/xenial64"

  # Disable automatic box update checking. If you disable this, then
  # boxes will only be checked for updates when the user runs
  # `vagrant box outdated`. This is not recommended.
  # config.vm.box_check_update = false

  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine. In the example below,
  # accessing "localhost:8080" will access port 80 on the guest machine.
  # NOTE: This will enable public access to the opened port
  # config.vm.network "forwarded_port", guest: 80, host: 8080

  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine and only allow access
  # via 127.0.0.1 to disable public access
  # config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1"

  # Create a private network, which allows host-only access to the machine
  # using a specific IP.
  config.vm.network "private_network", ip: "192.168.33.10"

  # Create a public network, which generally matched to bridged network.
  # Bridged networks make the machine appear as another physical device on
  # your network.
  # config.vm.network "public_network"

  # Share an additional folder to the guest VM. The first argument is
  # the path on the host to the actual folder. The second argument is
  # the path on the guest to mount the folder. And the optional third
  # argument is a set of non-required options.
  # config.vm.synced_folder "../data", "/vagrant_data"

  # Provider-specific configuration so you can fine-tune various
  # backing providers for Vagrant. These expose provider-specific options.
  # Example for VirtualBox:
  #
  config.vm.provider "virtualbox" do |vb|
    # Display the VirtualBox GUI when booting the machine
    vb.gui = true

    # Customize the amount of memory on the VM:
    vb.memory = "10240"

    vb.cpus = "2"

    config.disksize.size = "50GB"
  end
  #
  # View the documentation for the provider you are using for more
  # information on available options.

  # Enable provisioning with a shell script. Additional provisioners such as
  # Puppet, Chef, Ansible, Salt, and Docker are also available. Please see the
  # documentation for more information about their specific syntax and use.
  config.vm.provision "shell", inline: <<-SHELL
    apt update -y

    # System
    sudo timedatectl set-timezone Asia/Tokyo

    # Zip
    sudo apt install -y zip

    # C/C++
    sudo apt install -y g++

    # Git
    sudo add-apt-repository -y ppa:git-core/ppa
    sudo apt update -y
    sudo apt install -y git

    # Apache
    sudo apt install -y apache2
    sudo a2enmod ssl
    sudo a2ensite default-ssl
    sudo service apache2 reload

    sudo apt install -y apache2-utils
    sudo apt install -y apache2-dev

    # OpenJDK
    sudo add-apt-repository -y ppa:openjdk-r/ppa
    sudo apt update -y
    sudo apt install -y openjdk-8-jdk
    sudo update-ca-certificates -f

    # Jenkins
    # https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu
    sudo wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
    sudo cp -p /etc/apt/sources.list /etc/apt/sources.list.back.jenkins
    sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian binary/ >> /etc/apt/sources.list'
    sudo apt update -y
    sudo apt install -y jenkins

    # Python (Required for Node.js build.)
    sudo apt install -y python
    # Python3
    sudo apt install -y python3
    sudo apt install -y python3-pip
    sudo pip3 install --upgrade pip
    sudo apt install -y python3-venv

    # Desktop
    sudo apt install -y libreoffice-common
    sudo apt install -y ubuntu-desktop
    sudo apt install -y ibus-anthy
  SHELL
  config.vm.provision "shell", privileged: false, inline: <<-SHELL
    # Git
    git config --global user.name "H1Gdev"
    git config --global user.email "h1g.z.ouroboros+github@gmail.com"

    # VirtualBox Guest Additions
    VIRTUAL_BOX_V=6.1.6
    sudo wget http://download.virtualbox.org/virtualbox/${VIRTUAL_BOX_V}/VBoxGuestAdditions_${VIRTUAL_BOX_V}.iso -P /tmp
    sudo mount -o loop /tmp/VBoxGuestAdditions_${VIRTUAL_BOX_V}.iso /mnt
    yes | sudo /mnt/VBoxLinuxAdditions.run
    sudo umount /mnt
    sudo modinfo vboxguest	# check version

    # Node.js
    mkdir Node.js && cd $_
    NODE_V=v12.16.1
    wget https://nodejs.org/dist/${NODE_V}/node-${NODE_V}.tar.gz
    tar xvf node-${NODE_V}.tar.gz && cd node-${NODE_V}
    # README.md参照
    ./configure
    make
    sudo make install
    npm --version
    sudo npm install -g npm
    npm --version

    # Bazel
    # https://docs.bazel.build/versions/master/install-ubuntu.html
    curl https://bazel.build/bazel-release.pub.gpg | sudo apt-key add -
    echo "deb [arch=amd64] https://storage.googleapis.com/bazel-apt stable jdk1.8" | sudo tee /etc/apt/sources.list.d/bazel.list
    sudo apt update -y
    sudo apt install -y bazel


    # SNPE
    # https://developer.qualcomm.com/docs/snpe/setup.html
    # Prerequisites

    # forced to python3...
    sudo update-alternatives --install /usr/bin/python python /usr/bin/python2.7 1
    sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.5 2
    update-alternatives --list python
    #sudo update-alternatives --config python
    sudo update-alternatives --set python /usr/bin/python3.5
    # https://stackoverflow.com/questions/32079919/trouble-with-importing-matplotlib
    pip install python-dateutil --upgrade

    # Caffe
    # https://developer.qualcomm.com/docs/snpe/setup_caffe.html
    SNPE_CAFFE_DIR=~/snpe
    mkdir -p ${SNPE_CAFFE_DIR} && cd $_
    git clone https://github.com/BVLC/caffe
    cd caffe
    git reset --hard 18b09e807a6e146750d84e89a961ba8e678830b4
    # http://caffe.berkeleyvision.org/install_apt.html
    sudo apt install -y libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libhdf5-serial-dev protobuf-compiler
    sudo apt install -y --no-install-recommends libboost-all-dev
    sudo apt install -y libgflags-dev libgoogle-glog-dev liblmdb-dev
    sudo apt install -y libopenblas-dev
    sudo apt install -y libatlas-base-dev
    sudo apt install -y python-numpy
    # http://caffe.berkeleyvision.org/installation.html#compilation
    # CPU_ONLY
    # OPENCV_VERSION
    # PYTHON_XXX
    #cp Makefile.config.example Makefile.config
    cp /vagrant/setup/Makefile .
    cp /vagrant/setup/Makefile.config .
    # https://github.com/BVLC/caffe/issues/4843
    sudo ln -s /usr/lib/x86_64-linux-gnu/libboost_python-py35.so /usr/lib/x86_64-linux-gnu/libboost_python3.so
    make all
    make test
    make runtest
    make distribute
    make pycaffe

    # Caffe2
    # https://caffe2.ai/docs/getting-started.html?platform=ubuntu&configuration=compile
    SNPE_CAFFE_DIR=~/snpe
    sudo apt install -y --no-install-recommends build-essential git libgoogle-glog-dev libgtest-dev libiomp-dev libleveldb-dev liblmdb-dev libopencv-dev libopenmpi-dev libsnappy-dev libprotobuf-dev openmpi-bin openmpi-doc protobuf-compiler python-dev python-pip                          
    pip install --user future numpy protobuf typing hypothesis
    sudo apt install -y --no-install-recommends libgflags-dev cmake
    git clone https://github.com/pytorch/pytorch.git && cd pytorch
    git submodule update --init --recursive
    sudo python setup.py install
    cd ~ && python -c 'from caffe2.python import core' 2>/dev/null && echo "Success" || echo "Failure"

    # TensorFlow
    # https://www.tensorflow.org/install
    pip install --upgrade pip
    pip install --upgrade pyasn1
    pip install --upgrade setuptools
    pip install tensorflow==1.13.1

    # Setup SDK Environment and Dependencies
    SNPE_V=1.38.0
    SNPE_SDK_ZIP=/vagrant/setup/snpe-${SNPE_V}.zip
    SNPE_DIR=~/snpe
    unzip -X -d ${SNPE_DIR} ${SNPE_SDK_ZIP}
    SNPE_ROOT=${SNPE_DIR}/snpe-${SNPE_V}.2034
    source ${SNPE_ROOT}/bin/dependencies.sh

    # Platform Runtime Libraries
    # (Already exists...)
    # https://developer.qualcomm.com/comment/14604
    #sudo apt install -y gcc-aarch64-linux-gnu
    #cp /usr/aarch64-linux-gnu/lib/libatomic.so.1 $SNPE_ROOT/lib/aarch64-linux-gcc4.9/.

    cp /vagrant/setup/setenv.sh ${SNPE_DIR}/.
    chmod 664 ${SNPE_DIR}/setenv.sh
  SHELL
end
