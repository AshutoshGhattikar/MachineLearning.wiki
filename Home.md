Welcome to the MachineLearning wiki!

We use pre-trained face, nose, eyes, smile HAARCASCADE classifiers and openCV to detect the faces in the given picture or video or live stream.
Steps:
1. Import the essential libraries
2. Initialize the cascade classifiers
3. Provide the source of video/image input using basic openCV commands
4. Provide the gray scaled image of frames to the detectMultiScale() of each cascade classifier which gives the coordinates of the respective detected features
5. Put the features in shapes using the coordinates 
6. Show out the frames/image 
