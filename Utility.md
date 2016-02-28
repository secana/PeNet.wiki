# Utility Class
The Utility class provides function which are useful if you work with PE files.
## RVA to raw file address
If you work with PE files on disk, you need to compute the offset of a variable in the file from a given relative virtual address (RVA). To handle this task, the Utility class provides the RVAtoFileMapping function.
The code below shows how the RVA of the entry point can be converted in the raw file offset.
```C#
var pe = new PeNet.PeFile(@"c:\windows\system32\calc.exe");
var ep = pe.ImageNtHeaders.OptionalHeader.AddressOfEntryPoint;
Console.WriteLine($"Entry Point RVA: {ep}");
Console.WriteLine($"Entry Point Raw: {PeNet.Utility.RVAtoFileMapping(ep, pe.ImageSectionHeaders)}");
```

Output:
```
Entry Point RVA: 8928
Entry Point Raw: 5856
```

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
Output:
```
File Characteristics
RelocStripped                 :     False
ExecutableImage               :      True
LineNumbersStripped           :     False
LocalSymbolsStripped          :     False
AggressiveWsTrim              :     False
LargeAddressAware             :     False
BytesReversedLo               :     False
Machine32Bit                  :      True
DebugStripped                 :     False
RemovableRunFromSwap          :     False
NetRunFroMSwap                :     False
System                        :     False
DLL                           :     False
UpSystemOnly                  :     False
BytesReversedHi               :     False
```
### Resolve the Resource Identifier
The resource identifier in the resource section describes what type of resource the resource is, if
it's not a named resource.
```C#
var pe = new PeNet.PeFile(@"c:\windows\system32\calc.exe");
var id = pe.ImageResourceDirectory[0].DirectoryEntries[0].ID;
Console.WriteLine(PeNet.Utility.ResolveResourceId(id));
```
Output: `Icon`
### Resolve the Subsystem
The subsystem describes which subsystem Windows uses to execute the application. Mostly it's "Windows/GUI" or "Windows non-GUI".
```C#
var pe = new PeNet.PeFile(@"c:\windows\system32\calc.exe");
var subsystem = pe.ImageNtHeaders.OptionalHeader.Subsystem;
Console.WriteLine(PeNet.Utility.ResolveSubsystem(subsystem));
```
Output: `Windows/GUI`
### Resolve the Section Flags
The section flags (characteristics) describing the different modes of a section. For e.g, if the section contains code and is executable. The example below show the section flags for the first section of calc.exe.
```C#
var pe = new PeNet.PeFile(@"c:\windows\system32\calc.exe");
var characteristics = pe.ImageSectionHeaders[0].Characteristics;
var flags = PeNet.Utility.ResolveSectionFlags(characteristics);
foreach(var flag in flags)
    Console.WriteLine(flag);
```
Output:

```
IMAGE_SCN_CNT_CODE
IMAGE_SCN_MEM_EXECUTE
IMAGE_SCN_MEM_READ
```