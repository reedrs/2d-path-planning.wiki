Welcome to the Aerial Robotics Team. If you are here you are probably interested in software development. The instructions below should help you to get started with the code base, and run the code and simulator. Please let any of the veteran members of the team know if you run into any hurdles getting everything installed and working.
## Outline
1. Installing Python
2. Installing IDE
3. Creating a Project/Virtual Environment
4. Installing Dependencies
5. First Run

If you are confident with the basics of python, github, and how to use pip, you can skip steps 1-4.

### Step 1: Installing Python
First, head to the [python website](https://www.python.org/downloads/) and download python. For this we will be using python 3.7.1 on Windows.
![](https://github.com/siekmanj/2d-path-planning/blob/bamberjo-gettingstartedimages/Documentation%20Images/RubberPath/Python.PNG)

After downloading python, you can follow the default installation options. You now should have python installed.

### Step 2: Installing IDE
At this step, we will install the editor that we can use for the code. We will use pycharm, but there are many other editors that will work equally as well, it is just a matter of preference. 

First, [download pycharm](https://www.jetbrains.com/pycharm/). Then, follow the default installation instructions.

### Step 3: Creating a Project/Virtual Environment.
Now, open up pycharm and you should see a welcome screen like this:
![](https://github.com/siekmanj/2d-path-planning/blob/bamberjo-gettingstartedimages/Documentation%20Images/RubberPath/PycharmWelcome.PNG)
Then, click on the checkout from version control screen, and choose github. Copy "https://github.com/siekmanj/2d-path-planning" into the git repository url section and choose the folder where you want to save the code. Then click clone. You should now be inside of a project window that looks like this.
![](https://github.com/siekmanj/2d-path-planning/blob/bamberjo-gettingstartedimages/Documentation%20Images/RubberPath/ProjectScreen.PNG)
Then, go to File->Settings->Project:2d-Path-Planning->Project Interpreter
![](https://github.com/siekmanj/2d-path-planning/blob/bamberjo-gettingstartedimages/Documentation%20Images/RubberPath/settings.PNG)
Then click on the gear in the upper right corner of the window and select "Add Local". In this window, you will select "new environment".
![](https://github.com/siekmanj/2d-path-planning/blob/bamberjo-gettingstartedimages/Documentation%20Images/RubberPath/interpreter.PNG)
You will then Click the three dots to the right of the Base Interpreter Section to locate the interpreter and browse to the location you installed python. It is likely similar to "C:\Users\jwbam\AppData\Local\Programs\Python\Python37-32\python.exe". Then click ok, and it will take a minute to create the virtual environment. You can exit the settings window and have now set up the project with an interpreter and virtual environment.

### Step 4: Installing Libraries

You can then open the terminal tab on the bottom of the window and will need to run the following commands to install the correct python libraries using pip.
![](https://github.com/siekmanj/2d-path-planning/blob/bamberjo-gettingstartedimages/Documentation%20Images/RubberPath/interpreter.PNG)

`pip install pillow
pip install numpy
pip install matplotlib
pip install scipy`

### Step 5: First Run
You can then open the project and navigate to main.py. You can right click on it and select run. If the above steps worked correctly you can then test out the obstacle avoidance software!




