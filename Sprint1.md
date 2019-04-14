# **Sprint 1**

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
[[https://github.com/bradywebb8/Group27-RJI/blob/master/Images/ERDiagram.png|alt=erd]]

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
3. Tensorflow Library
      * Tensorflow is a library whose functions and objects are equipped to assess images and recognize patterns by learning from a training set of preselected images. The initial version of our implementation will sort based on one parameter (ie Dark / Light) and will (hopefully) be expanded to a range of parameters (ie Blurry / Clear, Balanced / Unbalanced Composition, etc).
4. Team Experience
      * This is the first time any of us have used Python and a lot of the things we are using so it has been a very new learning experience in this area.
      * 