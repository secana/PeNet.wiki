# Accessible Structures
The following PE structures are currently implemented by PeNet. More will follow until the whole standard is implemented. Thx to [Corkami](https://code.google.com/p/corkami/) for providing the best PE header overview available.
## IMAGE_DOS_HEADER
* e_magic ("MZ" bytes)
* e_cblp
* e_cp (Exe size)
* e_crlc
* e_cparhdr (Exe start)
* e_minalloc
* e_maxcalloc
* e_ss
* e_sp
* e_csum
* e_ip
* e_cs
* e_lfarlc
* e_ovno
* e_res
* e_oemid
* e_oeminfo
* e_res2
* e_lfanew (Offset to NT header)
## IMAGE_NT_HEADERS
* Signature
* FileHeader
* OptionalHeader
## IMAGE_FILE_HEADER
* Machine (CPU architecture)
* NumberOfSections
* TimeDateStamp
* PointerToSymbolTable
* NumberOfSymbols
* SizeOfOptionalHeader
* Characteristics (Exe/Dll, relocations)
## IMAGE_OPTIONAL_HEADER
* Magic (32 bit or 64 bit)
* MajorLinkerVersion (Required with singatures)
* MinorLinkerVersion
* SizeOfCode
* SizeOfInitializedData
* SizeOfUninitializedData
* AddressOfEntryPoint (Address where code execution starts)
* BaseOfCode
* BaseOfData
* ImageBase (Suggested address where the image should be mapped)
* SectionAlignment (Alignment of the section = 2^y)
* FileAlignment (Alignment of the file = 2^x)
* MajorOperatingSystemVersion
* MinorOperatingSystemVersion
* MajorImageVersion
* MinorImageVersion
* MajorSubsystemVersion
* MinorSubsystemVersion
* Win32VersionValue
* SizeOfImage
* SizeOfHeaders
* CheckSum (Only used for drivers)
* Subsystem (Exe/driver etc.
* DllCharacteristics (NX, AppContainer, ...)
* SizeOfStackReserve
* SizeOfStackCommit
* SizeOfHeapReserve
* SizeOfHeapCommit
* LoaderFlags
* NumberOfRvaAndSizes
* DataDirectory
## IMAGE_DATA_DIRECTORY
* 
* 
* 
* 
* 