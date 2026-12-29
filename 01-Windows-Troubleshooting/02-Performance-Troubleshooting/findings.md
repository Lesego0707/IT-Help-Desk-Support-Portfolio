# Exercise 02: Windows Performance Troubleshooting

## Project Overview

This exercise involved investigating a Windows 11 computer experiencing slow performance.

The investigation focused on identifying resource-intensive applications, monitoring CPU, memory and disk utilisation, and performing a controlled troubleshooting action.

The objective was to identify a possible cause of poor performance and assess whether the troubleshooting action improved system responsiveness.

## 1. Lab Environment

| Component | Finding |
|---|---|
| Operating System | Windows 11 Home |
| Processor | Intel N100 |
| Installed RAM | 4 GB |
| Storage | 119 GB SSD |
| Tool Used | Windows Task Manager |

## 2. Initial Performance Assessment

Task Manager was used to establish the initial system performance baseline.

| Resource | Initial Usage |
|---|---:|
| CPU | 90% |
| Memory | 95% |
| Disk | 76% |

The following applications were identified among the highest memory-consuming processes:

- Google Chrome
- Microsoft Defender
- Splunk

Google Chrome displayed 14 processes in Task Manager.

## 3. Memory Investigation

The following memory measurements were recorded:

| Measurement | Finding |
|---|---:|
| Installed RAM | 4 GB |
| In Use | 3.5 GB |
| Available | 404 MB |
| Committed | 10.4 / 13.4 GB |

The findings indicated high memory utilisation and limited available physical memory.

Committed memory represents virtual memory committed by Windows, backed by physical RAM and the page file. It does not represent installed physical RAM.

## 4. User Impact

During the investigation, the computer began experiencing performance problems.

Observed symptoms included:

- Mouse cursor intermittently disappearing and behaving unpredictably.
- Applications taking longer to load.
- Delayed system responses.
- High memory utilisation.

These symptoms indicated that the resource utilisation was affecting the user's experience.

## 5. Troubleshooting Action

Google Chrome was identified as a possible contributor to high resource utilisation.

Before taking action, work was saved and Chrome was closed completely.

Microsoft Defender and Splunk were left running.

The computer was then monitored again using Task Manager to assess whether performance improved.

## 6. Performance Comparison

The following measurements were recorded after closing Google Chrome:

| Resource | Before | After |
|---|---:|---:|
| CPU | 90% | 77% |
| Memory | 95% | 88% |
| Disk | 76% | 66% |

All three resource measurements decreased after Chrome was closed.

The computer also became more responsive:
- The mouse cursor became stable.
- Applications loaded faster.
- General system responsiveness improved.

## 7. Findings and Analysis

Closing Google Chrome coincided with a reduction in CPU, memory and disk utilisation.

The improvement in system responsiveness suggests that Chrome was contributing to the computer's performance problems.

However, resource utilisation remained relatively high after the troubleshooting action.

Further investigation would therefore be required to establish whether other applications or background processes were contributing to the remaining resource pressure.

An immediate RAM upgrade was not recommended because the investigation first focused on identifying and addressing possible software-related causes.

## 8. Lessons Learned

- How to use Task Manager to monitor CPU, memory and disk utilisation.
- How to identify resource-intensive applications.
- How to investigate memory usage and committed memory.
- Why high resource utilisation should be assessed alongside actual user symptoms.
- Why users should save their work before applications are closed.
- How to perform a controlled troubleshooting action.
- Why performance should be measured again after making a change.
- Why an improvement does not necessarily mean the underlying issue is completely resolved.

## 9. Exercise Status

**Completed:** Initial performance assessment, memory investigation, controlled troubleshooting action and post-troubleshooting performance comparison.

**Outcome:** System responsiveness improved after closing Google Chrome, although resource utilisation remained relatively high.

**Next exercise:** Device Manager Troubleshooting.
