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
    * MSDOSHeader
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
    * PESignature
        * PESignature
    * COFFHeader
        * TargetMachine (Can be resolved to a string with the ResolveTargetMachine method)
        * NumberOfSections
        * TimeDateStamp
        * PointerToSymbolTable
        * NumberOfSymbols
        * SizeOfOptionalHeaders
        * Characteristics (Can be resolved to a string with the ResolveCharacteristics method)
    * StandardFields
        * Exe (decimal number 267 for 32 bit and 532 for 64 bit)
        * lnMajVer (The version, in x.y format of the linker used to create the PE)
        * lnMnrVer 
        * SizeOfCode (Size of the .text section)
        * SizeOfInitializedData (Size of .data section)
        * SizeOfUninitializedData
        * AddressOfEntryPoint
        * BaseOfCode (RVA of the .text section)
        * BaseOfData (RVA of the .data section)
    * WindowsSpecificFields
        * ImageBase (Preferred location in memory for the module base)
        * SectionAlignment
        * FileAlignment
        * MajorOSVersion
        * MinorOSVersion
        * MajorImageVersion
        * MinorImageVersion
        * MajorSubSystemVersion
        * MinorSubSystemVersion
        * Win32VersionValue
        * SizeOfImage
        * SizeOfHeaders
        * Checksum (Only used to verify validity of modules being loaded into kernel space)
        * Subsystem (The Windows subsystem that will be invoked to run the executable. Can re resolved with the ResolveSubsystem method.)
        * DllCharacteristics
        * SizeOfStackReserve
        * SizeOfStackCommit
        * SizeOfHeapReserve
        * SizeOfHeapCommit
        * LoaderFlags
        * NumberOfRVAansSizes
    * DataDirectories
        * edataOffset
        * edataSize
        * idataOffset
        * idataSize
        * rsrcOffset
        * rsrcSize
        * pdataOffset
        * pdataSize
        * AttributeCertificateOffsetImage
        * AttributeCertificateSizeImage
        * relocOffsetImage
        * relocSizeImage
        * debugOffset
        * debugSize
        * Architecture1
        * Architecture2
        * GlobalPtrOffset
        * Zero
        * tlsOffset
        * tlsSize
        * LoadConfigTableOffsetImage
        * LoadConfigTableSizeImage
        * BoundImportTableOffset
        * BoundImportTableSize
        * ImportAddressTableOffset
        * ImportAddressTableSize
        * DelayImportDescriptorOffsetImage
        * DelayImportDescriptorSizeImage
        * CLRRuntimeHeaderOffsetObject
        * CLRRuntimeHeaderSizeObject
        * ImageExportDirectory
            * Characteristics
            * TimeDateStamp
            * MajorVersion
            * MinorVersion
            * Name
            * Base
            * NumberOfFunctions
            * NumberOfNames
            * AddressOfFunctions
            * AddressOfNames
            * AddressOfNameOrdinals
        * ExportFunctions []
            * Address
            * Name
            * Ordinal
        * ImageImportDescriptors []
            * OriginalFirstThunk
            * TimeDateStamp
            * ForwarderChain
            * Name
            * FirstThunk
            * ImageThunkData32
                * ForwarderString
                * Function
                * Ordinal
                * AddressOfData
                * ImageImportByName []
                    * Hint
                    * Name
            * NameResolved
    * SectionTable
        * SectionHeader []
            * SectionHeaderName
            * VirtualSize
            * VirtualAddress
            * SizeOfRawData
            * PointerToRawData
            * PointerToRelocations
            * PointerToLineNumbers
            * NumberOfRelocations
            * NumberOfLineNumbers
        * SectionFlags (Can be resolved to individual flags with the ResolveSectionFlags method)