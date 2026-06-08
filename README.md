# FiveM-Spoofer
Hey,

Decided to drop this since I've been sitting on it for a few weeks. Started as a side project out of boredom and it came out alright so figured why not share it. Nothing crazy, it just works for what most people need to get past basic HWID bans on FiveM.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
How FiveM Grabs Your HWIDs
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
FiveM pulls identifiers from 3 main sources.

01 // NVIDIA

They go through a bunch of NVIDIA interfaces to fingerprint your GPU. These are the paths they try to scan from (some might not be wrong I can't bother checking I just block them all):
> NvAdminDevice - device object from the kernel driver (nvlddmkm.sys)
> NvAPI - nvapi64.dll, user-mode GPU management lib
> NvMllDdk - another kernel-mode device object in the driver stack
> nvml - nvml.dll, the lib behind nvidia-smi
You know when you run nvidia-smi -L and see something like GPU-c6b7f4a1-0fab-588c-0bd5-f7c89f769a88? That's exactly what they want. If you don't have an nvidia GPU you're good.


02 // clipc.dll

clipc.dll lives in C:\Windows\System32\. It's Microsoft's Client Licensing Platform Client, originally made for OA 3.0 (tying a Windows key to a specific machine). FiveM uses it to pull a device serial that comes from combined hardware sources. Pretty solid fingerprint since it mixes multiple identifiers together.


03 // NtQueryEaFile

They also query Extended Attributes on certain files through NtQueryEaFile. EA data has hardware info baked in as NTFS metadata, stuff like disk serials and volume identifiers. They just read the buffer and grab whatever's there.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
How It Gets Blocked
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
> NVIDIA + clipc.dll

We just block access to those DLLs and device objects. FiveM tries to open a handle, doesn't get one, gets no data back. No data, no identifier, nothing to ban you, crazy mind[removed] right here. 


> NtQueryEaFile

Well on this one we change change the data that FiveM reads on the buffer and that's pretty much it.

FakeEaBuffer walks the FILE_FULL_EA_INFORMATION linked list and replaces every EA value with pseudorandom bytes using xorshift:
Code:
void FakeEaBuffer(const PVOID buffer, const ULONG length, const ULONG64 seed)
{
    auto entry = static_cast<PFILE_FULL_EA_INFORMATION>(buffer);
    ULONG offset = 0;
    ULONG64 entrySeed = seed;
    while (offset < length)
    {
        if (entry->EaValueLength > 0)
        {
            const PCHAR valuePtr = entry->EaName + entry->EaNameLength + 1;
            for (USHORT i = 0; i < entry->EaValueLength; i++)
            {
                entrySeed ^= (entrySeed << 13);
                entrySeed ^= (entrySeed >> 7);
                entrySeed ^= (entrySeed << 17);
                valuePtr[i] = static_cast<UCHAR>(entrySeed & 0xFF);
            }
        }
        if (entry->NextEntryOffset == 0)
            break;
        offset += entry->NextEntryOffset;
        entry = reinterpret_cast<PFILE_FULL_EA_INFORMATION>(
            static_cast<PUCHAR>(buffer) + offset);
    }
}

The seed comes from a hash of the file handle so the same file always gives you the same spoofed data (obviously). If you want something like a dynamic spoofing mechanism you can either code it or just ask the slop generator to generate the slop you need to get that working lol.
