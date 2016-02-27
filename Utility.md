# Utility Class
The Utility class provides function which are useful if you work with PE files.
## Resolve Functions
Resolve functions are little helpers which will interpret the values of some PE file properties. The values in the PE file are converted to a human readable string with some meaning.
### Resolve the machine type
To resolve the machine type of the PE file you can use the following code snipped.
The machine type describes for which processor type the PE file was compiled.
```C#
var peFile = new PeNet.PeFile("c:\windows\system32\calc.exe");
Console.WriteLine(PeNet.Utility.ResolveTargetMachine(peFile.ImageNtHeaders.FileHeader.Machine));
```
Output: `Intel 368`
### Resolve the Characteristics (EXE/DLL)
The characteristics describes if the PE files is an EXE or DLL. Both flags are possible, too.
```C#
var peFile = new PeNet.PeFile("c:\windows\system32\calc.exe");
Console.WriteLine(PeNet.Utility.ResolveCharacteristics(peFile.ImageNtHeaders.FileHeader.Characteristics));
```
Output: `EXE`