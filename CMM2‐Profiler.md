# CMM2 Profiler - Analyse your programs
![splashscreen](https://github.com/grimm-git/CMM2Profiler/assets/145220882/b8c43c94-4e96-478c-97a0-3612c3b10f48)

The CMM2Profiler is a small tool to analyze your MMBasic programs. It can read your source code and combine it with profiler data the CMMS has recorded during program execution.

  You have only your source code or only the profiler log?

No Problem: The CMM2 Profiler will read either or and still gives you the possibility to run performance analysis on your code.

<img width="800" alt="CMM2Profiler_About" src="https://github.com/user-attachments/assets/ca630745-3238-4303-a7be-5f47ef427a49" />

# Prerequisites
To use this tool you need your source code and/or a CMM2 Profiler log that you recorded with this version of your source code. Please don't use older logs with already modified code, because the Profiler reference the source with line numbers, which will most likely not match with changed code.

To use the profiler on a CMM2 you have to activate it, run your code and finally save the log file to disk. Assume you are in front of your CMM2 machine and it is waiting for input.
1. activate profiling with OPTION PROFILING ON
2. run your code and take care that most parts are used so the dataset is most complete
3. quit your program, so you are back to console
4. save the log-file with LIST PROFILE CSV
5. and finally deactivate the Profiler with OPTION PROFILING OFF

Line 4 will save the Profiler log as CSV file on your SD-card. This file should have the same name as your program with suffix ".csv". If this is not yet the case, please rename it. Copy this file together with your source code to a machine the CMM2Profiler is installed.

Line 5 is not really necessary, but the Profiler consumes approx. 5% of the performance so it should only be activated, when you use it.

Now you are ready for analyzing.

# The Main Screen
CMM2 Profiler opens with the main command center. Almost everything can be controlled in this window.

To start a session, just open the profiler log or the main file of your source with the File-Menu. Both file names should only differ in suffix ".bas" and ".csv". Then the CMM2 Profiler will load all available data automatically and present it in the main window.

<img width="1181" alt="CMM2Profiler_Main" src="https://github.com/user-attachments/assets/a07ec356-92e4-4478-8de3-273cbefcc9a4" />

# Download
CMM2 Profiler is written in Java and requires a JRE 17 or higher. All other dependencies are included in the zip

Download: [CMM2Profiler_0.4.zip](https://github.com/user-attachments/files/25150986/CMM2Profiler_0.4.zip)

Unpack the archive in a convenient location. You will find the batch file to start in the folder "\bin".


