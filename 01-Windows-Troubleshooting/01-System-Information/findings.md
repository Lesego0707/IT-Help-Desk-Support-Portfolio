# Exercise 01: Windows System Information and Hardware Inspection

## Project Overview

This exercise involved inspecting a Windows 11 computer to identify its operating system, hardware specifications and potential device-related issues.

The purpose was to establish a system baseline before performing further troubleshooting.

## 1. System Specifications

| Component | Finding |
|---|---|
| Operating System | Windows 11 Home |
| OS Version | 10.0.26200 |
| OS Build | 26200 |
| Manufacturer | Universal Exports Group Ltd. |
| System Model | ASTON-N1 |
| Processor | Intel N100 |
| Installed RAM | 4 GB |
| Storage Type | SSD |
| Storage Capacity | 119 GB |
| BIOS Manufacturer | American Megatrends International, LLC. |
| BIOS Version | EM_IDL8329_16M_496b_SUB19_V1.0.3 |
| BIOS Date | 18 October 2024 |

### System Information Evidence
<img width="1245" height="610" alt="System information" src="https://github.com/user-attachments/assets/d324c69f-c850-4506-b470-baec89495e2e" />

![System Information](evidence/01-system-information.png)

*Figure 1: Windows System Information displaying the computer's operating system and hardware specifications.*

## 2. Tools Used

- Windows System Information (msinfo32)
- Windows Device Manager (devmgmt.msc)
- Windows Task Manager

## 3. Hardware Inspection

The following Device Manager categories were inspected:

- Display adapters
- Network adapters
- Processors
- Disk drives
- Keyboards
- Monitors

**Observation:** No warning symbols or immediately visible device errors were identified in the inspected categories.

### Device Manager Evidence
<img width="1366" height="720" alt="Device Manager" src="https://github.com/user-attachments/assets/f307a81c-d6d0-47b5-8137-4a5306baf6ae" />

![Device Manager](evidence/02-device-manager.png)

*Figure 2: Device Manager showing the inspected hardware categories.*

### Hardware and Performance Evidence
<img width="1366" height="719" alt="System-Hardware-Perfomance" src="https://github.com/user-attachments/assets/93911fad-a34f-4b85-bb1b-080b4225554c" />

![System Hardware and Performance](evidence/03-system-hardware-performance.png)

*Figure 3: System hardware and performance information collected during the inspection.*

## 4. Initial Findings

The inspection established that the computer runs Windows 11 Home with an Intel N100 processor, 4 GB of RAM and a 119 GB SSD.

No visible Device Manager warning symbols were identified during the inspection.

The installed RAM is relatively limited for Windows 11, making memory utilisation an important area to monitor during future performance investigations.

## 5. Troubleshooting Knowledge Check

**Scenario:** An employee reports that their Windows 11 computer is running slowly. The computer has 4 GB of installed RAM.

**Selected approach:** Investigate Task Manager, memory utilisation and running processes before recommending a hardware upgrade.

**Reasoning:**

Low installed RAM does not automatically establish the cause of poor computer performance.

Running applications and background processes may consume significant system resources. Task Manager can help identify processes with high CPU, memory or disk utilisation.

If unnecessary applications or browser tabs contribute to high resource consumption, the employee should be asked to save their work before closing them.

Performance should then be reassessed to determine whether the situation has improved.

If the problem persists, further investigation is required.

## 6. Lessons Learned

- How to collect Windows system specifications using msinfo32.
- How to inspect hardware categories using Device Manager.
- Why system information should be collected before troubleshooting.
- Why high memory utilisation should be investigated before recommending a RAM upgrade.
- The importance of obtaining user cooperation before closing applications.

## 7. Outstanding Considerations

Further performance testing is required to establish actual memory, CPU and disk utilisation under normal workloads.

## 8. Exercise Status

**Completed:** Initial system information and hardware inspection.

**Next exercise:** Windows Performance Troubleshooting using Task Manager.
