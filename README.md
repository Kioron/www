# www
w

Investigation lifecycle 
Identify
Collect
Acquire
Preserve
Analyse
Interpret
Report 

ACPO principles
P1: Do not alter evidence
P2: If unavoidable -> competent + explainable
P3: Audit trail / reproducibility
P4: Case officer responsible 

Chain of custody
Who
When
Why
What happened 

Timestamps and file systems
MACB table
M -> Modified
A -> Accessed
C -> MFT changed
B -> Born/Created 

FAT vs NTFS
NTFS -> UTC
FAT -> local time 

Timezone reminder
Check:
- timezone
- daylight savings
- BIOS clock
- NTP sync 

Timestap traps
Created > Modified
-> likely copied later

MFT changed != content modified

Moving across volumes
= copy + delete

Deleted files and recovery

Deleted != erased

MFT may still exist

Unallocated space may contain data

Magic bytes table
JPEG -> FF D8 FF
PDF  -> 25 50 44 46
ZIP  -> 50 4B
PNG  -> 89 50 4E 47

File carving tools
foremost
scalpel
file

Linux commands reminder
Files metadata
file <file>
stat <file>
strings <file>
xxd <file>
hexdump -C <file> 

Hashing
md5sum <file>
sha256sum <file>

Imaging
dd if=<src> of=<dst> 

Binary analysis
nm --extern-only --dynamic <binary>
ldd <binary>
objdump -d <binary> 

Mounting
mount -o ro
mount -o rw 

Integrity / Acquisition

Proper acquisition
Bitwise copy
Hash verify
Write blocker
Documentation 

Drag and drop is bad because:
Misses:
- deleted files
- slack
- metadata 

Verification workflow
1. Hash source
2. Image
3. Hash image
4. Compare 

Endianness + Hex 
Little endian
0x1234 -> 34 12
Big endian
0x1234 -> 12 34

LD preload exercise
LD_PRELOAD:
load malicious library first
LD_LIBRARY_PATH:
controls runtime library search path

Commands
nm --extern-only --dynamic
man puts
gcc -shared -fPIC 

Timeline workflow
1. Identify evidence sources
2. Extract timestamps
3. Cross-reference artefacts
4. Build timeline
5. Avoid speculation

Common evidence sources
UserAssist
MRU
RecentDocs
.lnk files
MFT

Important mindset for forensic analysis
Evidence first
Interpretation second

Traps to look out for
Deleted != erased
NTFS != FAT time handling
Mounting RW may modify evidence
MFT changed != file modified
Timezone errors can invalidate timeline
Drag-drop != forensic acquisition
Do not speculate beyond evidence

Possible quick search
ntfs macb timestamps
fat timestamp decode
rot13 decoder
linux magic bytes
little endian example
sha256sum syntax
mount readonly linux
