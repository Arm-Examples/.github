# Examples for Embedded Developers

Arm-Examples show the usage of Arm technology on various platforms. 

## Find a Repository

- [Browse all repositories](https://github.com/orgs/Arm-Examples/repositories?q=archived%3Afalse)
- [Recently updated repositories](https://github.com/orgs/Arm-Examples/repositories?sort=updated&?q=archived%3Afalse)
- [Popular repositories (most stars)](https://github.com/orgs/Arm-Examples/repositories?sort=stargazers&?q=archived%3Afalse)
- Click on "Most used topics" (Desktop Webside only)

## Featured Examples for Keil MDK

The examples below are ready-to-run embedded projects for [Keil MDK](https://www.keil.arm.com/) showcasing RTOS, machine learning, functional safety, and CI/CD automation across diverse Arm-based hardware platforms.

[<img src="IntroVideo.png" alt="Introduction to Keil Studio" width="318" height="205" align="left">](https://armkeil.blob.core.windows.net/developer/Files/videos/KeilStudio/20250715_Introduction_to_Keil_Studio.mp4 "Introduction to Keil Studio")

These examples leverage Keil Studio, CMSIS-Toolbox, and Arm FVP models with various compilers (Arm Compiler 6, GCC, LLVM) enabling both desktop and cloud-based CI/CD workflows with physical hardware and simulation models.

Keil Studio is Arm's new IDE for embedded development directly in Visual Studio Code and the successor to the µVision IDE. **[Watch this video to learn more...](https://armkeil.blob.core.windows.net/developer/Files/videos/KeilStudio/20250715_Introduction_to_Keil_Studio.mp4 "Introduction to Keil Studio")**

<br clear="left"/>

### CMSIS Developer Assistant

The [CMSIS Developer Assistant (CDA)](https://marketplace.visualstudio.com/items?itemName=Arm.cmsis-developer-assistant) connects Keil Studio to AI coding agents for CMSIS, CMake-native, and Zephyr-based embedded project development. It gives agents access to project information, documentation, build tools, the debugger, and target hardware.

Install CDA from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Arm.cmsis-developer-assistant), then run **CMSIS Developer Assistant: Configure Agent** from the VS Code Command Palette.

| Example | Hardware | Content |
|:--------|:---------|:--------|
| [CMSIS Developer Assistant Introduction](https://github.com/Arm-Examples/CMSIS_Developer_Assistant_Introduction) | PIC32CK GC Curiosity Ultra | Introduction webinar and example created with the assistant: a real-time spectrum analyzer with separate production and self-test board layers. |
| [CDA-ToF](https://github.com/Arm-Examples/CDA-ToF) | NUCLEO-C562RE + X-NUCLEO-53L7A1 | Time-of-flight ranging example that streams data from an 8 × 8 multizone sensor using Synchronous Data Streaming (SDS). |
| [CDA-User-Knowledge](https://github.com/Arm-Examples/CDA-User-Knowledge) | — | Shows how to extend the assistant’s knowledge base with Markdown guidance that can be shared across AI agents. |

> The section [ExecuTorch on Real Devices](#executorch-on-real-devices) contains more CDA examples.

### RTOS Applications

Keil Studio is designed for all types of embedded projects, ranging from bare-metal firmware to complex RTOS-based systems. [**Learn how to choose the right option:**](BareMetal2RTOS.md "Bare-Metal or RTOS") bare-metal, Keil RTX, FreeRTOS, or Zephyr?

| Example | Hardware | Content |
|:--------|:---------|:--------|
| [Hello_World](https://github.com/Arm-Examples/Hello_World) | Various | Setup of [bare-metal or RTOS](BareMetal2RTOS.md "Bare-Metal or RTOS") configuration with [serial I/O retargeting](Serial.md "Serial I/O Messages"); prints "Hello World ..". |
| [Middleware_USB_FS](https://github.com/Arm-Examples/Middleware_USB_FS) |  STM32F7 | MDK-Middleware with USB Device and File System for evaluation kits or custom hardware. Retargeting to a different board only requires a layer with compatible APIs. [Watch the related webinar](https://armkeil.blob.core.windows.net/developer/Files/videos/KeilStudio/20250729_Working_with_STM32_devices.mp4). |
| [AWS_MQTT_Demo](https://github.com/Arm-Examples/AWS_MQTT_Demo) | Various | Connects to AWS MQTT broker using TLS with mutual authentication and demonstrates the MQTT subscribe-publish workflow. |
| [CMSIS-Zephyr](https://github.com/Arm-Examples/CMSIS-Zephyr) | Various | Zephyr application examples with Keil Studio demonstrate multi-target and debug setup. |

### Edge AI and Machine Learning

[<img src="ML_Video.png" alt="Development flow for optimized Edge AI devices" width="318" height="190" align="left">](https://armkeil.blob.core.windows.net/developer/Files/videos/KeilStudio/20250812_Multicore_Alif.mp4?#t=07:22 "Development flow for optimized Edge AI devices")

Arm supports [LiteRT](https://www.keil.arm.com/packs/tensorflow-lite-micro-tensorflow) and [PyTorch](https://www.keil.arm.com/packs/executorch-pytorch) for Edge AI development on the Cortex-M processor family and Ethos-U NPU series comprehensive tool and software support. The [Arm CMSIS Ethos-U pack](https://www.keil.arm.com/packs/cmsis-ethos-u-arm) provides the software fundation for Arm Ethos-U55, Ethos-U65, and Ethos-U85 neural processing units (NPUs).

**[Watch this video](https://armkeil.blob.core.windows.net/developer/Files/videos/KeilStudio/20250812_Multicore_Alif.mp4?#t=07:22 "Development flow for optimized Edge AI devices")**, explore the projects below or read the section [**Edge AI**](EdgeAI.md) to learn more.

<br clear="left"/>

| Example | Hardware | Content |
|:--------|:---------|:--------|
| [CMSIS-Ethos-Integration](https://github.com/Arm-Examples/CMSIS-Ethos-Integration) | Various | Demonstrates TensorFlow Lite Micro with devices that contain Arm Ethos-U NPU. |
| [CMSIS-MLEK-Examples](https://github.com/Arm-Examples/cmsis-mlek-examples) | Alif Ensemble E7 |  Pre-configured machine learning (ML) projects using the ML Embedded Evaluation Kit. [Watch the related webinar](https://armkeil.blob.core.windows.net/developer/Files/videos/KeilStudio/20250812_Multicore_Alif.mp4). |
| [SDS-Examples](https://github.com/Arm-Examples/SDS-Examples) | Various | Examples showing the usage of the Synchronous Data Streaming (SDS) Framework. [Watch the related webinar](https://armkeil.blob.core.windows.net/developer/Files/videos/KeilStudio/20250916_SDS_Webinar.mp4). |
| [SDS-STM32N6](https://github.com/Arm-Examples/SDS-STM32N6) | [STM32N6570-DK](https://www.keil.arm.com/boards/stmicroelectronics-stm32n6570-dk-revc-f2017e0/guide) | Examples showing the usage of SDS Framework on STM32N6. |
| [ModelNova](https://github.com/Arm-Examples/ModelNova) | Alif Ensemble E8, Ethos-U | Build Edge AI applications for Cortex-M/Ethos-U using Keil Studio, ModelNova Fusion Studio, and SDS-Framework. |

### ExecuTorch on Real Devices

[Making Edge AI Development More Productive](https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/making-edge-ai-development-more-productive) introduces
target-aware deployment, reproducible real-world data, and AI-assisted development.
The [ExecuTorch on Real Devices](executorch.md) tutorial demonstrates these features
with the [ExecuTorch template](https://github.com/Arm-Examples/ExecuTorch-template), FVP simulation, SDS data playback, and validation
on Cortex-M and Ethos-U hardware.

> **Starting a new project?** Use the
> [ExecuTorch template](https://github.com/Arm-Examples/ExecuTorch-template).
> It provides ready-to-use CMSIS and Zephyr projects for Cortex-M and Ethos-U.

| Example | Hardware | Content |
|:--------|:---------|:--------|
| [ExecuTorch template](https://github.com/Arm-Examples/ExecuTorch-template) | Cortex-M and Ethos-U | **Recommended starting point for new projects.** Select **Use this template** to create a CMSIS or Zephyr application using ExecuTorch. |
| [ExecuTorch-Face-Recognition](https://github.com/Arm-Examples/ExecuTorch-Face-Recognition) | Alif AppKit-E8, Corstone-320 FVP | ExecuTorch webinar example that runs YOLO26n face detection and MobileFaceNet embeddings on Ethos-U85. |
| [CMSIS-ExecuTorch](https://github.com/Arm-Examples/CMSIS-ExecuTorch) | Various | Earlier CMSIS-only template retained for existing projects. |
| [CMSIS-Executorch-Traffic-Counter](https://github.com/Arm-Examples/CMSIS-Executorch-Traffic-Counter) | Alif DevKit-E7 | Ultralytics YOLO26n ported to Ethos-U55 using the [CMSIS Developer Assistant](https://marketplace.visualstudio.com/items?itemName=Arm.cmsis-developer-assistant). |

[<img src="executorch-hackathon.png" alt="ExecuTorch Hackathon" width="317" height="109" align="left">](https://lnkd.in/p/ew3CeDDa "ExecuTorch Hackathon")

At the ExecuTorch Hackathon, community engineers used the
**[CMSIS-Executorch template](https://github.com/Arm-Examples/CMSIS-Executorch)**
to turn Edge AI ideas into applications for Cortex-M and Ethos-U hardware.
[Explore ten community contributions from the event](hackathon.md).

<br clear="left"/>

### Functional Safety (FuSa RTS)

[<img src="SafetyVideo.png" alt="Software development for safety critical applications" width="318" height="201" align="left">](https://armkeil.blob.core.windows.net/developer/Files/videos/KeilStudio/20250930_FuSa_TRAVEO.mp4?#t=01:35 "Software development for safety critical applications")

The [MDK Professional Edition](https://www.keil.arm.com/keil-mdk/#mdk-v6-editions) includes safety features that help developers achieve compliance with standards like ISO 26262 (Automotive), IEC 61508 (Industrial), and IEC 62304 (Medical). It includes the [Arm Compiler for Embedded FuSa](https://developer.arm.com/Tools%20and%20Software/Arm%20Compiler%20for%20Embedded%20FuSa) and the [Arm FuSa Run-Time System](https://developer.arm.com/Tools%20and%20Software/Keil%20MDK/FuSa%20Run-Time%20System).

**[Watch this video](https://armkeil.blob.core.windows.net/developer/Files/videos/KeilStudio/20250930_FuSa_TRAVEO.mp4?#t=01:35 "Software development for safety critical applications")**, explore the projects below or read the section [**Functional Safety**](FuSa.md) to learn more.

<br clear="left"/>

| Example | Hardware |  Content |
|:--------|:---------|:---------|
| [Safety-Example-Infineon-T2G](https://github.com/Arm-Examples/Safety-Example-Infineon-T2G) | Infineon Traveo T2G (Cortex-M7)| [Fusa RTS](https://developer.arm.com/Tools%20and%20Software/Keil%20MDK/FuSa%20Run-Time%20System) traffic light example, CMSIS-Driver development and verification. [Watch the related webinar](https://armkeil.blob.core.windows.net/developer/Files/videos/KeilStudio/20250930_FuSa_TRAVEO.mp4). |
| [Safety-Example-STM32](https://github.com/Arm-Examples/Safety-Example-STM32) | STM32H5 (Cortex-M33) | [Fusa RTS](https://developer.arm.com/Tools%20and%20Software/Keil%20MDK/FuSa%20Run-Time%20System) traffic light example. [Watch the related webinar](https://armkeil.blob.core.windows.net/developer/Files/videos/KeilStudio/20250930_FuSa_TRAVEO.mp4). |

### CI/CD Automation and DevOps

[<img src="DevOps_with_Keil_MDK_Thumbnail.png" alt="DevOps with Keil MDK" width="318" height="201" align="left">](https://armkeil.blob.core.windows.net/developer/Files/videos/KeilStudio/DevOps_With_Keil_MDK_Webinar.mp4)

Discover how DevOps improves embedded systems with Arm Keil MDK. Explore build testing, hardware-in-the-loop simulation, and ML/DSP regression testing.

**[Watch this video](https://armkeil.blob.core.windows.net/developer/Files/videos/KeilStudio/DevOps_With_Keil_MDK_Webinar.mp4 "DevOps with Keil MDK")**, explore [projects with topic "cicd"](https://github.com/search?q=topic%3Acicd+org%3AArm-Examples+fork%3Atrue&type=repositories) or read the section **[CI/CD](CICD.md)** to learn more.

<br clear="left"/>

| Example | Hardware | Content  |
|:--------|:---------|:---------|
| [AVH_CI_Template](https://github.com/Arm-Examples/AVH_CI_Template) | FVP_MPS2_Cortex-M3 | CI Template for unit test automation |
| [AWS_MQTT_Demo](https://github.com/Arm-Examples/AWS_MQTT_Demo) | Multiple FVP simulation models | Integration test on simulator. |
| [CMSIS-Zephyr](https://github.com/Arm-Examples/CMSIS-Zephyr) | Real target hardware  | Integration test on hardware. |
| [ModelNova](https://github.com/Arm-Examples/ModelNova) | Self-hosted runner  | Integration test with data streaming on hardware and simulation. |

### Miscellaneous

| Example | Hardware | Content  |
|:--------|:---------|:---------|
| [SEGGER-RTT](https://github.com/Arm-Examples/SEGGER-RTT) | [STM32F407G-DISC1](https://www.keil.arm.com/boards/stmicroelectronics-stm32f407g-disc1-revc1-623aa41/guide/), [KIT_T2G-B-H_LITE](https://www.keil.arm.com/boards/infineon-kit-t2g-b-h-lite-v1-34ab4d8/guide/) | Demonstrates standard input and output over SEGGER RTT with pyOCD on single-core and multicore targets. |
| [SEGGER-SystemView](https://github.com/Arm-Examples/SEGGER-SystemView) | [NUCLEO-H743ZI2](https://www.keil.arm.com/boards/stmicroelectronics-nucleo-h743zi2-reve-a8d98ff/guide/) | Records FreeRTOS and system activity through SEGGER RTT with pyOCD for analysis in SEGGER SystemView. |
| [STM32_LiveUpdate](https://github.com/Arm-Examples/STM32_LiveUpdate) | [NUCLEO-L476RG](https://www.keil.arm.com/boards/stmicroelectronics-nucleo-l476rg-revc-1e04915/guide/) | Shows live firmware update on STM32. While running, the MCU switches from old firmware to new firmware that is stored in a different flash bank. This concept works with many STM32 devices. |

## Related

<!-- todo - Software Packs maintained by Arm -->
- [Keil Studio Documentation](https://mdk-packs.github.io/vscode-cmsis-solution-docs/)
- [CMSIS-Toolbox Documentation](https://open-cmsis-pack.github.io/cmsis-toolbox/)
