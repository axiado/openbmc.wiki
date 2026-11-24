## Overview

<img width="600" height="350" alt="image" src="https://github.com/user-attachments/assets/9ba8cf37-9ca0-4c86-b23a-cb548d363270" />


- ### Host
> An x86 Ubuntu server running the ARM FVP RD-V3-R1 package to emulate the target host environment. The LSTP Host kernel module communicates with the NV LSTP function through the LSTP Bridge, while the LSTP Config utility is used to send LSTP channel configuration commands.

- ### BMC
> HV-3 (Axiado AX3005 EVK). Runs the LSTP Bridge kernel module. In Axiado OpenBMC, NVIDIA OpenSMA has been reimplemented as a Linux USB Gadget function.

- ### USB
> The only communication channel between the host and the BMC.

- ### Reference
> 1. LSTP host kernel module: https://github.com/NVIDIA/lstp_module
> 2. LSTP config utility: https://github.com/NVIDIA/lstp-config
> 3. OpenSMA: https://github.com/NVIDIA/OpenSMA

---

## Communication Architecture

- ### Channels
> **USB**: Integrate the interfaces required for Host–BMC communication using the LSTP protocol, including IPMI over Serial, MCTP over Serial, Serial over LAN (SOL), and Power Control. In addition, leverage the Linux USB composite device framework to combine the LSTP USB interface and LAN over USB interface into a single USB device.

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/dbb13697-cdd3-46a2-b3ec-2e12ebafdcf9" />

---

## I/O Configuration

- ### LSTP protocol
> Single USB core connect between HV-3 J21 and x86 ubuntu server

- ### Power Control
> Short [J39 #1 -- J82 #17] and [J39 #3 -- J82 #15]

<img width="1900" height="700" alt="ARM FVP CI" src="https://github.com/user-attachments/assets/bef94e0f-2711-4fb1-b60c-9f324e15ccb3" />


---

## Setup Notes

- ### ARM FVP RD-V3-R1 package

> 3 Axiado patches base on John Chung's commit "f13ddeed35c159746e6035314b59a9ca9857d56b"

<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/fad6117f-d4e3-4aaa-8564-aa32390faf5b" />

> x4 Axiado patches information

<img width="1700" height="180" alt="image" src="https://github.com/user-attachments/assets/9cd4ffce-faf9-41ea-8370-03789e171e5b" />


| Item      | Description                                                                                                          |
|-----------|----------------------------------------------------------------------------------------------------------------------|
|  patch 1  |  [Feature] We do not use FT232H to our CI environment because Axiado HV-3 has GPIO interface to approach power control. We also need to modify ARM FVP gpio_server.py for fit LSTP GPIO control usage.                                                                     |
|  patch 2  |  [Bugfix] After ARM FVP host booting into OS, use "ipmitool -I serial-basic -D /dev/ttyAMA2 power off" to power off host. ARM FVP host emulator cannot complete terminate all xterm windows and cause x86 ubuntu server out off memory.                                   |
|  patch 3  |  [Bugfix] ARM FVP host emulator will be terminated while BMC reboot.                                                 |
|  patch 4  |  [Bugfix 1] Incorrect "CurrentPowerState", "CurrentHostState" and "BootProgress" after BMC reboot. [Bugfix 2] IPMI over serial, MCTP over serial and SOL crashed after BMC reboot. [Bugfix 3] LAN over USB crashed after BMC reboot.                                         |

> Attachment

[ARM-FVP-source-package-axiado-modify.patch](https://github.com/user-attachments/files/35310569/ARM-FVP-source-package-axiado-modify.patch)


---

## Quick Start

- ### x86 ubuntu server preconfig

> Please refer https://github.com/axiado/fvp-openbmc/wiki/OpenBMC-on-Axiado-AX3005-EVK-and-Arm-FVP-RD%E2%80%90V3%E2%80%90R1#poc-network-setup first to setup x86 ubuntu server network

- ### Load NV LSTP host kernel module to x86 ubuntu server

> Please refer chapter "Build and load" in https://github.com/NVIDIA/lstp_module/blob/main/README.md to build and then load LSTP host kernel module on x86 ubuntu server

- ### Get USB device information

> After the BMC has completed booting and established a USB connection with the Host, we first verify the USB device information on the Host. We use "lsusb -t" to identify the USB Bus, Port, and Interface information, and "lsusb -v -s ${BUS}:${DEV} | grep bConfigurationValue" to retrieve the active Configuration value. The following output shows the results from the Axiado local test environment.

```
axiado@axiado-fvp-demo:~$ sudo lsusb -t
/:  Bus 02.Port 1: Dev 1, Class=root_hub, Driver=xhci_hcd/10p, 5000M
/:  Bus 01.Port 1: Dev 1, Class=root_hub, Driver=xhci_hcd/16p, 480M
    |__ Port 1: Dev 7, If 1, Class=Communications, Driver=cdc_ether, 480M
    |__ Port 1: Dev 7, If 2, Class=CDC Data, Driver=cdc_ether, 480M
    |__ Port 1: Dev 7, If 0, Class=Vendor Specific Class, Driver=lstp, 480M
    |__ Port 9: Dev 6, If 0, Class=Human Interface Device, Driver=usbhid, 12M
    |__ Port 9: Dev 6, If 1, Class=Human Interface Device, Driver=usbhid, 12M
axiado@axiado-fvp-demo:~$
axiado@axiado-fvp-demo:~$
axiado@axiado-fvp-demo:~$
axiado@axiado-fvp-demo:~$ sudo lsusb -v -s 001:007 | grep bConfigurationValue
    bConfigurationValue     1
axiado@axiado-fvp-demo:~$
```

- ### Push GPIO configuration

> Use this command to push GPIO config from Host to BMC (LSTP Bridge device: Bus 1, Port 1, Configuration 1, Interface 0)

```
sudo ${YOUR_PATH}/lstp-config/build/lstp_config_tool_x86 -u 1-1:1.0 -w ${YOUR_PATH}/lstp-config/board_configs/${YOUR_CONFIG}.yaml -d
```

> LSTP configuration (.yaml) for GPIO

```
# SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
# SPDX-License-Identifier: Apache-2.0
# Reference config: one example of every supported LSTP channel type.
# Illustrates YAML schema only — not tied to a specific MCU/board.
---
schema_version: 1
channels:
  0:
    type: management
    enabled: true
    name: LSTP_DEVICE
    lock_state: nonvolatile
    config:
      lstp_version: 1
      num_channels: 1
  1:
    type: gpio
    enabled: true
    name: GPIO
    config:
      ngpio: 2
      pins:
        0:
          name: host_pgood_ok
          direction: output
          default_output: high
          output_drive: push_pull
          output_persist_state: true
          bias: none
          bias_pull_strength_ohm: 0
          output_drive_strength_ma: 0
          slew_rate: 0
          input_debounce_us: 0
          led_support: not_led
        1:
          name: host_pwr_req
          direction: input
          default_output: low
          output_drive: push_pull
          output_persist_state: true
          bias: none
          bias_pull_strength_ohm: 0
          output_drive_strength_ma: 0
          slew_rate: 0
          input_debounce_us: 0
          led_support: not_led
```

- ### Auto-run

> If the x86 server has limited memory resources, the following command can be used to manage the memory consumption of the ARM FVP host emulator by setting memory and swap usage limits:

```
systemd-run --scope -p MemoryHigh=18G -p MemorySwapMax=22G
```

> Activate ARM FVP host emulator

```
systemd-run --scope -p MemoryHigh=18G -p MemorySwapMax=22G sudo -E ./run.sh -m ~/fvp/FVP_RD_V3_R1/models/Linux64_GCC-9.3/FVP_RD_V3_R1 -ast -bmc_ip ${BMC_IP} -uart_to_ap ttyLSTP0 -uart_to_mcp ttyLSTP1 -uart_to_sol ttyLSTP2
```

---

## Basic Test cases

- ### IPMI over serial

> Execute IPMI command in Host

```
[  OK  ] Started Hostname Service.
         Starting Network Manager Script Dispatcher Service...
[  OK  ] Started Network Manager.
[  OK  ] Reached target Network.
         Starting Dropbear SSH daemon...
         Starting Redfish host api discovery service...
         Starting OpenSSH server daemon...
[  OK  ] Started Dropbear SSH daemon.
[  OK  ] Started Network Manager Script Dispatcher Service.
[  OK  ] Finished Redfish host api discovery service.
[  OK  ] Started OpenSSH server daemon.
[  OK  ] Reached target Multi-User System.

Welcome to Buildroot
buildroot login: root
#
#
# ipmitool -I serial-basic -D /dev/ttyAMA2 raw 0x6 0x1
 00 00 00 02 02 00 00 00 00 00 00 00 00 00 00
# [   32.110585] audit: type=1334 audit(1699555428.448:10): prog-id=13 op=UNLOAD
[   32.110598] audit: type=1334 audit(1699555428.448:11): prog-id=12 op=UNLOAD
[   32.110610] audit: type=1334 audit(1699555428.448:12): prog-id=11 op=UNLOAD
# ipmitool -I serial-basic -D /dev/ttyAMA2 mc info
Device ID                 : 0
Device Revision           : 0
Firmware Revision         : 0.02
IPMI Version              : 2.0
Manufacturer ID           : 0
Manufacturer Name         : Unknown
Product ID                : 0 (0x0000)
Product Name              : Unknown (0x00)
Device Available          : yes
Provides Device SDRs      : no
Additional Device Support :
Aux Firmware Rev Info     :
    0x00
    0x00
    0x00
    0x00
#
```

- ### MCTP over serial

> Remote PC use curl to get Process Module temperature through Redfish interface

```
louisl@axiado-workstation:~$ curl -k -u root:0penBmc -X GET https://${BMC_IP}/redfish/v1/Chassis/ProcessorModule/Sensors/temperature_ProcessorModule_CoreTemp
{
  "@odata.id": "/redfish/v1/Chassis/ProcessorModule/Sensors/temperature_ProcessorModule_CoreTemp",
  "@odata.type": "#Sensor.v1_11_1.Sensor",
  "Id": "temperature_ProcessorModule_CoreTemp",
  "Name": "ProcessorModule CoreTemp",
  "Reading": 33.0,
  "ReadingRangeMax": 255.0,
  "ReadingRangeMin": 0.0,
  "ReadingType": "Temperature",
  "ReadingUnits": "Cel",
  "Status": {
    "Health": "OK",
    "State": "Enabled"
  },
  "Thresholds": {
    "LowerCaution": {
      "Reading": 5.0
    },
    "LowerCritical": {
      "Reading": 0.0
    },
    "LowerFatal": {
      "Reading": 0.0
    },
    "UpperCaution": {
      "Reading": 90.0
    },
    "UpperCritical": {
      "Reading": 100.0
    },
    "UpperFatal": {
      "Reading": 0.0
    }
  }
}
```

- ### SOL

> Remote PC use ipmitool to trigger SOL connection

<img width="958" height="164" alt="image" src="https://github.com/user-attachments/assets/79a97639-196a-4e98-ac9d-54a138368a88" />

> It shows host BIOS menu

<img width="658" height="361" alt="image" src="https://github.com/user-attachments/assets/5ecf662a-3f24-4a4d-bed2-31804c0601df" />


- ### Power Control

> Host execute IPMI command, Power Off (Left console: ARM FVP host emulator; Right console: Host)

<img width="1417" height="754" alt="image" src="https://github.com/user-attachments/assets/916dd1a6-a415-41dc-9b93-f999d1d19c84" />


- ### LAN over USB

> BMC and Host ping each other through LAN over USB interface (Left console: BMC; Right console: Host)

<img width="1660" height="700" alt="image" src="https://github.com/user-attachments/assets/871037d8-ec2f-4996-8868-239aaf972fd2" />


- ### CPU error

> Click "ctrl + e" in FVP terminal_uart_mcp console

<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/0c70e584-c7c2-45bb-836c-4eccf7f2cbd3" />

> Remote PC use curl utility to get CPU error log entry through Redfish interface

```
louisl@axiado-workstation:~$ curl -k -u root:0penBmc -X GET https://${BMC_IP}/redfish/v1/Managers/bmc/LogServices/FaultLog/Entries
{
  "@odata.id": "/redfish/v1/Managers/bmc/LogServices/FaultLog/Entries",
  "@odata.type": "#LogEntryCollection.LogEntryCollection",
  "Description": "Collection of FaultLog Dump Entries",
  "Members": [
    {
      "@odata.id": "/redfish/v1/Managers/bmc/LogServices/FaultLog/Entries/1",
      "@odata.type": "#LogEntry.v1_11_0.LogEntry",
      "AdditionalDataSizeBytes": 232,
      "AdditionalDataURI": "/redfish/v1/Managers/bmc/LogServices/FaultLog/Entries/1/attachment",
      "Created": "2026-11-03T06:59:42.660470+00:00",
      "DiagnosticDataType": "CPER",
      "EntryType": "Event",
      "Id": "1",
      "Name": "FaultLog Dump Entry"
    }
  ],
  "Members@odata.count": 1,
  "Name": "FaultLog Dump Entries"
}louisl@axiado-workstation:~$
louisl@axiado-workstation:~$
louisl@axiado-workstation:~$
louisl@axiado-workstation:~$ curl -k -u root:0penBmc -X GET https://${BMC_IP}/redfish/v1/Managers/bmc/LogServices/FaultLog/Entries/1
{
  "@odata.id": "/redfish/v1/Managers/bmc/LogServices/FaultLog/Entries/1",
  "@odata.type": "#LogEntry.v1_11_0.LogEntry",
  "AdditionalDataSizeBytes": 232,
  "AdditionalDataURI": "/redfish/v1/Managers/bmc/LogServices/FaultLog/Entries/1/attachment",
  "Created": "2026-11-03T06:59:42.660470+00:00",
  "DiagnosticDataType": "CPER",
  "EntryType": "Event",
  "Id": "1",
  "Name": "FaultLog Dump Entry"
}
```