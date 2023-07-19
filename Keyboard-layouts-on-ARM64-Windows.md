I got myself an ARM PC with Windows, just so I could play with this project.

Notably, ARM64 installations have three different versions of keyboard layout drivers: one in `Windows\System32` (ARM64 build), one in `Windows\SysArm32` (ARM32 build), and one in `Windows\SysWOW64` (x86 build). This is somewhat surprising, knowing that the OS can run both x86 and x86-64 executables, but has only one DLL for both variations, whereas x86-64 windows uses separate keyboard layout DLLs for 32-bit and 64-bit apps.

Here's a screenshot with all these files for one default layout listed (as well as their package locations):
![ARM64 keyboard layout drivers](https://user-images.githubusercontent.com/2812673/207115060-c68a051a-f057-415a-bd95-cf3ca7830d01.png)

And here's what the `file` command in Linux says about each one:
```
./SysArm32/KBDLT1.DLL: PE32 executable (DLL) (native) ARMv7 Thumb, for MS Windows
./System32/KBDLT1.DLL: PE32+ executable (DLL) (native) Aarch64, for MS Windows
./SysWOW64/KBDLT1.DLL: PE32 executable (DLL) (native) Intel 80386, for MS Windows
```
Notably, the one in SysWOW64 is reported as `Intel 80386` (32-bit!).

For comparison, here's what `file` says the layout files produced by MSKLC:
```
./ltenh/amd64/ltenh.dll: PE32+ executable (DLL) (native) x86-64, for MS Windows
./ltenh/i386/ltenh.dll:  PE32 executable (DLL) (native) Intel 80386, for MS Windows
./ltenh/ia64/ltenh.dll:  PE32+ executable (DLL) (native) Intel Itanium, for MS Windows
./ltenh/wow64/ltenh.dll: PE32 executable (DLL) (native) Intel 80386, for MS Windows
```

Quite unexpectedly, just placing the ARM64 layout DLL file under `System32` makes it possible to use that layout in the following applications I've tried, each targeting a different CPU: 
- Windows Notepad (**native ARM64**)
- AkelPad (**ARM32 build**)
- Notepad2 (**X86 and AMD64 builds**)

With it all working fine as-is, I'm quite unsure why Microsoft installs its own layouts for all three architectures, unless its for apps like MSKLC to work, which (presumably) talk to these DLLs directly.

On the other hand, I couldn't see my layout in MSKLC's Load Existing Layout window – regardless of whether I had only the ARM64 DLL or all three of them in place.