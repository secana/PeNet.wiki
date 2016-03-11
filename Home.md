# PeNet
The PeNet library allows the parsing of Windows PE headers with the .Net framework. The library is fully implemented in C# and has no dependencies on the native Windows API. The only exception is the functionality to verify a PE file signature, since .Net has no API for it, the native API is used here transparently.
See http://geekswithblogs.net/robp/archive/2007/05/04/112250.aspx for the code used to check the signature.

Furthermore the possibility to create import hashes (ImpHash) is given. These hashes are often used in malware analysis and until now, no C# library supported the ImpHash algorithm.

## Basic Usage
In this chapter the basic usage of the library is explained.

### Install
The PeNet is available as a NuGet Package and can be added directly to Visual Studio.

### Open a PE file
Add the library to your project. To open and parse a PE file you have to option. You can open a file on disk or parse a byte array of a PE file.

```C#
var peHeader1 = new PeNet.PeFile(@"C:\Windows\System32\kernel32.dll");
```

```C#
var bin = File.ReadAllBytes(@"C:\Windows\System32\kernel32.dll");
var peHeader2 = new PeNet.PeFile(bin);
```

### Work with the PE header
The parsed PE header you get is split into multiple modules and sub-modules. To see how the parser structures the PE header and which information can be found where see the [Accessible Structures](https://github.com/secana/PeNet/wiki/Accessible-Structures) page.
Here are a few little examples.

Get the file alignment of the pe file:

```C#
var fileAlignment = peHeader.WindowsSpecificFields.FileAlignment;
```

Get the imported functions of the pe file:

```C#
var if = peHeader.peHeader.DataDirectories.ImageImportDescriptors;
```

Get the exported function of the pe file:

```C#
var ef = peHeader.DataDirectories.ExportFunctions;
```

### To String
Any of the pe header modules has a ToString() method. 
For example to get the MSDOSHEADER as a string you can use:

```C#
var s = peHeader.MSDOSHeader.ToString();
```

If you want the whole pe file as a string you can simple type:

```C#
var pe = peHeader.ToString()
```

This will give you all information contained in the PE header. Usually this is a lot due to imported and exported functions.

### Import Hash
The GetImpHash() method computes the import hash for the PE file. 

```C#
var ih = peHeader.GetImpHash();
```

Alternatively you can access the import hash with the property ImpHash.
```C#
var ih = peHeader.ImpHash
``` 

The algorithm works like the following:

Resolve ordinals to function names when they appear and convert DLL name and function name to lower case. Now, remove the file extension from the imported module names. Store all strings in an ordered list and generate a MD5 over the list. The DLLs oleaut32, ws2_32 and wsock32 have a lot of ordinals without function names. That's why these DLL function names are resolved manually. This implementation is equal to the [pefile](https://code.google.com/p/pefile/) 1.2.10-139 implementation of the ImpHash.