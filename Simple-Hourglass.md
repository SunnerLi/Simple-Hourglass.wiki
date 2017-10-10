# Simple Hourglass
[![Packagist](https://img.shields.io/badge/Tensorflow-1.3.0-yellow.svg)]()

Abstract
---
This repository demonstrates how to use Ear-Pen dataset project to train the model and complete the recognition task. The training data is from [here](https://github.com/SunnerLi/Ear-Pen). 

Introduction
---
In 2015, the fully convolutional neural network (FCN) bring a big bang to the recognition territory. From then on, there're many similar but creative model that had been created. The models included U-Net, SegNet, DeconvNet and very deep residual encoder decoder (RedNet)...etc. In these project, **FCN, UNet and RedNet** are implemented to do the object recognition. The goal is to recognize and localize the target toward green earphone and red pen.     

Unfortunately, there is still some trouble to implement pooling indice mechanism which will be adopt in SegNet and DeconvNet. Moreover, there's only GPU implementation toward max pooling with argmax mask in tensorflow. As the result, the both model will not be mentioned in this project.    

Architecture
---
The following image illustrates the architecture of three models in order.    
![](https://github.com/SunnerLi/grass/blob/master/img/structure.jpg)

Result
---
_undo_    

Hardward and recommend
---
In theory, you don't need to use GPU to train and test the model. However, to accelerate the training process and enhance the performance, **GTX-1070** was adopted in my work. The first reason is that 32 is a great basis number of  filter in each architecture. However, the computation is very slow if you assign 32 as the basis number. Second, the RedNet has more matrix computation which CPU isn't talent in. As these reason, I recommend you to use GPU to train the model. According to my experience, 3 day should be spent if you want to train for 3 models.    