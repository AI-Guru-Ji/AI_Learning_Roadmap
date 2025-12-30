# How to install Anaconda in Linux
    1  sudo apt update
    2  sudo apt upgrade
    3  sudo apt install wget
    4  lscpu
    5  wget https://repo.anaconda.com/archive/Anaconda3-2024.06-1-Linux-x86_64.sh
    6  echo "539bb43d9a52d758d0fdfa1b1b049920ec6f8c6d15ee9fe4a423355fe551a8f7 "Anaconda3-2024.06-1-Linux-x86_64.sh"" | sha256sum -c -
    7  bash Anaconda3-2024.06-1-Linux-x86_64.sh -b
    8  ~/anaconda3/bin/conda init
    9  exec $SHELL
    10  conda config --set auto_activate_base False
    11  exec $SHELL
# Activate anaconda
    12  conda activate base
    13  conda update --all
    14  conda list | grep pandas
Navigator starts by default when Anaconda Distribution is first installed. If you have installed Anaconda Distribution before, open Navigator using the following instructions
    15 anaconda-navigator








