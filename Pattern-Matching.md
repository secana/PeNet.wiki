# Pattern Matching
The Aho-Corasick pattern matching algorithm implementation from [Pēteris Ņikiforovs](https://github.com/pdonald/aho-corasick) is integrated in the PeNet library.

## Example
This example shows how you can match for strings or for byte pattern in a binary file.
First you have to build a trie, which contains all the patterns you want to match. You can reuse this trie on different
PeFiles. This is useful if you want to match a Virus signature on multiple files.

```C#
var pe = new PeNet.PeFile(@"c:\windows\system32\calc.exe");

var trie = new PeNet.PatternMatching.Trie();

// Add string patterns which should match on ASCII encoded strings in the PE file.
trie.Add("MicrosoftCalculator", Encoding.ASCII, "pattern1");
trie.Add("<assemblyIdentity", Encoding.ASCII, "pattern2");
trie.Add("not in the binary", Encoding.ASCII, "pattern3");

// Add a byte pattern to match for.
trie.Add(new byte[] {0x54, 0x40, 0x00, 0x00, 0xe0, 0x41}, "pattern4");

// Build the trie.
trie.Build();

// Match all pattern in the PE file.
var matches = trie.Find(pe.Buff);
            
foreach (var match in matches)
{
    Console.WriteLine($"Pattern {match.Item1} at offset {match.Item2}");
}
```

The output for this code would be:
```
Pattern pattern1 at offset 2538
Pattern pattern4 at offset 9993
Pattern pattern2 at offset 12450
Pattern pattern2 at offset 12675
```