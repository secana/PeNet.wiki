# File Information
General information about the binary file which can be retrieved from PeNet are explained here.
## File Size
You can access the file size in byte with the property FileSize

```C#
var pe = new PeNet.PeFile(@"c:\windows\system32\calc.exe");
Console.WriteLine($"File Size {pe.FileSize}");
```

## File Hashes
The MD5 can be accessed with the property MD5
```C#
var pe = new PeNet.PeFile(@"c:\windows\system32\calc.exe");
Console.WriteLine($"MD5: {pe.MD5}");
````

The SHA-1 can be accessed with the property SHA1
```C#
var pe = new PeNet.PeFile(@"c:\windows\system32\calc.exe");
Console.WriteLine($"SHA-1: {pe.SHA1}");
````

The SHA-256 can be accessed with the property SHA256
```C#
var pe = new PeNet.PeFile(@"c:\windows\system32\calc.exe");
Console.WriteLine($"MD5: {pe.MD5}");
````

The Import Hash can be accessed with the property ImpHash
```C#
var pe = new PeNet.PeFile(@"c:\windows\system32\calc.exe");
Console.WriteLine($"ImpHash: {pe.ImpHash}");
````