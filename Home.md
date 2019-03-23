
## # CNN 
* batchsize：批大小。在深度学习中，一般采用SGD训练，即每次训练在训练集中取batchsize个样本训练；
* iteration：1个iteration等于使用batchsize个样本训练一次；
* epoch：1个epoch等于使用训练集中的全部样本训练一次；

For example : 
训练集有1000个样本，batchsize=10，then：
训练完整个样本集需要：
100次iteration，1次epoch。
