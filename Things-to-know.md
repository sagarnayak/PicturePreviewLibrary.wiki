There are some class and methods that you should get familiar with before going to use it in your application.
## AdapterDataPojo
This is the class that is used to encapsulate the data that is to be sent to the Library. it takes 4 parameters, some of which are mandatory and some are optional.
* URL- the URL of the picture you want to view.
* Details - the picture details for the picture associated.
## PicturePreview
This is the exposed class for the library. it will take the required params from the user and start() will initiate the library. the prams this will take are as follows-
* Context (Mandatory) - the context of your activity to start the activity inside the library.
* ArrayList of AdapterDataPojo (Namdatory) - this ArrayList has the data of the picture to be shown.