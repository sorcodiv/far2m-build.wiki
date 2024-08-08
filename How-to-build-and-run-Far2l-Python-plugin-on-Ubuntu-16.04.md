### How to build and run Far2l Python plugin on Ubuntu 16.04

1. You should update cmake and gcc to build current versions of Far2l/Far2m on Ubuntu 16.04 (tested on Far2l [85f4bbe](https://github.com/elfmz/far2l/commit/85f4bbe2fd931abddb009f95e7cfc15b62f5d6ed) and Far2m [9ff14a5](https://github.com/shmuz/far2m/commit/9ff14a5ea6b8197018a46a6367f50d19e8446768)).

[cmake](https://snapcraft.io/install/cmake/ubuntu):
```
sudo snap install cmake --classic
sudo mv /usr/bin/cmake /usr/bin/cmake_3.5.1
sudo ln -s /snap/bin/cmake /usr/bin/cmake
```

[gcc](https://wiki.ubuntu.com/ToolChain):
```
sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
sudo apt update
sudo apt install gcc-6 g++-6
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 20 --slave /usr/bin/g++ g++ /usr/bin/g++-6
```

2. To build Python-plugin on Ubuntu 16.04, you should update Python version (for example, to [version 3.9](https://stackoverflow.com/a/72227238/1195050)) and install some libraries:

```
# install dependencies
sudo apt update
sudo apt install -y build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libsqlite3-dev libreadline-dev libffi-dev curl libbz2-dev liblzma-dev git wget

# download and compile openssl
wget https://www.openssl.org/source/openssl-1.1.1s.tar.gz
sudo tar xzf openssl-1.1.1s.tar.gz -C /usr/src
cd /usr/src/openssl-1.1.1s
sudo ./config --prefix=/usr/local
sudo make -j$(nproc --all)
sudo make install

cd ~
# download and configure pyenv
wget https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer
bash ./pyenv-installer

echo >> ~/.bashrc # add new-line.
echo 'export PATH="~/.pyenv/versions/3.9.16/bin:~/.pyenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(pyenv init -)"' >> ~/.bashrc
echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bashrc
source ~/.bashrc

# build python 3.9.16 with pyenv
LDFLAGS="-Wl,-rpath,/usr/local/lib" CONFIGURE_OPTS="-with-openssl=/usr/local" pyenv install -v 3.9.16

pip install cffi
pip install pcpp
pip install debugpy
pip install adbutils
```

Then you can build Far and Python-plugin, for example, with commands (replace "username" in path to python3.9 and run in dir with Far sources):

```
mkdir build && cd build
cmake -DUSEWX=yes -DLEGACY=no -DVIRTUAL_PYTHON=/home/username/.pyenv/versions/3.9.16/bin/python3.9 -DVIRTUAL_PYTHON_VERSION=3 -DCMAKE_BUILD_TYPE=Release ..
make -j$(nproc --all)
```

3. After that you could load Python-sub-module by command py:load <module_name> (list of modules: .../Plugins/python/plug/plugins/).

For example, for .../Plugins/python/plug/plugins/ucharmap.py:
```
py:load ucharmap
```

Then "Python Character Map" should appear in plugins menu (F11).
