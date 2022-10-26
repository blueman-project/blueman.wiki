Hello all,

I am new here. I hope I'm doing everything right, I'm quite new to all this. I hope you can help me. 

****Desktop PC:**** Ear-enclosing headphones work. In-ear headphones work.

Blueman: 2.12
BlueZ: 5.53
Distribution:
Desktop environment:
`hiphopconnect@EMC22:~$ cat /etc/os-release
NAME="Linux Mint"
VERSION="20.3 (Una)"
ID=linuxmint
ID_LIKE=ubuntu
PRETTY_NAME="Linux Mint 20.3"
VERSION_ID="20.3"
HOME_URL="https://www.linuxmint.com/"
SUPPORT_URL="https://forums.linuxmint.com/"
BUG_REPORT_URL="http://linuxmint-troubleshooting-guide.readthedocs.io/en/latest/"
PRIVACY_POLICY_URL="https://www.linuxmint.com/"
VERSION_CODENAME=una
UBUNTU_CODENAME=focal
hiphopconnect@EMC22:~$ lsb_release -a
No LSB modules are available.
Distributor ID:	Linuxmint
Description:	Linux Mint 20.3
Release:	20.3
Codename:	una
hiphopconnect@EMC22:~$ uname -r
5.4.0-126-generic
hiphopconnect@EMC22:~$ cat /etc/os-release
NAME="Linux Mint"
VERSION="20.3 (Una)"
ID=linuxmint
ID_LIKE=ubuntu
PRETTY_NAME="Linux Mint 20.3"
VERSION_ID="20.3"
HOME_URL="https://www.linuxmint.com/"
SUPPORT_URL="https://forums.linuxmint.com/"
BUG_REPORT_URL="http://linuxmint-troubleshooting-guide.readthedocs.io/en/latest/"
PRIVACY_POLICY_URL="https://www.linuxmint.com/"
VERSION_CODENAME=una
UBUNTU_CODENAME=focal
hiphopconnect@EMC22:~$ `


Laptop: Ear-enclosing headphones do NOT work. In-ear headphones work.

Blueman: 2.3.4
BlueZ: 5.64
Distribution: 
Desktop environment:
`
hiphopconnect@EMC25:~$ cat /etc/os-release
lsb_release -a
hostnamectl
NAME="Linux Mint"
VERSION="21 (Vanessa)"
ID=linuxmint
ID_LIKE="ubuntu debian"
PRETTY_NAME="Linux Mint 21"
VERSION_ID="21"
HOME_URL="https://www.linuxmint.com/"
SUPPORT_URL="https://forums.linuxmint.com/"
BUG_REPORT_URL="http://linuxmint-troubleshooting-guide.readthedocs.io/en/latest/"
PRIVACY_POLICY_URL="https://www.linuxmint.com/"
VERSION_CODENAME=vanessa
UBUNTU_CODENAME=jammy
No LSB modules are available.
Distributor ID:	Linuxmint
Description:	Linux Mint 21
Release:	21
Codename:	vanessa
 Static hostname: EMC25
       Icon name: computer-laptop
         Chassis: laptop
      Machine ID: 15d80b4845fe41218957f53f8efa7671
         Boot ID: aee8abae0be9406089dbe14994f5b76b
Operating System: Linux Mint 21                   
          Kernel: Linux 5.15.0-52-generic
    Architecture: x86-64
 Hardware Vendor: Lenovo
  Hardware Model: ThinkPad L15 Gen 2a
hiphopconnect@EMC25:~$ uname -r
5.15.0-52-generic
hiphopconnect@EMC25:~$ cat /etc/os-release
NAME="Linux Mint"
VERSION="21 (Vanessa)"
ID=linuxmint
ID_LIKE="ubuntu debian"
PRETTY_NAME="Linux Mint 21"
VERSION_ID="21"
HOME_URL="https://www.linuxmint.com/"
SUPPORT_URL="https://forums.linuxmint.com/"
BUG_REPORT_URL="http://linuxmint-troubleshooting-guide.readthedocs.io/en/latest/"
PRIVACY_POLICY_URL="https://www.linuxmint.com/"
VERSION_CODENAME=vanessa
UBUNTU_CODENAME=jammy
hiphopconnect@EMC25:~$ 
`

Unfortunately, my ear-enclosing Bluetooth headphones (headset) don't work on my laptop and I've tried everything. I hope you can help me.

With these instructions ([Bluetooth Probleme lösen](https://www.pcwelt.de/article/1177607/typische-bluetooth-probleme-in-linux-loesen.html)), I was able to integrate the headphones wonderfully under my desktop computer. Attached are the specifications.

Unfortunately it doesn't work on my laptop. Please find attached the specifications.

I just don't know what to do. I don't understand what the difference is. Attached are the data sheets of the two headphones. The in-ear headphones (headset) work perfectly. Unfortunately, the ear-enclosing headphones don't work at all. [Ear-closed you must scroll down](https://www.beyerdynamic.de/lagoon-anc-explorer.html) [In-Ear ](https://www.beyerdynamic.de/blue-byrd.html)

****Desktop PC:**** Ear-enclosing headphones work. In-ear headphones work.

****Laptop:**** Ear-enclosing headphones do NOT work. In-ear headphones work.
`
hiphopconnect@EMC25:~$ blueman-applet --loglevel debug
blueman-applet 19.20.26 INFO     PluginManager:87 load_plugin: ['DisconnectItems', 'AutoConnect', 'ConnectionNotifier', 'SerialManager', 'DiscvManager', 'GameControllerWakelock', 'RecentConns', 'Menu', 'ShowConnected', 'DBusService', 'KillSwitch', 'PowerManager', 'DhcpClient', 'NMDUNSupport', 'PPPSupport', 'ExitItem', 'NetUsage', 'NMPANSupport', 'StandardItems', 'AuthAgent', 'StatusNotifierItem', 'StatusIcon', 'TransferService', 'Networking']
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.Menu.Menu'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.DisconnectItems.DisconnectItems'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.StatusIcon.StatusIcon'>
blueman-applet 19.20.26 DEBUG    Base:60 do_g_properties_changed: /org/bluez/hci0 {'Address': 'E0:0A:F6:65:B5:40', 'AddressType': 'public', 'Name': 'EMC25', 'Alias': 'EMC25', 'Class': 8126732, 'Powered': True, 'Discoverable': True, 'DiscoverableTimeout': 0, 'Pairable': True, 'PairableTimeout': 0, 'Discovering': False, 'UUIDs': ['00001133-0000-1000-8000-00805f9b34fb', '0000110e-0000-1000-8000-00805f9b34fb', '00001105-0000-1000-8000-00805f9b34fb', '00001132-0000-1000-8000-00805f9b34fb', '00001200-0000-1000-8000-00805f9b34fb', '00001104-0000-1000-8000-00805f9b34fb', '00005005-0000-1000-8000-0002ee000001', '00001108-0000-1000-8000-00805f9b34fb', '0000110c-0000-1000-8000-00805f9b34fb', '00001801-0000-1000-8000-00805f9b34fb', '0000112f-0000-1000-8000-00805f9b34fb', '0000180a-0000-1000-8000-00805f9b34fb', '0000110b-0000-1000-8000-00805f9b34fb', '00001800-0000-1000-8000-00805f9b34fb', '0000111f-0000-1000-8000-00805f9b34fb', '0000110a-0000-1000-8000-00805f9b34fb', '00001106-0000-1000-8000-00805f9b34fb'], 'Modalias': 'usb:v1D6Bp0246d0540', 'Roles': ['central', 'peripheral']}
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.DBusService.DBusService'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.AutoConnect.AutoConnect'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.ConnectionNotifier.ConnectionNotifier'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.SerialManager.SerialManager'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.DiscvManager.DiscvManager'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.GameControllerWakelock.GameControllerWakelock'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.PowerManager.PowerManager'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.RecentConns.RecentConns'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.ShowConnected.ShowConnected'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.KillSwitch.KillSwitch'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.DhcpClient.DhcpClient'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.PPPSupport.PPPSupport'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.ExitItem.ExitItem'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.StandardItems.StandardItems'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.AuthAgent.AuthAgent'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.StatusNotifierItem.StatusNotifierItem'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.TransferService.TransferService'>
blueman-applet 19.20.26 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.Networking.Networking'>
blueman-applet 19.20.26 INFO     Networking:35 load_nap_settings: Loading NAP settings
blueman-applet 19.20.26 INFO     KillSwitch:106 io_event  : killswitch registered 0
blueman-applet 19.20.26 INFO     KillSwitch:122 io_event  : State: True
blueman-applet 19.20.26 INFO     PowerManager:179 update_power_state: off False | foff False | on True | current state True | new state True
blueman-applet 19.20.26 INFO     KillSwitch:85 _on_connman_vanished: net.connman vanished
blueman-applet 19.20.26 INFO     KillSwitch:106 io_event  : killswitch registered 4
blueman-applet 19.20.26 INFO     KillSwitch:122 io_event  : State: True
blueman-applet 19.20.26 INFO     PowerManager:179 update_power_state: off False | foff False | on True | current state True | new state True
blueman-applet 19.20.26 INFO     TransferService:234 _on_dbus_name_appeared: org.bluez.obex :1.71
blueman-applet 19.20.26 INFO     Applet:63 _on_dbus_name_appeared: org.bluez :1.232
blueman-applet 19.20.26 DEBUG    Base:60 do_g_properties_changed: /org/bluez/hci0/dev_00_22_BB_76_0D_E4 {'Address': '00:22:BB:76:0D:E4', 'AddressType': 'public', 'Name': 'Blue Byrd (2nd gen.)', 'Alias': 'Blue Byrd (2nd gen.)', 'Class': 2360344, 'Icon': 'audio-headphones', 'Paired': True, 'Trusted': True, 'Blocked': False, 'LegacyPairing': False, 'Connected': False, 'UUIDs': ['00000000-deca-fade-deca-deafdecacaff', '00001101-0000-1000-8000-00805f9b34fb', '00001107-d102-11e1-9b23-00025b00a5a5', '00001108-0000-1000-8000-00805f9b34fb', '0000110b-0000-1000-8000-00805f9b34fb', '0000110c-0000-1000-8000-00805f9b34fb', '0000110e-0000-1000-8000-00805f9b34fb', '0000111e-0000-1000-8000-00805f9b34fb', '00001200-0000-1000-8000-00805f9b34fb', '00001800-0000-1000-8000-00805f9b34fb', '0000180f-0000-1000-8000-00805f9b34fb', '931c7e8a-540f-4686-b798-e8df0a2ad9f7'], 'Modalias': 'usb:v2E50p000Bd0107', 'Adapter': '/org/bluez/hci0', 'ServicesResolved': False}
blueman-applet 19.20.26 DEBUG    Base:60 do_g_properties_changed: /org/bluez/hci0/dev_00_22_BB_74_14_91 {'Address': '00:22:BB:74:14:91', 'AddressType': 'public', 'Name': 'Lagoon ANC ', 'Alias': 'Lagoon ANC ', 'Class': 2360344, 'Icon': 'audio-headphones', 'Paired': False, 'Trusted': True, 'Blocked': False, 'LegacyPairing': False, 'Connected': False, 'UUIDs': ['0000110d-0000-1000-8000-00805f9b34fb', '0000110b-0000-1000-8000-00805f9b34fb', '0000110e-0000-1000-8000-00805f9b34fb', '0000110f-0000-1000-8000-00805f9b34fb', '0000111e-0000-1000-8000-00805f9b34fb', '00001108-0000-1000-8000-00805f9b34fb', '00001131-0000-1000-8000-00805f9b34fb'], 'Adapter': '/org/bluez/hci0', 'ServicesResolved': False}
blueman-applet 19.20.26 INFO     Functions:114 launch    : Gtk eventtime is 0, not using LaunchContext
blueman-applet 19.20.26 INFO     BluezAgent:56 register_agent: Register Agent
blueman-applet 19.20.26 INFO     Networking:71 set_nap   : set nap False
blueman-applet 19.20.26 ERROR    AgentManager:20 on_register_failed: /org/bluez/obex/agent/blueman org.bluez.obex.Error.AlreadyExists Agent already exists
blueman-applet 19.20.26 INFO     ShowConnected:50 enumerate_connections: Found 0 existing connections
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.Networking.Networking object at 0x7f50cd899a20>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.TransferService.TransferService object at 0x7f50cd899cf0>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.StatusNotifierItem.StatusNotifierItem object at 0x7f50cd899b10>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.AuthAgent.AuthAgent object at 0x7f50cd8994e0>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.StandardItems.StandardItems object at 0x7f50cd899630>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.ExitItem.ExitItem object at 0x7f50cd899450>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.PPPSupport.PPPSupport object at 0x7f50cd899120>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.DhcpClient.DhcpClient object at 0x7f50cd8993c0>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.KillSwitch.KillSwitch object at 0x7f50cd8992d0>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.ShowConnected.ShowConnected object at 0x7f50cd8992a0>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.RecentConns.RecentConns object at 0x7f50cd898dc0>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.PowerManager.PowerManager object at 0x7f50cd898e20>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.GameControllerWakelock.GameControllerWakelock object at 0x7f50cd898d30>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.DiscvManager.DiscvManager object at 0x7f50cd898d00>
blueman-applet 19.20.26 DEBUG    SerialManager:50 on_delete : Terminating any running scripts
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.SerialManager.SerialManager object at 0x7f50cd898cd0>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.ConnectionNotifier.ConnectionNotifier object at 0x7f50cd898ca0>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.AutoConnect.AutoConnect object at 0x7f50cd8986a0>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.DBusService.DBusService object at 0x7f50cd898640>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <StatusIcon.StatusIcon object at 0x7f50d33d5cc0 (blueman+plugins+applet+StatusIcon+StatusIcon at 0x55cd04cd0660)>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.DisconnectItems.DisconnectItems object at 0x7f50d1fe4be0>
blueman-applet 19.20.26 DEBUG    BasePlugin:63 _on_plugin_delete: Deleting plugin instance <blueman.plugins.applet.Menu.Menu object at 0x7f50d1fe5090>
hiphopconnect@EMC25:~$ killall blueman-applet
hiphopconnect@EMC25:~$ blueman-applet --loglevel debug
blueman-applet 19.22.28 INFO     PluginManager:87 load_plugin: ['DisconnectItems', 'AutoConnect', 'ConnectionNotifier', 'SerialManager', 'DiscvManager', 'GameControllerWakelock', 'RecentConns', 'Menu', 'ShowConnected', 'DBusService', 'KillSwitch', 'PowerManager', 'DhcpClient', 'NMDUNSupport', 'PPPSupport', 'ExitItem', 'NetUsage', 'NMPANSupport', 'StandardItems', 'AuthAgent', 'StatusNotifierItem', 'StatusIcon', 'TransferService', 'Networking']
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.Menu.Menu'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.DisconnectItems.DisconnectItems'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.StatusIcon.StatusIcon'>
blueman-applet 19.22.28 DEBUG    Base:60 do_g_properties_changed: /org/bluez/hci0 {'Address': 'E0:0A:F6:65:B5:40', 'AddressType': 'public', 'Name': 'EMC25', 'Alias': 'EMC25', 'Class': 8126732, 'Powered': True, 'Discoverable': True, 'DiscoverableTimeout': 0, 'Pairable': False, 'PairableTimeout': 0, 'Discovering': False, 'UUIDs': ['00001133-0000-1000-8000-00805f9b34fb', '0000110e-0000-1000-8000-00805f9b34fb', '00001105-0000-1000-8000-00805f9b34fb', '00001132-0000-1000-8000-00805f9b34fb', '00001200-0000-1000-8000-00805f9b34fb', '00001104-0000-1000-8000-00805f9b34fb', '00005005-0000-1000-8000-0002ee000001', '00001108-0000-1000-8000-00805f9b34fb', '0000110c-0000-1000-8000-00805f9b34fb', '00001801-0000-1000-8000-00805f9b34fb', '0000112f-0000-1000-8000-00805f9b34fb', '0000180a-0000-1000-8000-00805f9b34fb', '0000110b-0000-1000-8000-00805f9b34fb', '00001800-0000-1000-8000-00805f9b34fb', '0000111f-0000-1000-8000-00805f9b34fb', '0000110a-0000-1000-8000-00805f9b34fb', '00001106-0000-1000-8000-00805f9b34fb'], 'Modalias': 'usb:v1D6Bp0246d0540', 'Roles': ['central', 'peripheral']}
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.DBusService.DBusService'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.AutoConnect.AutoConnect'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.ConnectionNotifier.ConnectionNotifier'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.SerialManager.SerialManager'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.DiscvManager.DiscvManager'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.GameControllerWakelock.GameControllerWakelock'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.PowerManager.PowerManager'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.RecentConns.RecentConns'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.ShowConnected.ShowConnected'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.KillSwitch.KillSwitch'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.DhcpClient.DhcpClient'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.PPPSupport.PPPSupport'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.ExitItem.ExitItem'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.StandardItems.StandardItems'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.AuthAgent.AuthAgent'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.StatusNotifierItem.StatusNotifierItem'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.TransferService.TransferService'>
blueman-applet 19.22.28 INFO     PluginManager:160 __load_plugin: loading <class 'blueman.plugins.applet.Networking.Networking'>
blueman-applet 19.22.28 INFO     Networking:35 load_nap_settings: Loading NAP settings
blueman-applet 19.22.28 INFO     KillSwitch:106 io_event  : killswitch registered 0
blueman-applet 19.22.28 INFO     KillSwitch:122 io_event  : State: True
blueman-applet 19.22.28 INFO     PowerManager:179 update_power_state: off False | foff False | on True | current state True | new state True
blueman-applet 19.22.28 INFO     KillSwitch:85 _on_connman_vanished: net.connman vanished
blueman-applet 19.22.28 INFO     KillSwitch:106 io_event  : killswitch registered 4
blueman-applet 19.22.28 INFO     KillSwitch:122 io_event  : State: True
blueman-applet 19.22.28 INFO     PowerManager:179 update_power_state: off False | foff False | on True | current state True | new state True
blueman-applet 19.22.28 INFO     TransferService:234 _on_dbus_name_appeared: org.bluez.obex :1.71
blueman-applet 19.22.28 INFO     Applet:63 _on_dbus_name_appeared: org.bluez :1.232
blueman-applet 19.22.28 DEBUG    Base:60 do_g_properties_changed: /org/bluez/hci0/dev_00_22_BB_76_0D_E4 {'Address': '00:22:BB:76:0D:E4', 'AddressType': 'public', 'Name': 'Blue Byrd (2nd gen.)', 'Alias': 'Blue Byrd (2nd gen.)', 'Class': 2360344, 'Icon': 'audio-headphones', 'Paired': True, 'Trusted': True, 'Blocked': False, 'LegacyPairing': False, 'Connected': False, 'UUIDs': ['00000000-deca-fade-deca-deafdecacaff', '00001101-0000-1000-8000-00805f9b34fb', '00001107-d102-11e1-9b23-00025b00a5a5', '00001108-0000-1000-8000-00805f9b34fb', '0000110b-0000-1000-8000-00805f9b34fb', '0000110c-0000-1000-8000-00805f9b34fb', '0000110e-0000-1000-8000-00805f9b34fb', '0000111e-0000-1000-8000-00805f9b34fb', '00001200-0000-1000-8000-00805f9b34fb', '00001800-0000-1000-8000-00805f9b34fb', '0000180f-0000-1000-8000-00805f9b34fb', '931c7e8a-540f-4686-b798-e8df0a2ad9f7'], 'Modalias': 'usb:v2E50p000Bd0107', 'Adapter': '/org/bluez/hci0', 'ServicesResolved': False}
blueman-applet 19.22.28 DEBUG    Base:60 do_g_properties_changed: /org/bluez/hci0/dev_00_22_BB_74_14_91 {'Address': '00:22:BB:74:14:91', 'AddressType': 'public', 'Name': 'Lagoon ANC ', 'Alias': 'Lagoon ANC ', 'Class': 2360344, 'Icon': 'audio-headphones', 'Paired': False, 'Trusted': True, 'Blocked': False, 'LegacyPairing': False, 'Connected': False, 'UUIDs': ['0000110d-0000-1000-8000-00805f9b34fb', '0000110b-0000-1000-8000-00805f9b34fb', '0000110e-0000-1000-8000-00805f9b34fb', '0000110f-0000-1000-8000-00805f9b34fb', '0000111e-0000-1000-8000-00805f9b34fb', '00001108-0000-1000-8000-00805f9b34fb', '00001131-0000-1000-8000-00805f9b34fb'], 'Adapter': '/org/bluez/hci0', 'ServicesResolved': False}
blueman-applet 19.22.28 INFO     Functions:114 launch    : Gtk eventtime is 0, not using LaunchContext
blueman-applet 19.22.28 INFO     BluezAgent:56 register_agent: Register Agent
blueman-applet 19.22.28 INFO     Networking:71 set_nap   : set nap False
blueman-applet 19.22.28 INFO     AgentManager:17 on_registered: /org/bluez/obex/agent/blueman
blueman-applet 19.22.28 INFO     ShowConnected:50 enumerate_connections: Found 0 existing connections
blueman-applet 19.22.28 DEBUG    Base:60 do_g_properties_changed: /org/bluez/hci0 {'Pairable': True}
blueman-applet 19.22.28 DEBUG    DiscvManager:92 on_adapter_property_changed: prop Pairable True
blueman-applet 19.22.29 INFO     PowerManager:140 request_power_state: Requesting True
blueman-applet 19.22.29 INFO     KillSwitch:138 on_power_state_change_requested: True
blueman-applet 19.22.29 DEBUG    KillSwitch:151 on_power_state_change_requested: Using mechanism to set state: True
blueman-applet 19.22.29 INFO     PowerManager:125 check     : callbacks done
blueman-applet 19.22.29 INFO     PowerManager:96 set_adapter_state: True
blueman-applet 19.22.29 INFO     PowerManager:179 update_power_state: off False | foff False | on True | current state True | new state True
`

If you need more information, let me know. 

Thanks for your help.

Michael


