---
title: Arm Overview
author: anthonychen
ms.author: twarwick
ms.date: 12/09/2026
ms.topic: overview
ms.service: windows-iot
ms.subservice: iot
description: Windows IoT Enterprise on Arm Overview
keywords: IoT Enterprise, Hardware, Windows IoT, Arm64, Qualcomm, NXP
---

# What is Windows IoT Enterprise on Arm?

Windows IoT Enterprise on Arm is simply Windows IoT Enterprise that is built for and runs on processors with 64-bit Arm64 instructions. It has the same features and capabilities of Windows IoT Enterprise for x64-based processors, enabling you to build secure and powerful devices across any processor architecture. The Windows software has been recompiled and optimized to Arm64 native, which takes advantage of the power and performance efficiencies of the Arm architecture.

## Windows IoT Enterprise on Arm vs. x86/x64

Windows IoT Enterprise on Arm is designed to be familiar for device builders and developers used to working with x86/x64. Most of the documentation for Windows IoT Enterprise applies to both Arm64 and x86/x64, with differences called out directly in each feature's documentation page. There are a few general differences to consider around applications and device drivers.

### Applications

Windows IoT Enterprise on Arm can run **native** Arm64 applications and **emulated** x86/x64 applications. It is also possible to develop applications that are both Arm64 native and emulated.

**Native** Arm64 applications are applications that are compiled and built specifically for the Arm64 architecture. Native Arm64 applications provide the best performance, responsiveness, and power consumption.

**Emulated** applications are x86/x64 applications that are run as-is without modification on Windows IoT Enterprise on Arm using inbox emulation technology. x86/x64 application emulation provides a fast way for device builders to port existing x86/x64 designs to Arm64. Windows 10 IoT Enterprise on Arm supports emulating x86 applications, whereas Windows 11 IoT Enterprise on Arm supports emulating both x86 and x64 applications.

[Arm64EC](/windows/arm/arm64ec) enables applications on Windows 11 on Arm to combine native Arm64EC code with emulated x64 code. Developers can incrementally transition existing applications to native code and selectively optimize performance without rewriting the entire application.

[Arm64X binaries](/windows/arm/arm64x-pe) can contain both Arm64 and Arm64EC code in one file, enabling components such as middleware and plugins to support both Arm64 and x64/Arm64EC processes.

To reduce the developer friction of porting to Arm64, Qualcomm has developed an AI agent, [WoS Porter](https://github.com/qualcomm/extension-wos-porter), with a set of skills to assist in the porting and optimization of an application or driver. Read the [blog on how AI assisted porting](https://www.qualcomm.com/developer/blog/2026/10/port-windows-projects-to-windows-on-snapdragon-with-agentic-ai) can help reduce development effort in the transition.

For more information, see [Windows IoT Enterprise on Arm application development documentation](../Development/App_dev.md), and [Windows on Arm application development documentation](/windows/arm/overview).

### Device Drivers

Device drivers must be built natively for Arm64 to run on Windows IoT Enterprise on Arm, due to no emulation capability for the kernel space. Arm64 drivers for many commonly used devices are provided in Windows or in a board's Board Support Package (BSP). In addition, many device vendors provide drivers for their devices through Windows Update or 3rd-party support channels. For a device without an available driver, you can work with the device vendor to get one or write one yourself.

Learn more about writing and deploying drivers in the [Windows IoT Enterprise device driver documentation](../OS-Features/Device-Drivers.md).

## Arm64 Processor Support

Windows IoT Enterprise on Arm supports various Qualcomm and NXP processors, catering to different device needs and performance requirements.

[Qualcomm processors](./Qualcomm.md) provide excellent performance while maintaining the low power benefits of Arm64 processors. Qualcomm provides a wide ranging portfolio of processors, which are a good fit for use cases that span from low to high performance in CPU processing,high quality visualizations or machine learning/AI. These fit device categories such as rugged tablets, point of sale, kiosks, healthcare terminals, industrial HMIs, and industrial PCs.

[NXP processors](./NXP.md) provide the lowest power and lowest cost options for building Windows IoT Enterprise devices. They are excellent for device categories like thin clients, kiosks, gateways, and human machine interfaces (HMIs).

For the specific processor models supported for each Windows IoT Enterprise OS version, refer to the [Windows IoT Enterprise Processor Lists](../Hardware/Processor_Requirements.md#windows-iot-enterprise-processor-lists).

## Arm64 Hardware Platforms and Boards

To get started building Windows IoT Enterprise on Arm devices, see the vendor guidance for [Qualcomm hardware platforms and boards](./Qualcomm.md#recommended-hardware-form-factor-products) and [NXP hardware and board support packages](./NXP.md#nxp-board-support-package).

## Getting Started

For Qualcomm-specific Windows IoT resources and to quickly get started with development, see [Windows on Qualcomm Dragonwing](https://www.qualcomm.com/developer/software/windows-on-qualcomm-dragonwing).

To quickly get familiar with NXP on Windows IoT Enterprise on Arm64, see our [Tutorial: Setup an NXP i.MX EVK](../Tutorials/Win10-NXP-iMX.md).
