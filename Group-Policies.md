

Computer Configuration > Administrative Templates > System > Internet Communication Management > [Internet Communication settings](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.InternetCommunicationManagement::CEIPEnable)
* Turn off Windows Customer Experience Improvement Program = ENABLED
* Turn off Help and Support Center "Did you know?" content = ENABLED
* Turn off Help and Support Center Microsoft Knowledge Base search = ENABLED
* Turn off Windows Error Reporting = ENABLED
* Turn off Search Companion content file updates = ENABLED
* Turn off Internet download for Web publishing and online ordering wizards = ENABLED
* Turn off the "Publish to Web" task for files and folders = ENABLED
* Turn off the Windows Messenger Customer Experience Improvement Program = ENABLED
* Turn off handwriting personalization data sharing = ENABLED

Computer Configuration > Administrative Templates > [Cloud Content](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.CloudContent::DisableSoftLanding)
* Do not show Windows tips = ENABLED 
* Turn off Microsoft consumer experiences = ENABLED 

Computer Configuration > Administrative Templates > [Connect](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.Connect::AllowProjectionToPC)
* Don't allow this PC to be projected to = ENABLED 
* Require pin for pairing = ENABLED (Always)

Computer Configuration > Administrative Templates > Windows Components > [Data collection and Preview Builds](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.DataCollection::AllowCommercialDataPipeline)
DISABLE:
* Toggle user control over Insider builds
* Allow commercial data pipeline
* Allow device name to be sent in Windows diagnostic data
* Allow Telemetry
* Configure the Commercial ID

ENABLE:
* Limit Enhanced diagnostic data to the minimum required by Windows Analytics
* Do not show feedback notifications

Computer Configuration > Administrative Templates > Delivery Optimization > [Data collection and Preview Builds](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.DeliveryOptimization::AbsoluteMaxCacheSize)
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

