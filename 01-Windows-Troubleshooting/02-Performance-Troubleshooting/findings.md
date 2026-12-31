# Exercise 02: Windows Performance Troubleshooting

## Project Overview

In this exercise, I investigated a Windows 11 computer that was experiencing slow performance.

The purpose was to check which system resources were being used, identify applications using the most resources and monitor the computer's performance.

## 1. Lab Environment

| Component | Finding |
|---|---|
| Operating System | Windows 11 Home |
| Processor | Intel N100 |
| Installed RAM | 4 GB |
| Storage | 119 GB SSD |
| Tools Used | Task Manager and Windows Security |

## 2. Initial Performance Check

I opened Task Manager to check the computer's CPU, memory and disk usage.

The initial readings were:

| Resource | Usage |
|---|---:|
| CPU | 82% |
| Memory | 88% |
| Disk | 91% |

The readings showed that the computer was using a high amount of its available resources.

## 3. Checking Memory Usage

I sorted the processes in Task Manager by memory usage to identify which applications and background processes were using the most RAM.

The top three processes were:

| Process | Memory Usage |
|---|---:|
| Microsoft Antimalware | 140.6 MB |
| Windows Explorer | 54.8 MB |
| Google Chrome | 53.8 MB |

Microsoft Antimalware was using the most memory among these three processes.

## 4. Checking CPU Usage

I also sorted the processes by CPU usage to identify which processes were using the most processing power.

The results were:

| Process | CPU Usage |
|---|---:|
| Microsoft Antimalware | 20.4% |
| Windows Explorer | 6.3% |
| Google Chrome | 0% |

Microsoft Antimalware was using the most CPU among the three processes.

## 5. Checking Windows Security

I opened Windows Security to check whether the computer had any reported security threats.

The results were:

| Security Check | Result |
|---|---|
| Current Threats | No threats |
| Scan Status | No action needed |
| Last Scan | 11 November 2026 |

Windows Security did not report any current threats or require any action.

## 6. Checking Performance Again

After the initial investigation, I returned to Task Manager to check the computer's performance again.

The new readings were:

| Resource | Initial Reading | Current Reading |
|---|---:|---:|
| CPU | 82% | 7% |
| Memory | 88% | 87% |
| Disk | 91% | 1% |

CPU and disk usage had decreased significantly.

Memory usage remained high at 87%, with approximately 3.2 GB of RAM in use.

## 7. Findings

During the investigation, I found that:

- CPU and disk usage were initially high.
- Microsoft Antimalware was the highest resource-consuming process among the three processes checked.
- Windows Security reported no current threats.
- CPU and disk usage decreased during later monitoring.
- Memory usage remained high.

The results show that the computer's resource usage changed during the investigation. However, I could not confirm the exact cause of the original performance problem.

Further investigation would be needed to identify the main cause.

## 8. What I Learned

- How to use Task Manager to check CPU, memory and disk usage.
- How to identify processes using the most resources.
- How to check the computer's security status.
- How to compare system performance readings.
- Why it is important to investigate a problem before deciding on a solution.
- Why checking performance again helps to understand whether conditions have changed.

## 9. Evidence

### Initial CPU Performance
<img width="1366" height="720" alt="initial-CPU-performance" src="https://github.com/user-attachments/assets/7a3ae5a8-5341-4084-a9b3-9833e2866209" />

### Initial Memory Performance
<img width="1366" height="720" alt="initial-memory-performance" src="https://github.com/user-attachments/assets/f2ca4cd3-0ed5-4434-882a-658ee099fbe7" />

### Initial Disk Performance
<img width="1366" height="720" alt="Initial-Disk-performance" src="https://github.com/user-attachments/assets/ffe85987-c23b-4633-8f7c-02355d7f8363" />

### Top Memory-Consuming Processes
<img width="1366" height="720" alt="Top 3 memory consuming processes" src="https://github.com/user-attachments/assets/dd6e7169-c051-4ad0-b109-6ba0313fcb36" />

### Windows Security Status
<img width="1366" height="720" alt="windows security status" src="https://github.com/user-attachments/assets/59fc2dd0-43a7-44a0-880c-be9022480e96" />

### Current CPU Performance
<img width="1366" height="720" alt="Current CPU performence" src="https://github.com/user-attachments/assets/9d78648e-7ba2-4d5a-9403-8625fdd31a50" />

### Current Memory Performance
<img width="1366" height="720" alt="Current Memory performance" src="https://github.com/user-attachments/assets/e9e30daa-517f-4390-b770-1dbf008acb6c" />

### Current Disk Performance
<img width="1366" height="720" alt="current disk performance" src="https://github.com/user-attachments/assets/3eaad56c-e96c-4389-930a-c61262a96577" />

## 10. Exercise Status

**Status:** Completed.

**Outcome:** I investigated system resource usage, identified the processes using the most CPU and memory, checked Windows Security and monitored performance again.
