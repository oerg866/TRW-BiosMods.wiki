## Drivers For Windows 95/98

| File name                             | Version           | Date       | Test     | Supported HW          | Notes |
|---------------------------------------|-------------------|------------|----------|-----------|-------|
| [`WG95.ZIP`](assets/WG95.ZIP)         | 2.01.02           | 11.10.1995 | ✅       | All ISA, VLB, PCI until 64V+ Rev 53 | |
| [`STRI64V.ZIP`](assets/STRI64V.ZIP)   | 2.01.08           | 11.01.1996 | ✅       | All ISA, VLB, PCI until 64V+ Rev 53 | |
| [`w950109b.zip`](assets/w950109b.zip) | 2.01.09           | 23.01.1996 | ✅       | All ISA, VLB, PCI until 64V+ Rev 53 | |
| [`w9520204.zip`](assets/w9520204.zip) | 2.02.04           | 18.04.1996 | ✅       | All ISA, VLB, PCI until 64V+ Rev 54 | |
| [`gtw95268.exe`](assets/gtw95268.exe) | 4.02.268          | 01.05.1996 | ❌       | some VLB and PCI | Diamond GT Windows 95 Drivers. **Rundll32 error when opening display properties, DDOM95.DRV crash** |
| [`dx2.zip`](assets/dx2.zip)           | 4.03.1096         | 02.06.1996 | ❌       | ? | Microsoft DirectX 2.0 drivers. **Code 23, will always start in 16 color VGA mode and give Display Adapter Error message** |
| [`w9521103.zip`](assets/w9521103.zip) | 2.11.03           | 12.06.1996 | ✅       | All ISA, VLB, PCI until 64V+ Rev 5F, Trio64V2 DX/GX> | *Last official driver with VLB Support indicated in INF* |
| [`dx3.zip`](assets/dx3.zip)           | 4.03.2030         | 29.09.1996 | ✅       | All ISA, VLB, PCI | Microsoft DirectX 3.0 drivers. Also comes with Windows 95 OSR2. **Code 23, will always start in 16 color VGA mode and give Display Adapter Error message** |
| [`ST_765.zip`](assets/ST_765.zip)     | 4.02.098          | 02.01.1997 | ✅       | Vision968/Trio64V+ | Diamond Stealth 64 Video 3000 / 2001 VLB/PCI. Works on one system, fails on another: ![](assets/dmfail.png) |
| [`p64v124f.zip`](assets/p64v124f.zip) | 4.02.0096-1.24F   | 31.01.1997 | ❌       | ALL VLB, PCI | STB Powergraph 64 Drivers. **BSOD**: ![](assets/stbbsod.png)|
| [`dx5.zip`](assets/dx5.zip)           | 4.10.1555         | 14.07.1997 | ⚠        | All ISA, VLB, PCI | Microsoft DirectX 5.0 drivers. **Mouse Cursor is just a black rectangle** |


### Not officially supported drivers

These were all tested after **adding the VLB hardware ID and string back into the INF file!**

| File name                             | Version           | Date       | Test     | Supported HW | Notes |
|---------------------------------------|-------------------|------------|----------|-----------|-------|
| `23003.zip`                           | 2.30.03           | 21.10.1996 | ⚠        | All PCI  | Loads but garbled GDI graphics. ![](assets/203010.png) |
| `S3TR64V2.ZIP`                        | 2.30.10           | xx.10.1996 | ⚠        | Trio64V2 | Loads but garbled GDI graphics. |
| [`23021.zip`](assets/23021.zip)       | 2.30.21           | 05.03.1997 | ✅       | All PCI  | **Works!** <br> ![](assets/23021.png) |
| [`23026.zip`](assets/23026.zip)       | 2.30.26           | 09.05.1997 | ✅       | All PCI  | **Works!** <br> ![](assets/23026.png) |
| [`23030.zip`](assets/23030.zip)       | 2.30.30           | 03.07.1997 | ✅       | All PCI  | **Works!** <br> ![](assets/23030.png) |
| [`24107.zip`](assets/24107.zip)       | 2.41.07           | 17.12.1997 | ✅       | All PCI  | **Works!** <br> ![](assets/24107.png) |


2.30.03, and 2.30.21 has VLB section commented out
2.30.10 is Trio64V2 only
2.30.15+ has no VLB mentions in INF

2.30.15 not tested cause I couldn't find it anymore after I found it the first time %-)


Interestingly, 2.30.03 broke with VLB cards, while later versions fixed them again. Weirdos.
