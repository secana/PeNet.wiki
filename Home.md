# PeNet
The PeNet library allows the parsing of Windows PE headers with the .Net framework. The library is fully implemented in C# and has no dependencies on the native Windows API.

Furthermore the possibility to create import hashes (ImpHash) is given. These hashes are often used in malware analysis and until now, no C# library supported the ImpHash algorithm.

## Basic Usage
In this chapter the basic usage of the library is explained.
### Open a PE file
Add the library to your project. To open and parse a PE file you have to option. You can open a file on disk or parse a byte array of a PE file.

`var peHeader1 = new PEHeader(@"C:\Windows\System32\kernel32.dll");`

`var bin = File.ReadAllBytes(@"C:\Windows\System32\kernel32.dll");
var peHeader2 = new PEHeader(bin);`

### Accessible Structures
* PEHeader
    * MSDOSHEADER
        * MZ
        * lastSize
        * PageInFiles
        * relocations
        * headerSizeInParagraph
        * MinExtraParagraphNeeded
        * MaxExtraParagraphNeeded
        * InitialRelativeSS
        * InitialRelativeSP
        * checksum
        * InitialIP
        * InitialRelativeCS
        * FileAddOfRelocTable
        * OverlayNumber
        * OEMIdentifier
        * OEMInformation
        * OffsetPEToSignature
    * PESIGNATURE
        * PESignature
    * COFFHEADER
        * TargetMachine
        * NumberOfSections
        * TimeDateStamp
        * PointerToSymbolTable
        * NumberOfSymbols
        * SizeOfOptionalHeaders
        * Characteristics
    * STANDARDFIELDS
        * Exe (decimal number 267 for 32 bit and 532 for 64 bit)
        * lnMajVer (The version, in x.y format of the linker used to create the PE)
        * lnMnrVer 
        * SizeOfCode (Size of the .text section)
        * SizeOfInitializedData (Size of .data section)
        * SizeOfUninitializedData
        * AddressOfEntryPoint
        * BaseOfCode (RVA of the .text section)
        * BaseOfData (RVA of the .data section)
    * WINDOWSSPECIFICFIELDS

