# Segmentation Types 

* **Semantic Segmentation** : is a technique that detects , for each pixel , the object category it belongs to , all object categories ( labels ) must be known to the model.
![Semantic Segmenation](https://miro.medium.com/max/1058/1*nXlx7s4wQhVgVId8qkkMMA.png)
* The goal of semantic image segmentation is to label each pixel of an image with a corresponding class of what is being represented. Because we’re predicting for every pixel in the image, this task is commonly referred to as dense prediction.
* The expected output in semantic segmentation are not just labels and bounding box parameters. The output itself is a high resolution image (typically of the same size as input image) in which each pixel is classified to a particular class. Thus it is a pixel level image classification.





* **Instance Segmentation** : same as Semantic Segmentation, but dives a bit deeper, it identifies , for each pixel, the object instance it belongs to.
* Instance segmentation is one step ahead of semantic segmentation wherein along with pixel level classification, we expect the computer to classify each instance of a class separately. For example in the image above there are 3 people, technically 3 instances of the class “Person”. All the 3 are classified separately (in a different color). But semantic segmentation does not differentiate between the instances of a particular class.
![Instance Segmentation](https://miro.medium.com/max/638/1*ratkNlE3u5cT6AChInXmXQ.jpeg)



![](https://i.stack.imgur.com/MEB9F.png)

In the second image where Semantic Segmentation is applied, the category ( chair ) is one of the outputs, all chairs are colored the same. In the third image, the Instance Segmentation, goes a step further and separates the instances ( the chairs ) from one another apart from identifying the category ( chair ) in the first step.


[The referred Link](https://datascience.stackexchange.com/questions/52015/what-is-the-difference-between-semantic-segmentation-object-detection-and-insta).

[The reference ](https://towardsdatascience.com/understanding-semantic-segmentation-with-unet-6be4f42d4b47)