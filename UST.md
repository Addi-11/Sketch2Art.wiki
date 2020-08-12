## Universal Style Transfer
Earlier feed-forward networks needed to be trained on predefined styles and then fine tuned for new styles. The paper [Universal Style Transfer](https://arxiv.org/abs/1705.08086) presents "learning-free" approach. The style transfer problem is formulated as a combination of two processes Image Reconstruction and Feature Transform using Whitening and Color Transform.
### Model Architecture
![](https://miro.medium.com/max/517/1*urbx5J1WFhjA9jcYCqnIBg.png)
* **Encoder :**<br>
It is a VGG-19(image classification CNN trained on ImageNet database) feature extractor.
* **Decoder :**<br>
It is designed as being symmetrical to that of VGG19 network, with nearest neighbouring upsampling and no style content required. We select feature maps at 5 different layer of VGG-19 and train 5 decoders accordingly.
* **Whitening and Color Transform**<br>
The goal of WCT is to directly transform covariance of content feature such that it matches that of the style features.
