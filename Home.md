Beauty is a subjective thing. However, if mathematics can somehow predict your choices, it is as if a part of you can live forever. So, why not try to train a neural net such that it can predict if an image will be liked by you or not on Instagram.
So even if I am gone, my friends on Instagram can know if I would have liked the picture they just uploaded ;).


For this:
1. Download as many images from the web as you can , add your own clicked pics too.
2. Partition them between images you like and images you don't like.
3. Depending on how many images can you gather, try for complete neural network from scratch or Transfer learning based model.
4. I have used Inception based transfer learning where features are extracted form early layers which provide high quality low level features.
5. This low level features will be fed to an adaptation network which will learn from scratch whether you like the picture or whether you don't.
6. After training is complete, you can use the trained model to predict whether the test image prediction is the same as that of your own. For a better understanding, you can use the final layer sigmoid activation output numerical value.
7. You can test with batches of images of the same category (such as Mountains or Sea) to judge whether you favour such scenes in an image. For me, turns out I tend to like images which have more of colour **BLUE**.

Image AESTA likes:
![](https://github.com/barnajit/AESTA/blob/master/IMG_20170113_134038155.jpg)

Image AESTA does not like:  
![](https://github.com/barnajit/AESTA/blob/master/IMG_0236.JPG)