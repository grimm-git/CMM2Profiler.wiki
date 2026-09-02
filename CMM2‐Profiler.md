# CMM2 Profiler - Analyse your programs
![splashscreen](https://github.com/grimm-git/CMM2Profiler/assets/145220882/b8c43c94-4e96-478c-97a0-3612c3b10f48)

The CMM2Profiler is a small tool to analyze your MMBasic programs. It can read your source code and combine it with profiler data the CMMS has recorded during program execution.

  You have only your source code or only the profiler log?

No Problem: The CMM2 Profiler will read either or and still gives you the possibility to run performance analysis on your code.

<img width="800" alt="CMM2Profiler_About" src="https://github.com/user-attachments/assets/ca630745-3238-4303-a7be-5f47ef427a49" />

## Prerequisites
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

## The Main Screen
CMM2 Profiler opens with the main command center. Almost everything can be controlled in this window.

To start a session, just open the profiler log or the main file of your source with the File-Menu. Both file names should only differ in suffix ".bas" and ".csv". Then the CMM2 Profiler will load all available data automatically and present it in the main window.

<img width="800" alt="CMM2 Profiler Main Windoow" src="https://github.com/user-attachments/assets/ded1da4f-4a41-41e5-a045-0aec4c27c0b1" />

In the top left corner the name of the loaded program is shown and in the top right corner you can see which data CMM2Profiler has loaded. If you see "**Source & Profiler Data**" everything is perfect. If you see something like "**Source only**" or "**Profiler Data only**", only this part of data has been loaded. If this was your intention, everything is fine. Otherwise, please check the file naming.

### The Source Window
On the left side your source code is shown. Some lines, which are not relevant for performance analysis were removed in the display. Furthermore, a source structure has been added which indents certain parts of the code for easier readability, even though you didn't have this in your original code.

Include files and functions/subs can be folded by clicking on the small arrows in front of those lines.

The unit of the time column can be changed to suit your needs. Just select the unit in the "Source Time" section of the command tablet.

### The Function Window
On the right side all found functions and subs are listed. Functions and subs come with their own aggregated Profiler data.

You can sort each column by clicking repeatedly on the column head until you reached the sequence you want.

If you click directly on a function/sub name, the source window jumps to that function and the command table provides some extra buttons "Ref #??" to jump to function/sub calls in the source. This way you can easily move in the source and analyze a specific function or sub.

You can configure the time unit for the function list independently from the source window in the "Function Time" section of the command tablet.

### The Command Tablet
The command tablet is the area below the source window. All interactive commands are located here.

The Analyzer buttoin starts the CMM2 Profiler Analyzer.

### The Analyzer
The Analyzer is a tool to analyze certain aspects of the source code and give hints how the performance could be improved. The Analyzer based only on the source code. That means it works as well, if you don't have any profiler data.

<img width="800" alt="CMM2 Profiler Analyzer" src="https://github.com/user-attachments/assets/e276d556-46be-449e-867e-0f92ba4ed5b9" />

On the left side you see the available reports. Generate a report by clicking on it. It will then apear in the right part of the window.

To search something in the current report, you can use the search field above the report. It is a full text search. With ENTER you jump to the next found element.


## Download
CMM2 Profiler is written in Java and requires a JRE 17 or higher. All other dependencies are included in the zip

Download: [CMM2Profiler_0.4.1.zip](https://github.com/user-attachments/files/25348196/CMM2Profiler_0.4.1.zip)

Unpack the archive in a convenient location. You will find the batch file to start in the folder "\bin".
