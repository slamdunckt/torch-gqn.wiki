### THCudaCheck Failure

- I guess there is a compatibility issue between PyTorch-1.0.1/TorchVision-0.3 and Nvidia-RTX or CUDA-10
  ```console
  THCudaCheck FAIL file=/pytorch/aten/src/THC/THCGeneral.cpp line=405 error=11 : invalid argument
  ```

- Solution: Downgrade PyTorch and TorchVision
  ```console
  pip install -U https://download.pytorch.org/whl/cu100/torch-1.0.0-cp36-cp36m-linux_x86_64.whl
  pip install -U torchvision==0.2.2
  ```

### TensorboardX Error

```console
writer = SummaryWriter(log_dir=os.path.join(log_dir,'runs'))
-->
writer = SummaryWriter(logdir=os.path.join(log_dir,'runs'))
```