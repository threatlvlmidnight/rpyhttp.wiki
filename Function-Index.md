# Functions

### Source: rpyhttp\utils.py

* utils.postParser(post_body) - Takes the raw data from the POST command and parses it into color, message power and rotation variables

* utils.timer(duration) - Takes the number of seconds as a string, converts it to an int and counts down to 0


### Source: rpyhttp\displayset.py

* displayset.returnRGB(color) - Takes a color as a string and returns the RGB values as a tuple

* displayset.setRotation(deg) - Takes an int number of degrees and sets the orientation on the SenseHat matrix (Tied to SenseHat hardware)

* displayset.showColor(color, power) - Takes a color as a string and power on or off and displays a solid color on the SenseHat matrix (Tied to SenseHat hardware)

* displayset.showMessage(post_body) - Takes raw POST data, calls utils.PostParser and displays a scrolling messsage on the SenseHat matrix (Tied to SenseHat hardware)



