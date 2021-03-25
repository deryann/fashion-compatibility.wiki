Welcome to the fashion-compatibility wiki!

This is fork from otherone. 

Current result:

```
(base) D:\git_temp\fashion-compatibility-master>python main.py --test --resume runs/nondisjoint_l2norm/model_best.pth.tar
C:\ProgramData\Anaconda3\lib\site-packages\torchvision\transforms\transforms.py:285: UserWarning: The use of the transforms.Scale transform is deprecated, please use transforms.Resize instead.
  warnings.warn("The use of the transforms.Scale transform is deprecated, " +
=> loading checkpoint 'runs/nondisjoint_l2norm/model_best.pth.tar'
=> loaded checkpoint 'runs/nondisjoint_l2norm/model_best.pth.tar' (epoch 5)

test set: Compat AUC: 0.85 FITB: 55.6


(base) D:\git_temp\fashion-compatibility-master>python main.py --test --l2_embed --resume runs/nondisjoint_l2norm/model_best.pth.tar
C:\ProgramData\Anaconda3\lib\site-packages\torchvision\transforms\transforms.py:285: UserWarning: The use of the transforms.Scale transform is deprecated, please use transforms.Resize instead.
  warnings.warn("The use of the transforms.Scale transform is deprecated, " +
=> loading checkpoint 'runs/nondisjoint_l2norm/model_best.pth.tar'
=> loaded checkpoint 'runs/nondisjoint_l2norm/model_best.pth.tar' (epoch 5)

test set: Compat AUC: 0.88 FITB: 57.5


(base) D:\git_temp\fashion-compatibility-master>
```