---

## Task Description

As part of a team project, we developed an application based on **Windows Forms App (.NET Framework 4.8)** that allows users to work with 24-bit BMP files.
The main idea was to provide the user with the ability to:

* Open BMP files through the system file dialog
* Create new BMP files with the same headers and dimensions
* Generate new images according to the selected algorithm:

  * Gradient
  * Random colors
  * Coordinate-based colors
* Choose one of three color schemes:

  * RGB
  * BGR
  * GRB
* Save newly created files in BMP format through the system file dialog
* Continue working with the currently opened file without reopening it

Additionally, we implemented **steganography** — the user can embed short text messages into an image by writing each bit of the message into the least significant bit of the BMP color map. The application supports both embedding and reading hidden messages.

We also integrated a **user authentication system** that allows logging in with a username and password and saves the user's activity history:

* Last three opened BMP files
* Last three generation modes used
* Last three embedded or read messages

For convenience, a **Help menu** was added, containing:

* User manual
* Information about the application
* Information about the author

---

## Results

As a result of the project:

* A fully functional visual interface was implemented using Windows Forms
* Correct opening and saving of BMP files was ensured
* Three bitmap generation algorithms with selectable color schemes were developed
* A mechanism for hidden text transmission in BMP files with message reading functionality was implemented
* A simple user authentication system with activity history was added
* A convenient Help menu was created
* Integration with SQL Server was implemented to store session history
* The functionality works stably and has been tested on several BMP files, including embedding and reading messages, as well as saving new images

---

## Conclusions

This project allowed us to strengthen our practical skills in creating desktop applications in C# Windows Forms, working with raster graphics in BMP format, implementing steganographic algorithms, and designing user-friendly interfaces.

The most valuable knowledge gained was in:

* File operations and system file dialogs
* Bitwise operations for steganography
* Interaction with SQL Server for history storage
* Building an interface with **MenuStrip**, **ComboBox**, **PictureBox**, **MessageBox**

The acquired experience can be applied to further development of image processing software, information security tools, and user applications for working with graphic files.
The project demonstrated the importance of teamwork, task distribution, and integration of various modules into a single system.

---

## My Personal Contribution

I was responsible for:

* Designing and implementing the program interface
* Writing the main BMP processing methods (open, save, create new bitmaps)
* Implementing steganography for embedding and reading messages
* Adding the user authentication system
* Creating and populating the Help menu
* Testing and debugging the application
* Preparing the report and documentation

---
