# Group Policy | Computer Configuration
Start > Edit group Policy > Local Computer Policy
```
Edit group policy
```

## Administrative Templates 
Local Computer Policy > Computer Configuration > **Administrative Templates**

Complete group policy [list](https://admx.help/?Category=Windows_10_2016)
Windows directory location
```
C:\Windows\PolicyDefinitions
```

### Control Panel
* [Allow online tips](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.ControlPanel::AllowOnlineTips) = DISABLE

(Personalization)[https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.ControlPanelDisplay::CPL_Personalization_NoLockScreenCamera]
* Prevent enabling lock screen camera = ENABLE

[Regional and Language Options](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.Globalization::AllowInputPersonalization)
* Allow users to enable online speech recognition services = DISABLE

Regional and Language Options> [Handwriting personalization](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.Globalization::ImplicitDataCollectionOff_2)
* Turn off automatic learning = ENABLE

### Network
TODO

[Offline Files](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.OfflineFiles::Pol_Enabled)
* Allow or Disallow use of the Offline Files feature = DISABLE

TODO

### Start Menu and Taskbar
* Do not keep history of recently opened documents = ENABLE
* Remove ["Recently added"](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.StartMenu::HideRecentlyAddedApps) list from Start Menu = ENABLE
* Remove frequent programs list from Start Menu

### System
[Device Health Attestation Service](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.TrustedPlatformModule::OptIntoDSHA_Name)
* Enable Device Health Attestation Monitoring and Reporting = DISABLED

[Device Installation](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.DeviceSoftwareSetup::DeviceInstall_RequestAdditionalSoftwareSendToWER)
* Prevent Windows from sending an error report when a device driver requests additional software during installation = ENABLED

Internet Communication Management > [Internet Communication settings](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.InternetCommunicationManagement::CEIPEnable)
* Turn off Windows Customer Experience Improvement Program = ENABLED
* Turn off Help and Support Center "Did you know?" content = ENABLED
* Turn off Help and Support Center Microsoft Knowledge Base search = ENABLED
* Turn off Windows Error Reporting = ENABLED
* Turn off Search Companion content file updates = ENABLED
* Turn off Internet download for Web publishing and online ordering wizards = ENABLED
* Turn off the "Publish to Web" task for files and folders = ENABLED
* Turn off the Windows Messenger Customer Experience Improvement Program = ENABLED
* Turn off handwriting personalization data sharing = ENABLED

//NET Logon and onwards / below //TODO







### Windows Components 
Full path: **Computer Configuration** > **Administrative Templates** > **Windows Components**
<p>

[App Package Deployment](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.Appx::AllowSharedLocalAppData)
* Allow a Windows app to share application data between users = DISABLE
* Allows development of Windows Store apps and installing them from an integrated development environment (IDE) = DISABLE

[App Privacy](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.AppPrivacy::LetAppsAccessAccountInfo)
* Let Windows apps access account information = DISABLE
* Let Windows apps access an eye tracker device = DISABLE
* Let Windows apps access call history = DISABLE
* Let Windows apps access contacts = DISABLE
* Let Windows apps access diagnostic information about other apps = DISABLE
* Let Windows apps access email = DISABLE
* Let Windows apps access location = DISABLE
* Let Windows apps access messaging = DISABLE
* Let Windows apps access motion = DISABLE
* Let Windows apps access the calendar = DISABLE
* Let Windows apps access trusted devices = DISABLE
* Let Windows apps access user movements while running in the background = DISABLE
* Let Windows apps activate with voice = DISABLE
* Let Windows apps activate with voice while the system is locked = DISABLE
* Let Windows apps control radios = DISABLE
* Let Windows apps make phone calls = DISABLE

[Application Compatibility](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.ApplicationCompatibility::AppCompatTurnOffUserActionRecord)
* Turn off Steps Recorder = ENABLE
* Turn off Inventory Collector = ENABLE
* Turn off Application Telemetry = ENABLE
* Turn off Application Compatibility Engine (maybe?) //Verify //TODO

[Cloud Content](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.CloudContent::DisableSoftLanding)
* Turn off Microsoft consumer experiences = ENABLE
* Do not show Windows tips = ENABLE

[Connect](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.Connect::AllowProjectionToPC)
* Don't allow this PC to be projected to = ENABLE
* Require pin for pairing = ENABLE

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

[Desktop Gadgets](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.SideBar::TurnOffSidebar_2)
* Restrict unpacking and installation of gadgets that are not digitally signed = ENABLED
* Turn off desktop gadgets = ENABLED
* Turn Off user-installed desktop gadgets = ENABLED

[Device Registration](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.WorkplaceJoin::WJ_AutoJoin)
* Register domain joined computers as devices = DISABLED

[Digital Locker](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.DigitalLocker::Digitalx_DiableApplication_TitleText_2) - Deprecated feature
* Do not allow Digital Locker to run

[Edge UI](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.EdgeUI::DisableHelpSticker)
* Allow edge swipe = DISABLE
* Disable help tips = ENABLE

[File Explorer](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.WindowsExplorer::ExplorerRibbonStartsMinimized)
* Start File Explorer with ribbon minimized = ENABLED(Always open new File Explorer windows with the ribbon minimized)
* Show sleep in the power options menu = ENABLED

[File History](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.FileHistory::DisableFileHistory)
* Turn off File History = ENABLED

[Find My Device](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.FindMyDevice::FindMy_AllowFindMyDeviceConfig)
* Turn On/Off Find My Device

[Game Explorer](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.GameExplorer::ListRecentlyPlayed_2)
Turn off tracking of last play time of games in the Games folder = ENABLED

[Location and Sensors](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.Sensors::DisableLocation_2)
* Turn off location = ENABLE
* Turn off location scripting = ENABLE

Location and Sensors > [Windows Location Provider](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.Sensors.WindowsLocationProvider::DisableWindowsLocationProvider_1)
* Turn off Windows Location Provider = ENABLE

[Maintenance Scheduler](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.MaintenanceScheduler::WakeUpPolicy)
* Automatic Maintenance WakeUp Policy = DISABLE

[Maps](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.WinMaps::TurnOffAutoUpdate)
* Turn off Automatic Download and Update of Map Data
* Turn off unsolicited network traffic on the Offline Maps settings page

[MDM](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.MDM::MDM_MDM_DisplayName)
* Disable MDM Enrollment = ENABLE
* Enable automatic MDM enrollment using default Azure AD credentials = DISABLE

[Messaging](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.Messaging::AllowMessageSync)
* Allow Message Service Cloud Sync

[Microsoft account](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.MicrosoftAccount::MicrosoftAccount_DisableUserAuth)
* Block all consumer Microsoft account user authentication = ENABLED

[Microsoft User Experience Virtualization]() //TODO

[NetMeeting](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.NetMeeting::DisableRDS)
* Disable remote Desktop Sharing = ENABLED

[OneDrive](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.OneDrive::PreventOneDriveFileSyncOnMeteredNetwork)
* Prevent OneDrive files from syncing over metered connections = ENABLED
* Prevent OneDrive from generating network traffic until the user signs in to OneDrive = ENABLED
* Prevent the usage of OneDrive for file storage = ENABLED
* Save documents to OneDrive by default = DISABLED

[Online Assistance](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.HelpAndSupport::ActiveHelp)
* Turn off Active Help = ENABLED

[Remote Desktop Services]() - //TODO

[Search](https://admx.help/?Category=Windows_10_2016&Policy=FullArmor.Policies.3B9EA2B5_A1D1_4CD5_9EDE_75B22990BC21::AllowCloudSearch) - Can add intranet locations //TODO
* Allow Cloud Search = DISABLE
* Allow Cortana above lock screen = DISABLE
* Allow Cortana = DISABLE
* Allow Cortana Page in OOBE on an AAD account = DISABLE
* Allow search and Cortana to use location = DISABLE
* Don't search the web or display web results in Search = ENABLE
* Don't search the web or display web results in Search over metered connections = ENABLE
* Do not allow web search = ENABLE
* Enable indexing of online delegate mailboxes = DISABLE
* Enable indexing uncached Exchange folders = DISABLE
* Prevent indexing e-mail attachments = ENABLE
* Prevent indexing files in offline files cache = ENABLE
* Prevent indexing Microsoft Office Outlook = ENABLE
* Prevent indexing when running on battery power to conserve energy = ENABLE
* Set the SafeSearch setting for Search = DISABLE
* Set what information is shared in Search = ENABLE(Anonymous info)
* Stop indexing in the event of limited hard drive space = ENABLE(5000)

[Speech](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.Speech::AllowSpeechModelUpdate)
* Allow Automatic Update of Speech Data = DISABLE

[Store](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.WindowsStore::DisableAutoInstall)
* Turn off Automatic Download and Install of updates = ENABLE
* Turn off the offer to update to the latest version of Windows = ENABLE

[Sync your settings](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.SettingSync::DisableSettingSync)
* Do not sync = ENABLE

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

