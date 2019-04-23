# Sprint 2

**Link to our environment:** 

[Our Server Page](ec2-3-84-44-255.compute-1.amazonaws.com)
[Test](https://www.google.com/search?client=safari&rls=en&biw=1440&bih=814&ei=vlK7XJahEI38tAXbo5qICA&q=how+to+use+opencv+to+upload+photos+to+a+server&oq=how+to+use+opencv+to+upload+photos+to+a+server&gs_l=psy-ab.3...5891.16958..17090...0.0..0.132.2953.16j13......0....1..gws-wiz.......0i71j0j0i22i30j33i22i29i30j33i299j33i160.kZonc6H6d4E)

## **Functional Requirements**
1. Use Case Teach Program
      * Before sorting photos, the user shall be able to choose a folder of photos they have designated as "good" and present them to the program.
      * The system shall go through each of the photos selected and find patterns among them.
      * The user shall get confirmation that the system has finished learning from the selected photos.

[Use Case Teach Program](https://github.com/bradywebb8/Group27-RJI/blob/master/UseCaseDiagrams/Algorithm%20learns%20pictures%20as%20good%20or%20bad.png)

2. Use Case Sort Photos
      * The user shall be able to choose a folder of photos they wish to be sorted by the program.
      * The system shall examine each photo and sort them into "good" and "bad" folders based on what it had learned from the example photos.
      * The user shall be able to see and access the "good" and "bad" folders.

[Use Case Sort Photos](https://github.com/bradywebb8/Group27-RJI/blob/master/UseCaseDiagrams/Algorithm%20Classification.png)

3. Use Case of sorted photos to Editor
      * After the photographer has the output from the algorithm he can download them from the server
      * He can then take the photos in that folder and deliver them to the editor
      * He can also take the bad photos and move them to the trash to not be used anymore

[Use Case of sorted photos to Editor](https://github.com/bradywebb8/Group27-RJI/blob/master/UseCaseDiagrams/Use%20Case%20of%20Photographer%20and%20editor%20relationship.png)

## **ERD**
![ERD](https://github.com/bradywebb8/Group27-RJI/blob/master/Images/Updated%20ERD.png)

We are in the process of trying to add a database to our program that will hold the names of pictures and their scores.

The user will connect to our server and send in images to be sent to the learning program.

The program will be hosted on a local machine and will send back pictures deemed "good".

We have changed from using tensor flow to using OpenCV and analyzing histograms of the photos

## **Files**
Here is the link to our python scripts on our GitHub:

This is our main python script that runs on the server and connects to our different HTML forms that handle uploading and displaying images
[Python Script](https://github.com/bradywebb8/Group27-RJI/blob/master/PythonCode/application.py)

This is the test code that we have been using to make sure we can connect to the database: [Connect to Database](https://github.com/bradywebb8/Group27-RJI/blob/master/PythonCode/db_connect.py)

The histogram analysis python script is set up and can compute standard deviations across color channels of pictures to determine if they are blurry or poor in quality. It is in the testing stage and will receive more modification to be more precise.
[Picture Analysis](https://github.com/bradywebb8/Group27-RJI/blob/master/PythonCode/test4.py)

Here are the links to our various HTML forums on GitHub:

This is our upload form that handles the uploading of images to our server. These images once uploaded are stored in a directory called images that we can see on the server side. Right now we are trying to come up with a way to access these pictures in the server and run the required analysis on them to give them a ranking.
[Upload.html File](https://github.com/bradywebb8/Group27-RJI/blob/master/HtmlCode/upload.html)

This is our gallery form that is trying to display the images uploaded. Right now we are running into the problem of resizing the images to be displayed and how to display more than one image. You can upload multiple images at a time, but it will only display one of the uploaded images.
[Gallery.html File](https://github.com/bradywebb8/Group27-RJI/blob/master/HtmlCode/gallery.html)

This is a simple complete form that verifies that the selected images were uploaded.
[Complete.html File](https://github.com/bradywebb8/Group27-RJI/blob/master/HtmlCode/complete.html)

### **User Interface Files**

## **Languages Used and Team Experience**
1. Python
2. Flask
      * Flask is a micro web framework that does not use any libraries and uses python so it is how we have our server running through Amazons EC2.

3. Problems we have run into
      * We are having problems figuring out a way of scoring the images we have on our server. We started with Tensorflow and that became way too complex for what we were doing. We had to scrap that entire idea and explore new ideas. 
      * Our biggest part of our diagram that is causing problems is our actual algorithm to rank the photos. We are using python and are struggling on finding something simplistic enough in nature to use on our small ec2 server.
      * We are trying to use a histogram analysis of photos to compare photos to one another, but we are just now starting to use these and don't have a tone of info on them.
      * Something we think that could be useful is a lot of groups are using python so if anyone knew of any good python code that takes in a folder of images and it knew how to look at these photos in a useful manner. Also, help on just general python knowledge could help.

4. Switch from Tensorflow to OpenCV and Matplotlib Histogram Analysis

      * Initially we had a Tensorflow setup to train images based on characteristics from a training set. We planned to train it to recognize blurry, too dark/light, opaque, etc images. This comes at the cost of processing power and immense time spent training (if done on even a robust desktop computer). It also required a special environment of Python 3.6 to be set up which wasn’t portable and easily testable.

      * Therefore we opted to use the python libraries OpenCV and Matplotlib to generate histograms of the pictures.

      * Based on the difference of pixel frequency across the channels of color in the picture, they will be rated on blur level. This alleviates computational and storage needs on our end and allows us to get a finished product working. Of course, it will be able to catch if images are blatantly poor, such as if they’re mostly solid color with hardly any variance between channels’ pixel counts. It will assign a tag to the JPEG’s metadata to correspond to the blur level.