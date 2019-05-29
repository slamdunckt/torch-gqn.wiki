## Install Python-3.6 in Ubuntu 16.04

- Add a package list for CUDA

  ```console
  release="ubuntu"$(lsb_release -sr | sed -e "s/\.//g")
  echo $release

  sudo apt install sudo gnupg
  sudo apt-key adv --fetch-keys "http://developer.download.nvidia.com/compute/cuda/repos/"$release"/x86_64/7fa2af80.pub"
  sudo sh -c 'echo "deb http://developer.download.nvidia.com/compute/cuda/repos/'$release'/x86_64 /" > /etc/apt/sources.list.d/nvidia-cuda.list'
  sudo sh -c 'echo "deb http://developer.download.nvidia.com/compute/machine-learning/repos/'$release'/x86_64 /" > /etc/apt/sources.list.d/nvidia-machine-learning.list'
  sudo apt update
  ```