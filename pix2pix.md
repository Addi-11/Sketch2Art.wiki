## Image Translation using Conditional Adversarial Networks
A GAN learns loss that adapts to the data. It learns the loss function to train the mapping from input to output images. Traditional objective functions like minimizing the Euclidean distance between target image and generated image causes blurring. 
Conditional GANs instead learns a structured loss(joint configuration of output not taken into consideration).<br>
Objective of conditional GAN is : <br>
*L<sub>GAN</sub>(G, D) = E<sub>x,y</sub>|logD(x,y)| + E<sub>x,z</sub>|log(1-D(x,G(x,z))|* <br>
where x = input, y = target, z = random noise.
G tries to minimize the objective and D tries to maximize it. 
<br>Mixing traditional loss L1 distance proves beneficial and less blurring.

## Building the Generator
  * U-Net Architecture - does classification on every pixel, which helps it localise and distinguish borders - was originally used classifying biomedical images.
  * Each block in the encoder is (Conv -> Batchnorm -> Leaky ReLU)
  * Each block in the decoder is (Transposed Conv -> Batchnorm -> Dropout(applied to the first 3 blocks) -> ReLU)
  * There are skip connections between the encoder and decoder ( layer *i* and layer *n-i* ).

<img src="https://github.com/tensorflow/docs/blob/master/site/en/tutorials/generative/images/gen.png?raw=1" height=500>

## Building the Discriminator
  * The Discriminator is a PatchGAN (Markovian Discriminator) - only high frequency structure is modeled, relying on L1 term to force low frequency correctness.
  * Each block in the discriminator is (Conv -> BatchNorm -> Leaky ReLU)
  * The shape of the output after the last layer is (batch_size, 30, 30, 1)
  * Each 30x30 patch of the output classifies a 70x70 portion of the input image.
  * Discriminator receives 2 inputs.
    * Input image(x) and the target image(y), which it should classify as real.
    * Input image(x) and the generated image(G(x,z)), which it should classify as fake.
<img src="https://github.com/tensorflow/docs/blob/master/site/en/tutorials/generative/images/dis.png?raw=1" height=500>
