# Computer Configuration 
Complete group policy [list](https://admx.help/?Category=Windows_10_2016)
Windows directory location
```
C:\Windows\PolicyDefinitions
```

## Administrative Templates 
System > Internet Communication Management > [Internet Communication settings](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.InternetCommunicationManagement::CEIPEnable)
* Turn off Windows Customer Experience Improvement Program = ENABLED
* Turn off Help and Support Center "Did you know?" content = ENABLED
* Turn off Help and Support Center Microsoft Knowledge Base search = ENABLED
* Turn off Windows Error Reporting = ENABLED
* Turn off Search Companion content file updates = ENABLED
* Turn off Internet download for Web publishing and online ordering wizards = ENABLED
* Turn off the "Publish to Web" task for files and folders = ENABLED
* Turn off the Windows Messenger Customer Experience Improvement Program = ENABLED
* Turn off handwriting personalization data sharing = ENABLED

[Cloud Content](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.CloudContent::DisableSoftLanding)
* Do not show Windows tips = ENABLED 
* Turn off Microsoft consumer experiences = ENABLED 

[Connect](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.Connect::AllowProjectionToPC)
* Don't allow this PC to be projected to = ENABLED 
* Require pin for pairing = ENABLED (Always)

### Windows Components 

[Data collection and Preview Builds](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.DataCollection::AllowCommercialDataPipeline)
DISABLE:
* Toggle user control over Insider builds
* Allow commercial data pipeline
* Allow device name to be sent in Windows diagnostic data
* Allow Telemetry
* Configure the Commercial ID

ENABLE:
* Limit Enhanced diagnostic data to the minimum required by Windows Analytics
* Do not show feedback notifications

Delivery Optimization > [Data collection and Preview Builds](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.DeliveryOptimization::AbsoluteMaxCacheSize)
* Absolute Max Cache Size (in GB) = ENABLED (5)
* Download Mode = ENABLED (99)
* Maximum Download Bandwidth (in KB/s) = ENABLED (1)
* Max Upload Bandwidth (in KB/s) = ENABLED (1)
* Minimum disk size allowed to use Peer Caching (in GB) = ENABLED (100000)
* Minimum Peer Caching Content File Size (in MB) = ENABLED (100000)
* Minimum RAM capacity (inclusive) required to enable use of Peer Caching (in GB) = ENABLED (100000)
* Monthly Upload Data Cap (in GB) = ENABLED (1)
* Maximum Download Bandwidth (percentage) = ENABLED (1)
* Maximum Foreground Download Bandwidth (in KB/s) = ENABLED (1)
* Maximum Foreground Download Bandwidth (percentage) = ENABLED (1)
* Maximum Background Download Bandwidth (percentage) = ENABLED (1)

[Text input](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.TextInput::AllowLinguisticDataCollection)
* Improve inking and typing recognition = DISABLE

[Windows Calendar](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.WindowsCalendar::TurnOffWinCal_2)
* Turn off Windows Calendar = ENABLE

[Windows Media Digital Rights Management](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.DigitalRights2::DisableOnline)
* Prevent Windows Media DRM Internet Access = ENABLE

[Windows Messenger](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.WindowsMessenger::WinMSG_NoWindowsMsg_Comp)
* Do not allow Windows Messenger to be run = ENABLE
* Do not automatically start Windows Messenger initially = ENABLE

[Windows Mobility Center](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.MobilePCMobilityCenter::MobilityCenterEnable_2)
* Turn off Windows Mobility Center

Windows Remote Management (WinRM) > [WinRM Service](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.WindowsRemoteManagement::AllowAutoConfig)
* Allow remote server management through WinRM = DISABLE

[Windows Remote Shell](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.WindowsRemoteShell::AllowRemoteShellAccess)
* Allow Remote Shell Access

