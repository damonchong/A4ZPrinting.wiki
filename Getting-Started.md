Welcome to the A4ZPrinting wiki!

# Step-by-step guide
1. Download Visual Studio Community 2019 or later from [Microsoft Visual Studio website](https://visualstudio.microsoft.com/). 
2. Download [SharpZebra](https://github.com/rkone/sharpzebra) and build the Visual Studio solution. Take note of the location of SharpZebra.dll, it should be under the directory: Com.SharpZebra\bin\Debug\net20\
3. Download the entire A4ZPrinting solution. There are 2 projects, A4ZPrinting which is a class library project and TestA4ZPrinting which is a Windows application project. 
4. In the A4ZPrinting project add a reference to the SharpZebra.dll (see step 2) into the list of DLLs used in project. Then just build the entire solution in Visual Studio.
5. Run the solution with TestA4ZPrinting as the startup project. Click on the **Standard** and **Left Justified** buttons to see the generated ZPL commands in the output window. Follow the code in _btnStandard_Click_ and _btnLeftJustified_Click_ to get a feel how the library is designed and how it is executed.