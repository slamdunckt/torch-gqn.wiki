### THCudaCheck Failure

- I guess there is a compatibility issue between PyTorch-1.0.1 (installed by pip automatically) and Nvidia-RTX or CUDA-10
  ```console
  THCudaCheck FAIL file=/pytorch/aten/src/THC/THCGeneral.cpp line=405 error=11 : invalid argument
  ```

- Solution: Manually install PyTorch and TorchVision
  ```console
  pip install -U https://download.pytorch.org/whl/cu100/torch-1.1.0-cp36-cp36m-linux_x86_64.whl
  pip install -U https://download.pytorch.org/whl/cu100/torchvision-0.3.0-cp36-cp36m-linux_x86_64.whl
  ```

  or
  ```console
  pip install torch==1.0.1 -f https://download.pytorch.org/whl/cu100/stable # CUDA 10.0 build
  ```

### TensorboardX Error (depending on its version)

```console
writer = SummaryWriter(log_dir=os.path.join(log_dir,'runs'))
-->
writer = SummaryWriter(logdir=os.path.join(log_dir,'runs'))
```