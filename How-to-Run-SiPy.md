This section is only applicable if you are running SiPy after [Installation by Forking](https://github.com/mauriceling/sipy/wiki/Installation#installation-by-forking). 

Before running SiPy, [Installation by Forking](https://github.com/mauriceling/sipy/wiki/Installation#installation-by-forking) must be completed. Only then, you can activate the required Python Virtual Environment. I named this SiPy-specific Python Virtual Environment as "sipy"; hence, I will use [Conda](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) ```activate``` command to activate sipy environment as ```activate sipy```. After which, I navigate to my SiPy folder before launching SiPy with ```python sipy.py``` command.

The series of steps is demonstrated here:

```
(base) C:\Users\mauri>activate sipy

(sipy) C:\Users\mauri>cd ..\..\Dropbox\MyProjects\sipy

(sipy) C:\Dropbox\MyProjects\sipy>python sipy.py

SiPy - Statistics in Python
Release (Under Development After) 0.6.0 (Otoro-Chutoro Continuum) dated 03 May 2025
https://github.com/mauriceling/sipy
Type "copyright", "credits" or "license" for more information.
Type "citation" for information on how to cite SiPy or SiPy packages in publications.
To exit this application, type "exit".

SiPy: 1 >>>
```

To launch the basic GUI, use ```python sipy.py bgui``` instead of ```python sipy.py```.

To launch the JupyterLab with SiPy kernel, use ```python sipy.py jupyter``` instead of ```python sipy.py```.

### Scripting System
1. The command format to execute a script is ```python sipy.py script_execute <relative path to script>```. For example; to execute test script for normality test (file path = ```test_scripts\normality.sipy```), the command will be ```python sipy.py script_execute test_scripts\normality.sipy```. Similarly, to run all of the available tests will be ```python sipy.py script_execute test_scripts\all-test.sipy```. 
1. If there is a requirement to generate a merged script, ```script_merge``` option should be used. For example, ```python sipy.py script_merge test_scripts\all-test.sipy``` will merge all the test scripts into one big test script file but it will just be printed in the screen. To save the merged script, just pipe it out as ```python sipy.py script_merge test_scripts\all-test.sipy > merged_test_file.sipy```.

