Welcome to the Create-dll-for-Zemax-by-Visual-Studio-2017 wiki!

This article explains (1) how to create a dll file that could be used by Zemax, (2) necessary changes in the cpp file.
This tutorial and code are useful, but I can't guarantee they are efficient. K-correlation.c is used as an example, and changed to myK-correlation.cpp.

# Reference
- [Walkthrough: Create and use your own Dynamic Link Library (C++)](https://docs.microsoft.com/en-us/cpp/build/walkthrough-creating-and-using-a-dynamic-link-library-cpp?view=vs-2017)
- [How to Compile a User-Defined Surface](https://customers.zemax.com/os/resources/learn/knowledgebase/how-to-compile-a-user-defined-surface)  
In fact, I will just unify the two references, because the second reference is based on Visual C++ 6, and make some necessary changes for the source file.

# Prerequisites
Microsoft Visual Studio 2017 should be installed with **Desktop development with C++**, see the[reference (1)](https://docs.microsoft.com/en-us/cpp/build/walkthrough-creating-and-using-a-dynamic-link-library-cpp?view=vs-2017) and [Install Visual Studio 2017](https://docs.microsoft.com/en-us/visualstudio/install/install-visual-studio?view=vs-2017)

# Create the DLL project
1. On the menu bar, choose **File > New > Project** to open the **New Project** dialog box.
1. In the left pane of the **New Project** dialog box, expand **Installed** and **Visual C++** if necessary, and then choose **Windows Desktop**. In the center pane, select **Windows Desktop Wizard**. Enter `Lorentzian` in the **Name** box to specify a name for the project.
1. Choose the **OK** button to dismiss the **New Project** dialog and start the **Windows Desktop Project** wizard.
1. In the **Windows Desktop Project** wizard, under **Application type**, select **Dynamic Link Library (.dll)** {{font color|red|and **Empty Project**.}}
1. Choose the **OK** button to create the project.
1. In **Solution Explorer**, if it is not already selected, select the **MathLibrary** project under **Solution 'myK-correlation'**.
1. On the menu bar, choose **Project** > **Properties**.
1. In the left pane of the **Property Pages** dialog box, select **Preprocessor** under **Configuration Properties** > **C/C++**. Check the contents of the **Preprocessor Definitions** property.
1. At the top of the **Property Pages** dialog, change the **Configuration** drop-down to **All Configurations**.
1. In the property pane, select the drop-down control next to the edit box for **Preprocessor Definitions**, and then choose **Edit**.
1. In the top pane of the **Preprocessor Definitions** dialog, add a new symbol, `MYK-CORRELATION_EXPORTS`.
1. Select **Code Generation** under **Configuration Properties** > **C/C++**, in the drop-down of **Enable Parallel Code Generation**, select **Yes (/Qpar)**.
1. Select **Build** > **Configuration Manager**, choose **Release** replacing **Debug**. Choose **x64** for 64-bit Zemax.
1. Copy the **Lorentzian.cpp** to the folder **Lorentzian/Lorentzian/**.
1. In **Solution Explorer**, right-click the **Source File**, and add the **Lorentzian.cpp**.
1. Folowing headers are included, which are different from the c files in Zemax directory.  
<code>#include <stdlib.h>  
#include <string.h>  
#include <stdio.h>  
#include <cmath>  
#include <iostream>  
#include <Windows.h>  
#include <iomanip>  
#include <map>  
#include <random></code>
1. Select **Build** > **Build Solution** or **Rebuild solution** to create **Lorentzian.dll** file, in the directory of **Lorentzian/Release** or **Lorentzian/Lorentzian/x64/Release**.
