In this exam, we gathered data from various sensors connected to the Arduino Uno, and passed their readings along to node-red on the Raspberry Pi for visualization in node-red-dashboard, as well as sharing via Twitter and email. We chose to use a Python3 script (Exam2.py) to interface between the Arduino and node-red by parsing lines from the serial connection and saving flagged values to a CSV file being watched by node-red, because this approach allowed us to easily separate the code for setting up, calibrating, and reading sensors (on the Arduino) from the node-red interface (on the Raspberry Pi).

[Click Here to view the code behind this project.](https://github.com/xyzen/CS490/tree/master/Exam2)

[Click Here for a video of this project in action.](https://youtu.be/3crCLataI4A)