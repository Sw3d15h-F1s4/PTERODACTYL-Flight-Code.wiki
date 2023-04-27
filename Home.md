# Getting Started

There are a few things we need to do before we can work on this project. Here's the general outline:

1) Install Git
2) Install Visual Studio Code
3) Install PlatformIO
4) Clone this Repository
5) Open this Repository and get crackin'!

These steps are simple, and we will be doing things the easy way to make sure you can edit the code with as little headache as possible, while hopefully still understanding what is going on. So, let's start with the basics.

For the purposes of this page, I'm assuming you are on either Windows 10 or Windows 11. If you are using an Apple device or using Linux, look here:

[TODO: WRITE LINUX AND MAC GUIDE]

## Installing Git and GitHub

This section of the guide will show you a painless way to set up git using GitHub on your computer. Feel free to skip if you already have Git set up how you like it or have a different way of doing things.

### What is Git?

Git is a version control software. GitHub is a "remote" that you can "push" git projects to. Git is not GitHub, and GitHub is not Git. Git works through saving differences between versions ("commits") rather than the entire project, which can drastically reduce storage requirements. In supported formats, Git can even save differences down to the line of code, so only exactly what is changed needs to be sent to GitHub. Git is robust, and theoretically if the entire internet were to go down you would still be able to update code by burning your difference files (diffs) onto a CD and mailing them to each other. This won't be an exhaustive guide to git, but hopefully this is enough to get you started.

### How to I use git?

There's a few concepts you should understand. To download a project, you "clone" a "repository" to your local machine. You can think of cloning as a synonym for downloading in this case, and our repository is all of the project files stored on GitHub. This creates a local copy that you can edit anywhere, even when offline. When you have made a change to a tracked file (for example writing some new code in our main.cpp file), Git recognizes this change and identifies the file as modified. When you are happy with this round of changes, you then "stage" your changes, which gets them ready for the next step. Then, you "commit" your changes to the Git repository. This tells git to go ahead and calculate all the differences and bundle them up for sending back to GitHub. IMPORTANT: Committing doesn't change anything on GitHub. You then need to "push" your changes to GitHub, which updates the files on GitHub's servers with your updates. Then, everyone else who wants to work on the project needs to "fetch" the repository, which will let them know if there are new changes they haven't downloaded yet. If so, then they need to "pull" the changes onto their computer, and now everyone should have the same code. If they had made changes before pulling, those changes can either be "stashed" for later, or "merged" into the project and committed, pushed, and pulled later. Stashing changes essentially discards them for later, and merging changes causes your changes and other people's changes to be combined, hopefully without issue.

Now you might be wondering what happens when two people change the same file at once and try to commit. A merge happens, and usually Git can work it out. However, if two people change the same line of code in the same file at the same time to a different value, then a "merge conflict" occurs, where you need to pick who is right. Should your changes take precedence, or should the changes on the server take precedence? There is no blanket answer, which is why Git asks you what to do. Merge conflicts are common, especially in smaller projects with more people, so make sure to commit (AND PUSH) your changes often, at least once a day when you are working on it. While excessive committing can be an issue, smaller more detailed commits can be very helpful when trying to blame what went wrong and figure out when it was changed.

This was a very basic introduction to Git, I'm sure there are better and more accurate resources around on the internet but this should hopefully get you started. So, let's do just that.

### Installing Git and GitHub Desktop

On Windows, this can be very easy. GitHub Desktop will install Git for you, as well as provide a simple to use UI for Git actions. Follow these steps:
1. Create a GitHub Account: github.com
2. Go to: https://desktop.github.com/
3. Download for Windows
4. Run the installer
5. Open GitHub Desktop
6. Sign in to your GitHub Account

This should install Git and GitHub Desktop for you. Now let's move on.

## Installing Python

Now we will install Python, which Visual Studio Code likes to have installed.

### What is Python?

Python is a pretty cool programming language. You may have used it in CPMSC 131 and 132, if you took that. Don't worry, knowledge of python is not required for this project (yet). VSCode should work without it, but it sometimes complains so best to have it.

### Installation

Windows, unlike Linux, does not come with python preinstalled.

1. Go to https://python.org/downloads
2. Download the latest version for Windows
3. Install Python. Click the "Install Now" and use default settings.
4. Wait
5. Click "disable max path length limit"

Python is now installed, but if you were to try running python, then we would see an error. This is because Python is not on our PATH, so Windows doesn't know where to look when you tell it to run `python`

6. Open the Start Menu (windows button)
7. Search `environment variables`
8. Select "Edit the system environment variables"
8. Click the "Environment Variables..." button in the bottom right
9. Find "Path" in the bottom list and select it
10. Click Edit
11. Click New
12. Type: `%LocalAppData%\Programs\Python\Python311`
     - A the time of writing python 3.11 is the latest, so it would be located in the Python311 folder. If your installation folder was different, make sure that this folder is where python.exe lives.
13. Click OK, OK, and OK again.
14. Open Command Prompt (or Terminal on Win11)
15. Type: `python --version`
16. You should see `Python 3.11.3` (or your version) and no errors.

You now have python on your system and are ready to continue. It is important that you DO NOT use the python installation from the Microsoft Store, as it is missing many key features.

# Installing Visual Studio Code

So, now we can install Visual Studio Code. Visual Studio Code (or VSCode, or just Code from here on out) is a feature-rich Integrated Development Environment (IDE) that is lightweight, but is also a lot quicker and easier to use than something like Visual Studio. It has way more useful features than the Arduino IDE, but isn't as loaded as Visual Studio or something paid from JetBrains. We don't need all those features, they will just slow us down for what we are doing. Then again, we want a better Git experience and actual documentation, so we need more than just the Arduino IDE or Notepad++.

Let's get started.

1. Go to https://code.visualstudio.com/download
2. Download the correct installer for your platform. I'm assuming Windows here.
3. Run the downloaded file.
4. Follow the setup wizard and wait for VSCode to install
5. Once VSCode launches, click the account icon above the settings gear at the bottom left corner
6. Sign in to GitHub, your Microsoft Account (probably shouldn't use a school account for this), or both (I do both)
7. [OPTIONAL] Pick a fun color scheme extension from the "Extensions" menu on the left side action bar! (It looks like a square with a quarter removed)
8. Move on to Configuring VSCode

So now you have VS Code installed. Take some time now to familiarize yourself with how it works. Your editor is in the center, terminal along the bottom for when you need it, and a the explore tab will show the contents of the folder you open. VSCode uses "workspaces" to save your code, which is just a fancy name for opening a folder and displaying its contents on the left side. VSCode also has extensions, which are third party apps that can add more features to your editor. We will be installing some shortly.

### Installing the PlatformIO Extension

PlatformIO is a really cool extension for VSCode that allows us to edit projects for Arduino boards, Teensy boards, and you name it. PlatformIO handles all the build flag settings, board specific libraries, specific libraries, and deploying to the microcontroller, and is much easier to manage than the Arduino IDE. It also doesn't use weird *.ino files for source code, hidden Arduino.h imports and the like. PlatformIO also supports debugging microcontroller code live, however the Teensy 4.1 doesn't support this by itself. Installation is simple.

1. Go to the Extensions tab in Visual Studio Code
2. Search for `PlatformIO`
3. Click on "PlatformIO IDE" (it has an ant-looking orange icon)
4. Click Install
5. Wait. PlatformIO takes a little while to install.
6. When it is done, you will see an ant icon on the left side action bar and the PlatformIO "home page" should open.
7. After PlatformIO does its thing, search for the `C/C++` extension from Microsoft. Make sure it is installed.

Now close Visual Studio Code after everything finishes installing. You should be almost ready to go, now we just have to clone our repo.

# Cloning This Repository

Now we are going to "clone" (remember download) our code. Follow these steps:

1. Open GitHub Desktop
2. Click File > Clone Repository
3. Click URL
4. Select the "URL or username/repository" text box
5. Paste: https://github.com/Sw3d15h-F1s4/PTERODACTYL-Flight-Code
6. Choose a local path.
7. Click blue "Clone" button
8. Click "Fetch Origin"
9. Click "Open in Visual Studio Code"

Now you will see PlatformIO start working, and it will take a few minutes to download the required libraries for the Teensy and for our GPS, OLED, Pressure Sensor, and Gyro. Eventually, you will see a file called platformio.ini open, which is a config file to tell PlatformIO which libraries we need, what version, what board, and how to build our project. You shouldn't have to edit this.

Look on the left side of VSCode, in the explorer. You should see a few folders:

- .pio
- .vscode
- include
- lib
- src
- test

and a few files

- .gitignore
- platformio.ini
- README.md

The .pio folder holds the toolchain for building the hex file to deploy to the Teensy, as well as any libraries we downloaded. The .vscode folder holds specific settings that VS Code will load whenever this project is open. These are auto generated by PlatformIO to make sure your instance of VSCode is compatible with our code. The include directory could be used to house any global header files, but seeing as how our entire project is one source file and a header this is a bit overkill and so I didn't use it. The lib folder holds the custom libraries for our project, which in this case are the libraries written for the LEDs, the pressure sensor, and a wrapper for the screen library. These helper files haven't been published on a GitHub anywhere, so PlatformIO can't download them automatically. This is why they are included in the lib folder and posted to our repo. The src folder holds the source code we are concerned with. The test folder can be used to program some build tests to make sure our code is functioning as we expect it to, but for such a small codebase these aren't really useful to us.

The .gitignore file is special. It contains a list of folders and files that Git should NEVER push to the repository. This includes the .pio folder and the .vscode folder, which contain settings specific to your computer. If we were to sync those settings with everyone, well there's no guarantee my settings will work for you and vice versa. Also, the public libraries aren't sent to Git to save space and make sure we don't accidentally edit them. Only source code and project configurations should be sent to Git. The platformio.ini file has specific build instructions and specifies libraries. The README.md file is what you can see on the homepage of our GitHub repo.

From here, open up the src folder and click on main.cpp. This is the code for our project. main.h is the header file for this code, and contains all the global declarations and function declarations. In C/C++, you can only call a function that has already been defined, so you need to define everything at the top of the file before using it. A header file, when #include -ed at the top of your source file, just copy-pastes its contents at the top of your source file, but allows for organized coding. For now, I'm not going to get into the weeds on proper C++ practice, I'll leave that as an exercise for you to learn about.


# Workflow

So now you have the code downloaded to your computer, the IDE set up, and everything appears ready to go. Let's find out if everything is working. Open the main.cpp file. In the upper right hand corner there should be a check mark, click it. (If you see an arrow there should be a drop down right next to it, click that and select Verify). Also, there is a verify check button in the bar along the bottom of the screen. You can also press Ctrl+Shift+P then type `PlatformIO: Build` or just `Build` and hit enter (the Ctrl+Shift+P menu is very helpful!), or you can even hit Ctrl+Shift+B and hit enter to build as well. If this seems like a lot, that is because it is. You only need to know one way to do things, but VSCode offers almost every way imaginable to do many different functions. Play around with what you like, and don't be afraid to change VSCode settings or keybinds to better fit your needs (I use Vim mode in VSCode to completely change everything, for example). By the time you finish reading this, you should hopefully see some output in the terminal at the bottom of the screen. Eventually you should get a "SUCCESS" at the bottom. If this "SUCCESS" shows up then great! Everything is working! You can deploy the code to the Teensy by connecting via USB (ensure battery is OFF) and using the Upload button (bottom row, or on the top in the dropdown). If you get an error without modifying any of the code, let me know and we can try to work it out.

If you modify the code and you get an error, that's ok! Its natural to get errors when programming in C++, you basically can't write working code your first try. Look at the "Problems" tab in the terminal pane and see if there are any Errors (red X), there will be a warning about strncpy but that is the GPS library's fault and not your own, and the warning it is talking about is actually intended behavior here (the GPS doesn't need the null terminator). C++ is a pain like that sometimes! Anyway, as we keep going maybe I'll write more guides, but this should be enough to get you started.


# READ READ READ THE CODE

The best way for you to learn what is going on is to READ THE CODE. The code I've included has had some of the original functionality removed, such as selecting what GPS module or what gyro we are using since we already know this information. You can hover your mouse over a function to see if it has documentation written by me in it, or if it is from a public library try googling the library for documentation. You can also hold Ctrl and left click on an expression to see where it is defined or declared at, and you can right click on a definition to see where it is used (References), etc. Get a feel for VSCode by navigating the project and learn what the main.cpp code is doing, how it works, etc. As always, feel free to reach out with questions.