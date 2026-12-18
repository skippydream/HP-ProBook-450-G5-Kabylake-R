# HP ProBook 450 G5

OpenCore setup for running Hackintosh on HP ProBook 450 G5  
  
**OpenCore 1.0.8** - macOS Sequoia 15.8.4 - SMBIOS `MacBookPro15,2`

## Before you use it
The config.plist is not ready to boot as is: the SMBIOS values must be different for each hack.  
In `PlatformInfo > Generic`, replace every `ADDYOURS` value (`MLB`, `ROM`, `SystemSerialNumber`, `SystemUUID`) with your own.  
You can use this tool: https://github.com/corpnewt/GenSMBIOS

Wi-Fi uses `itlwm.kext`, so you also need the [HeliPort](https://github.com/OpenIntelWireless/HeliPort) app to connect to networks.

### Laptop Specifications:
- Intel i7-8550U (8) @ 1.80GHz CPU 
- Intel UHD 620 Graphics
- 16GB DDR4-2400 MHz RAM
- Samsung 850 EVO M.2 250GB SSD (SATA)
- 15.6 Full HD Display
- I2C HID TouchPad (VoodooI2C)
- Intel Dual Band Wi-Fi and Bluetooth Card
- 2 USB 3.0 Ports, 1 USB 2.0 Port
- HDMI Port
- SD Card Reader


### BIOS V 1.31 Setup:
- Enable Embedded LAN Controller
- Disable Fast Boot
- Disable Power On when AC Detected
- Disable Power On when Lid is Opened
- Disable Secure Boot
- Disable Legacy Boot
- Enable Turbo Boost
- Enable Hyperthreading
- Enable Multi Processor
- Enable VT-x
- Disable Wake on LAN
- Video Memory Size: 64MB
- Enable Runtime Power Management
- Disable Extended Idle Power States
- Enable Deep Sleep
- Disable Wake when Lid is Opened
- Disable Wake on USB
- Enable Power Control

### What works:
- macOS Sequoia 15.8.4
- UEFI booting via OpenCore
- Built-in keyboard (with special function keys)
- Built-in trackpad (Full gestures)
- Audio Control Hotkeys
- Integrated Camera
- Wifi (with HeliPort), Ethernet and Bluetooth
- Native audio with AppleALC, including headphone
- Built-in mic
- Native power management
- Battery status
- USB 3.0 Ports
- Audio on internal speaker and headphone
- Sleep and Wake 

### Should be working, but not tested:
- HDMI Video and Audio
- USB-C Port
- Headset mic on the combo jack

### Notes:
- `NVMeFix.kext` is not included because this laptop uses a SATA SSD. Add it if yours is NVMe.
- `IntelBTPatcher.kext` is not included because it causes a kernel panic on Sequoia.

### Kexts:
| Kext | Version |
| --- | --- |
| AppleALC | 1.9.8 |
| BlueToolFixup | 2.7.2 |
| ECEnabler | 1.0.6 |
| IntelBluetoothFirmware | 2.4.0 |
| itlwm | 2.3.0 |
| Lilu | 1.7.2 |
| RealtekCardReader | 0.9.8 |
| RealtekCardReaderFriend | 1.0.5 |
| RealtekRTL8111 | 3.0.4 |
| RestrictEvents | 1.1.6 |
| SMCBatteryManager | 1.3.8 |
| SMCLightSensor | 1.3.8 |
| SMCProcessor | 1.3.8 |
| USBPorts | 1.0 |
| VirtualSMC | 1.3.8 |
| VoodooI2C | 2.9.1 |
| VoodooI2CHID | 1 |
| VoodooPS2Controller | 2.3.7 |
| WhateverGreen | 1.7.1 |

## TouchPad and Gesture
```swift
/*
 * Find USTP:          55 53 54 50 08
 * Replace XSTP:       58 53 54 50 08
 */
DefinitionBlock("", "SSDT", 2, "hack", "I2Cpatch", 0)
{
    External (_SB_.PCI0.I2C1, DeviceObj)
    External (_SB_.PCI0.I2C1.TPD0, DeviceObj)
    External (SDM1, FieldUnitObj)
    External (GPEN, FieldUnitObj)

    Scope (\)
    {
        If (_OSI ("Darwin"))
        {
            GPEN = One
            SDM1 = Zero
        }

        Scope (_SB.PCI0.I2C1)
        {
            If (_OSI ("Darwin"))
            {
                Name (USTP, One)
            }

            Scope (TPD0)
            {
                If (_OSI ("Darwin"))
                {
                    Name (OSYS, 0x07DC)
                }
            }
        }
    }
}
```
#### Thanks to:
- [Baio1977](https://github.com/Baio1977/HP-ProBook-450-G5-Kabylake-R) for the original EFI this repository is based on
- https://dortania.github.io/OpenCore-Install-Guide/
