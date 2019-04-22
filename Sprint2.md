# Sprint 2

**Link to our environment:** 

ec2-3-84-44-255.compute-1.amazonaws.com

## **Functional Requirements**
1. Use Case Teach Program
      * Before sorting photos, the user shall be able to choose a folder of photos they have designated as "good" and present them to the program.
      * The system shall go through each of the photos selected and find patterns among them.
      * The user shall get confirmation that the system has finished learning from the selected photos.

[https://github.com/bradywebb8/Group27-RJI/blob/master/UseCaseDiagrams/Algorithm%20learns%20pictures%20as%20good%20or%20bad.png](https://github.com/bradywebb8/Group27-RJI/blob/master/UseCaseDiagrams/Algorithm%20learns%20pictures%20as%20good%20or%20bad.png)

2. Use Case Sort Photos
      * The user shall be able to choose a folder of photos they wish to be sorted by the program.
      * The system shall examine each photo and sort them into "good" and "bad" folders based on what it had learned from the example photos.
      * The user shall be able to see and access the "good" and "bad" folders.

[https://github.com/bradywebb8/Group27-RJI/blob/master/UseCaseDiagrams/Algorithm%20Classification.png](https://github.com/bradywebb8/Group27-RJI/blob/master/UseCaseDiagrams/Algorithm%20Classification.png)

3. Use Case of sorted photos to Editor
      * After the photographer has the output from the algorithm he can download them from the server
      * He can then take the photos in that folder and deliver them to the editor
      * He can also take the bad photos and move them to the trash to not be used anymore

[https://github.com/bradywebb8/Group27-RJI/blob/master/UseCaseDiagrams/Use%20Case%20of%20Photographer%20and%20editor%20relationship.png](https://github.com/bradywebb8/Group27-RJI/blob/master/UseCaseDiagrams/Use%20Case%20of%20Photographer%20and%20editor%20relationship.png)

## **ERD**
      * We are not going to use a database for our project so have created an ER diagram of how the data moves.
      * The user will connect to our server and send in images to be sent to the learning program.
      * The program will be hosted on a local machine and will send back pictures deemed "good".
![ERD](https://github.com/bradywebb8/Group27-RJI/blob/master/Images/Updated%20ERD.png)

## **Files**
Link to Python scripts and images of the scripts in PyCharm: 
      * This is a lot of our code for our learning algorithm along with our stubs
[[https://github.com/bradywebb8/Group27-RJI/blob/master/Images/image%20recognition%20code%201.png]]
[[https://github.com/bradywebb8/Group27-RJI/blob/master/Images/image%20recognition%20code%202.png]]
[[https://github.com/bradywebb8/Group27-RJI/blob/master/Images/image%20recognition%20code%203.png]]

Here is the link to our python scripts on our GitHub:

[https://github.com/bradywebb8/Group27-RJI/blob/master/PythonCode/NetworkBuilder.py](https://github.com/bradywebb8/Group27-RJI/blob/master/PythonCode/NetworkBuilder.py)
[https://github.com/bradywebb8/Group27-RJI/blob/master/PythonCode/DataSetGenerator.py](https://github.com/bradywebb8/Group27-RJI/blob/master/PythonCode/DataSetGenerator.py)

### **User Interface Files**

## **Languages Used and Team Experience**
1. Python
2. Flask
      * Flask is a micro web framework that does not use any libraries and uses python so it is how we have our server running through Amazons EC2.

3. Team Experience
      * This is the first time any of us have used Python and a lot of the things we are using so it has been a very new learning experience in this area.

4. Switch from Tensorflow to OpenCV and Matplotlib Histogram Analysis

      * Initially we had a Tensorflow setup to train images based on characteristics from a training set. We planned to train it to recognize blurry, too dark / light, opaque, etc images. This comes at the cost of processing power and immense time spent training (if done on even a robust desktop computer). It also required a special environment of Python 3.6 to be setup which wasn’t portable and easily testable.

      * Therefore we opted to use the python libraries opencv and Matplotlib to generate histograms of the pictures.

      * Based on the difference of pixel frequency across the channels of color in the picture, they will be rated on blur level. This is alleviates computational and storage needs on our end, and allows us to get a finished product working. Of course, it will be able to catch if images are blatantly poor, such as if they’re mostly a solid color with hardly any variance between channels’ pixel counts. It will assign a tag to the JPEG’s metadata to correspond to the blur level.