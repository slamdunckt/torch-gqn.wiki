## Install Python-3.6 in Ubuntu 16.04

- Add a third-party PPA for Python-3.6

  ```console
  sudo add-apt-repository ppa:jonathonf/python-3.6
  # or sudo add-apt-repository ppa:deadsnakes/ppa
  ```

- Install Python-3.6

  ```console
  sudo apt-get update
  sudo apt-get install python3.6
  ```

- Trouble shooting (for some incompatible problems in Ubuntu-16.04)

  - Register Python versions will be used

  ```console
  sudo rm /usr/bin/python
  sudo update-alternatives --install /usr/bin/python python /usr/bin/python2.7 1
  sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.5 2
  sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.6 3
  ```

  - Choose Python-2.7 after run `update-alternatives` command.

  ```console
  sudo update-alternatives --config python
  ```

  ```console
    Selection    Path                Priority   Status
  ------------------------------------------------------------
    0            /usr/bin/python2.7   1         auto mode
  * 1            /usr/bin/python2.7   1         manual mode
    2            /usr/bin/python3.5   2         manual mode
    3            /usr/bin/python3.6   3         manual mode
  ```

## Build a virtual environment of Python-3.6

```console
sudo apt-get install python3.6-venv
python3.6 -m venv .gqn
. .gqn/bin/activate
```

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

## Install further requirements

```console
pip install tensorboardX
pip install tqdm
```