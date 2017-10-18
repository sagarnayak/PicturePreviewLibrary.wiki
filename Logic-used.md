
* This android library uses Gridview with a Recyclerview to show the pictures.
* upon clicking the pictures shared element transition is performed to another activity for full view.
* the full view activity supports supportPostponeEnterTransition(). this transit to the full view after the URL is loaded to the picture by Picasso.
* this rotates along y-axis after a delay to show the picture details. the animation class that is used is Rotate3dAnimation which is an inbuilt android animation class for SDK 19.
* upon clicking back button, or the background or cross button the reverse y-axis animation will start followed by the reverse shared element transition and the full view will close to the picture grid.