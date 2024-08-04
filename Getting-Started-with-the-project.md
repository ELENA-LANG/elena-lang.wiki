# Getting Started with Elena Lang

Welcome to the Elena Lang project! 

Follow the steps below to get started with the project, from cloning the repository to running the tests.

## Prerequisites
Before you start, make sure you have the following applications installed:

[Visual Studio 2022](https://visualstudio.microsoft.com/vs/)

Note: Building the project on previous versions of Visual Studio may not be possible.

[CMake](https://cmake.org/)

## Steps to Set Up and Build the Project
### 1. Fork the Repository
Go to the [Elena Lang GitHub repository](https://github.com/your-repo-link).

Click on the "Fork" button at the top right of the page to create a copy of the repository under your GitHub account.

![image](https://github.com/user-attachments/assets/ccd77229-683d-486b-8291-90fdc9dde53f)

### 2. Clone the Forked Repository
Open your visual studio.

Choose the "clone a repository" option.

![image](https://github.com/user-attachments/assets/510772bf-9e13-429e-bafb-99d5caf069c1)

Clone the repository:

![image](https://github.com/user-attachments/assets/ea1940bc-c165-4a9f-b240-b27c4e7ac4ec)

the repo location is: https://github.com/your-username/elena-lang.git

Replace your-username with your GitHub username.

Click on the "Clone" button at the bottom right.

### 3. Build and Execute the Project
Click on "File" > "open" > "project/solution".

![image](https://github.com/user-attachments/assets/47f4a4e2-1567-47b8-9bf8-f8e4f1c2e94c)

navigate to the project directory and choose the sln file (path/to/elena-lang/elenasrc3):

![image](https://github.com/user-attachments/assets/c7af44a3-215f-41cc-b56d-6c2f4660391d)

Click "open".


Click on "build" > "build solution" to execute the code.

### 4. Run Test Files

Open PowerShell and navigate to the project directory:

"cd path/to/elena-lang"

Run the recompiler.bat file to build the project:

".\recompiler60.bat"

if everything is working you should get in the end:

--- Passed ---

=== Done ===

After you complete this process, run the test files to ensure everything is working correctly. 

The test executables are located in the project directory at /bin and can be executed directly.

<img width="347" alt="image" src="https://github.com/user-attachments/assets/8924c48d-9b19-4807-b70b-900001ec6b85">
