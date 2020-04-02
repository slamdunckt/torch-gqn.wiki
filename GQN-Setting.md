## Install Pytorch & TensorFlow

```console
pip install torch==1.2.0  # or 1.1.0
pip install torchvision==0.4.0  # or 0.3.0
pip install tensorflow-gpu==1.12.0
```

or

```console
pip3 install https://download.pytorch.org/whl/cu100/torch-1.1.0-cp36-cp36m-linux_x86_64.whl
pip3 install https://download.pytorch.org/whl/cu100/torchvision-0.3.0-cp36-cp36m-linux_x86_64.whl
```

## Further Requirements

```console
pip install tensorboardX
pip install tqdm
```

- Downgrade PILLOW and Numpy

```console
pip install pillow==6.2.1
pip install "numpy<1.17"
```

- (optional) Install NCCL, setuptools

```console
pip install --upgrade setuptools
sudo apt install libnccl-dev  #libnccl2
```