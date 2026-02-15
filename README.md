# MLPR-assignment-
Through this report, we aim to answer the questions given as well as summarise the key points discussed. 
AIM & METHOD: The aim of this code is to understand distance based classification and understand how they can group similar faces using color features such as hue and saturation. The methd to solve for this is to first collect images of faces and then convert it to HSV color space, calculate the hue and saturation of each face and use K-means clustering to group similar faces. Post that, we use KNN to predict what face will match a template face. Finally, we plot the faces on a graph which is color coded.

Q1. Some common distance metrics which we use in distance based classidication are: 
(i) Euclidean distance: Straight-line distance present between points
(ii) Manhattan distance: Distance along the various axes 

Q2. The real world applications of this process extend to face recognition as well as recommendation systems. 

Q3. Explanation for the various distance metrics are:
(i) Euclidean distance: Straight-line distance present between two points
(ii) Manhattan distance: Distance along the various axes 

Q4. The role of cross validation in model performance is that it helps to check how well a model works on new data. It helps to detect overfitting and split data into multiple parts. 

Q5. Bias is the error that comes from assuming a saimple model and a smaller K means a lesser bias. Variance is the error that comes from senstivity to training data and a smaller K means more variance. A larger K means more bias and less variance.

KEY FINDINGS: The key findings to this are that faces which have a similar hue and saturation are usually grouped together.  
 ![WhatsApp Image 2026-02-15 at 7 27 42 PM](https://github.com/user-attachments/assets/4f36dd23-4260-4dc2-ad4c-237a2e24d2ad)
