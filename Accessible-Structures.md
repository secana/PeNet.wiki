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
* DataDirectory (Array with pointers and size to all data directories)

## IMAGE_DATA_DIRECTORY
* VirtualAddress
* Size

## IMAGE_SECTION_HEADER
* Name
* PhysicalAddress
* VirtualSize
* VirtualAddress (Offset in memory)
* SizeOfRawData
* PointerToRawData (Offset in file)
* PointerToRelocations
* PointerToLinenumbers
* NumberOfRelocations
* NumberOfLinenumbers
* Characteristics (RWX)

## IMAGE_IMPORT_DESCRIPTOR
* OriginalFirstThunk (Characteristics)
* TimeDateStamp
* ForwarderChain
* Name (Name of module/DLL)
* FirstThunk

## IMAGE_THUNK_DATA
* AddressOfData (Ordinal/ForwarderString/Function)

## IMAGE_IMPORT_BY_NAME
* Hint
* Name

## IMAGE_EXPORT_DIRECTORY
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

## IMAGE_RESOURCE_DIRECTORY
* Characteristics
* TimeDateStamp
* MajorVersion
* MinorVersion
* NumberOfNameEntries
* NumberOfIdEntries
* DirectoryEntries []

## IMAGE_RESOURCE_DIRECTORY_ENTRY
* Name
* ID
* OffsetToData
* OffsetToDirectory
* DataIsDirectory (true/false)
* IsNamedEntry (true/false)
* IsIdEntry (true/false)

## RUNTIME_FUNCTION
* FunctionStart
* FunctionEnd
* UnwindInfo

## UNWIND_CODE
* CodeOffset
* UnwindOp
* Opinfo
* FrameOffset

## UNWIND_INFO
* Version
* Flags
* SizeOfProlog
* CountOfCodes
* FrameRegister
* UnwindCode []
* ExceptionHandler
* FunctionEntry
* ExceptionData []

## WIN_CERTIFICATE
* dwLength
* wRevision
* wCertificateType
* bCertificate

If the certificate if of the type PKCS7 you can access the parsed certificate with the PKCS7 property.
You find all information of contained in the certificate in this structure (issuer, date etc.).