In our effort to explore all of the features MAAS has to offer, we looked into the commissioning scripts that MAAS offers. These scripts run as you commission a new machine and for the most part, test different areas of the machine. For example, they have scripts that test the memory, network connectivity, drive health, CPU benchmarking, and many more. To run these, you must have a machine that is ready to be commissioned. Right before commissioning, you will see this page:

This is where you will select all of the scripts that you wish to run. Below will be a list of all of the scripts that we ran with what each script does, the results that you can expect to see from each of them, as well as how long they each took. 

#### 7z CPU Benchmarking: 42 seconds
This script downloads the required dependencies and subsequently runs the command `7z b` which is a CPU benchmarking command. This will test your CPU’s compression and decompression rate using the LZMA method. As you can see from the screenshot below, MAAS gives a great visual of the output of this test:
![Screenshot from 2023-03-03 11-58-06](https://user-images.githubusercontent.com/78443183/222967134-739e9cdb-4431-4735-a1bd-a89ed094e420.png)


#### Gateway Connectivity: 38 seconds
This test will ping the gateway of the commissioning machine by running the command `ping -c 10 -I <interface> <IP.ADDRESS>`. The results can be seen in the screenshot below:
![Screenshot from 2023-03-03 10-51-32](https://user-images.githubusercontent.com/78443183/222967117-7f54450d-ba8d-4c3e-8d19-3f375861d1ec.png)


#### Stress-ng-cpu-short: 5:00 minutes
This test runs the stress-ng utility that is used for stress testing various parts of a PC. This test is a short CPU stress test which runs the command `sudo -n stress-ng --matrix 0 --ignite-cpu --log-brief --metrics-brief --times --tz --verify --timeout 2m`
![Screenshot from 2023-03-03 11-58-57](https://user-images.githubusercontent.com/78443183/222967098-b17e9594-c41f-4604-aab7-4e6660bc650a.png)
![Screenshot from 2023-03-03 11-58-46](https://user-images.githubusercontent.com/78443183/222967106-f3f8797f-b4e7-4bc7-a97c-fd212888d062.png)


#### Smartctl-short: 1:00 minute  
This test uses the smartctl utility to run a SMART self-test on all drives in the system. This test will validate that the drives are all still healthy. The screenshot below shows some of the results but most of the result is the text below the screenshot as there was to much to grab in one screenshot:
![Screenshot from 2023-03-03 11-14-16](https://user-images.githubusercontent.com/78443183/222967033-62510944-1118-4b06-bb7a-51d9a1e14d13.png)

INFO: Verifying SMART support for the following drive: /dev/sda  
INFO: Running command: sudo -n smartctl --all /dev/sda  
INFO: SMART support is available; continuing...  
INFO: Running command: sudo -n smartctl -t short /dev/sda  
INFO: Waiting for SMART selftest short to complete...  
INFO: Verifying SMART data on /dev/sda  
INFO: Running command: sudo -n smartctl --xall /dev/sda  
SUCCESS: SMART validation has PASSED for: /dev/sda  
--------------------------------------------------------------------------------  
smartctl 7.1 2019-12-30 r5022 [x86_64-linux-5.4.0-135-generic] (local build)  
Copyright (C) 2002-19, Bruce Allen, Christian Franke, www.smartmontools.org  

=== START OF INFORMATION SECTION ===  
Model Family:     Silicon Motion based SSDs
Device Model:     CT960BX200SSD1
Serial Number:    1619F01BB11A
LU WWN Device Id: 5 00a075 1f01bb11a
Firmware Version: MU02.6
User Capacity:    960,197,124,096 bytes [960 GB]
Sector Sizes:     512 bytes logical, 4096 bytes physical
Rotation Rate:    Solid State Device
Device is:        In smartctl database [for details use: -P show]
ATA Version is:   ACS-2 (minor revision not indicated)
SATA Version is:  SATA 3.1, 6.0 Gb/s (current: 6.0 Gb/s)
Local Time is:    Fri Mar  3 16:11:00 2023 UTC
SMART support is: Available - device has SMART capability.
SMART support is: Enabled
AAM feature is:   Unavailable
APM feature is:   Unavailable
Rd look-ahead is: Enabled
Write cache is:   Enabled
DSN feature is:   Unavailable
ATA Security is:  Disabled, frozen [SEC2]
Write SCT (Get) Feature Control Command failed: scsi error badly formed scsi parameters
Wt Cache Reorder: Unknown (SCT Feature Control command failed)

=== START OF READ SMART DATA SECTION ===
SMART overall-health self-assessment test result: PASSED

General SMART Values:
Offline data collection status:  (0x03)	Offline data collection activity
					is in progress.
					Auto Offline Data Collection: Disabled.
Self-test execution status:      (   0)	The previous self-test routine completed
					without error or no self-test has ever 
					been run.
Total time to complete Offline 
data collection: 		(  167) seconds.
Offline data collection
capabilities: 			 (0x71) SMART execute Offline immediate.
					No Auto Offline data collection support.
					Suspend Offline collection upon new
					command.
					No Offline surface scan supported.
					Self-test supported.
					Conveyance Self-test supported.
					Selective Self-test supported.
SMART capabilities:            (0x0002)	Does not save SMART data before
					entering power-saving mode.
					Supports SMART auto save timer.
Error logging capability:        (0x01)	Error logging supported.
					General Purpose Logging supported.
Short self-test routine 
recommended polling time: 	 (   1) minutes.
Extended self-test routine
recommended polling time: 	 (   2) minutes.
Conveyance self-test routine
recommended polling time: 	 (   1) minutes.
SCT capabilities: 	       (0x0035)	SCT Status supported.
					SCT Feature Control supported.
					SCT Data Table supported.

SMART Attributes Data Structure revision number: 1
Vendor Specific SMART Attributes with Thresholds:
ID# ATTRIBUTE_NAME          FLAGS    VALUE WORST THRESH FAIL RAW_VALUE
  1 Raw_Read_Error_Rate     ------   100   100   000    -    0
  5 Reallocated_Sector_Ct   ------   100   100   000    -    0
  9 Power_On_Hours          ------   100   100   000    -    7535
 12 Power_Cycle_Count       ------   100   100   000    -    745
160 Uncorrectable_Error_Cnt ------   100   100   000    -    0
161 Valid_Spare_Block_Cnt   ------   100   100   000    -    113
163 Initial_Bad_Block_Count ------   100   100   000    -    1195
148 Total_SLC_Erase_Ct      ------   100   100   000    -    145625
149 Max_SLC_Erase_Ct        ------   100   100   000    -    1095
150 Min_SLC_Erase_Ct        ------   100   100   000    -    947
151 Average_SLC_Erase_Ct    ------   100   100   000    -    1070
164 Total_Erase_Count       ------   100   100   000    -    38738
165 Max_Erase_Count         ------   100   100   000    -    53
166 Min_Erase_Count         ------   100   100   000    -    3
167 Average_Erase_Count     ------   100   100   000    -    15
169 Remaining_Lifetime_Perc ------   100   100   001    -    99
181 Program_Fail_Cnt_Total  ------   100   100   000    -    0
182 Erase_Fail_Count_Total  ------   100   100   000    -    0
192 Power-Off_Retract_Count ------   100   100   000    -    32
194 Temperature_Celsius     ------   100   100   070    -    21 (29 29 25 26 0)
199 UDMA_CRC_Error_Count    ------   100   100   000    -    0
232 Available_Reservd_Space ------   100   100   000    -    100
241 Host_Writes_32MiB       ------   100   100   000    -    360387
242 Host_Reads_32MiB        ------   100   100   000    -    375551
245 TLC_Writes_32MiB        ------   100   100   000    -    457592
246 SLC_Writes_32MiB        ------   100   100   000    -    582500
247 Raid_Recoverty_Ct       ------   100   100   000    -    0
                            ||||||_ K auto-keep
                            |||||__ C event count
                            ||||___ R error rate
                            |||____ S speed/performance
                            ||_____ O updated online
                            |______ P prefailure warning

General Purpose Log Directory Version 1
SMART           Log Directory Version 1 [multi-sector log support]
Address    Access  R/W   Size  Description
0x00       GPL,SL  R/O      1  Log Directory
0x01           SL  R/O      1  Summary SMART error log
0x02           SL  R/O      1  Comprehensive SMART error log
0x03       GPL     R/O      1  Ext. Comprehensive SMART error log
0x04       GPL,SL  R/O      8  Device Statistics log
0x06           SL  R/O      1  SMART self-test log
0x07       GPL     R/O      1  Extended self-test log
0x09           SL  R/W      1  Selective self-test log
0x10       GPL     R/O      1  NCQ Command Error log
0x11       GPL     R/O      1  SATA Phy Event Counters log
0x24       GPL     R/O     88  Current Device Internal Status Data log
0x25       GPL     R/O     32  Saved Device Internal Status Data log
0x30       GPL,SL  R/O      9  IDENTIFY DEVICE data log
0x80-0x9f  GPL,SL  R/W     16  Host vendor specific log
0xe0       GPL,SL  R/W      1  SCT Command/Status
0xe1       GPL,SL  R/W      1  SCT Data Transfer

SMART Extended Comprehensive Error Log Version: 1 (1 sectors)
No Errors Logged

SMART Extended Self-test Log Version: 1 (1 sectors)
Num  Test_Description    Status                  Remaining  LifeTime(hours)  LBA_of_first_error
# 1  Short offline       Completed without error       00%      7535         -
# 2  Short offline       Self-test routine in progress 90%      7535         -
# 3  Offline             Completed without error       00%      7535         -
# 4  Offline             Completed without error       00%      7535         -
# 5  Offline             Completed without error       00%      7535         -

SMART Selective self-test log data structure revision number 1
 SPAN  MIN_LBA  MAX_LBA  CURRENT_TEST_STATUS
    1        0        0  Not_testing
    2        0        0  Not_testing
    3        0        0  Not_testing
    4        0        0  Not_testing
    5        0        0  Not_testing
    6        0    65535  Read_scanning is in progress
Selective self-test flags (0x18):
  After scanning selected spans, do NOT read-scan remainder of disk.
If Selective self-test is pending on power-up, resume after 0 minute delay.

SCT Status Version:                  3
SCT Version (vendor specific):       0 (0x0000)
Device State:                        Active (0)
Current Temperature:                     0 Celsius
Power Cycle Min/Max Temperature:     --/ 0 Celsius
Lifetime    Min/Max Temperature:     --/ 0 Celsius

SCT Temperature History Version:     2
Temperature Sampling Period:         1 minute
Temperature Logging Interval:        1 minute
Min/Max recommended Temperature:      0/100 Celsius
Min/Max Temperature Limit:            0/100 Celsius
Temperature History Size (Index):    128 (18)

Index    Estimated Time   Temperature Celsius
  19    2023-03-03 14:04     0  -
 ...    ..(126 skipped).    ..  -
  18    2023-03-03 16:11     0  -

SCT Error Recovery Control command not supported

Device Statistics (GP Log 0x04)
Page  Offset Size        Value Flags Description
0x01  =====  =               =  ===  == General Statistics (rev 2) ==
0x01  0x008  4             745  ---  Lifetime Power-On Resets
0x01  0x010  4            7535  ---  Power-on Hours
0x01  0x018  6      2143542822  ---  Logical Sectors Written
0x01  0x020  6       467257417  ---  Number of Write Commands
0x01  0x028  6      3137321980  ---  Logical Sectors Read
0x01  0x030  6       445894984  ---  Number of Read Commands
0x04  =====  =               =  ===  == General Errors Statistics (rev 1) ==
0x04  0x008  4               0  ---  Number of Reported Uncorrectable Errors
0x04  0x010  4              33  ---  Resets Between Cmd Acceptance and Completion
0x06  =====  =               =  ===  == Transport Statistics (rev 1) ==
0x06  0x008  4            2473  ---  Number of Hardware Resets
0x06  0x018  4               0  ---  Number of Interface CRC Errors
0x07  =====  =               =  ===  == Solid State Device Statistics (rev 1) ==
0x07  0x008  1               1  ---  Percentage Used Endurance Indicator
                                |||_ C monitored condition met
                                ||__ D supports DSN
                                |___ N normalized value

Pending Defects log (GP Log 0x0c) not supported

SATA Phy Event Counters (GP Log 0x11)
ID      Size     Value  Description
0x0001  2            0  Command failed due to ICRC error
0x0002  2            0  R_ERR response for data FIS
0x0003  2            0  R_ERR response for device-to-host data FIS
0x0004  2            0  R_ERR response for host-to-device data FIS
0x0005  2            0  R_ERR response for non-data FIS
0x0006  2            0  R_ERR response for device-to-host non-data FIS
0x0007  2            0  R_ERR response for host-to-device non-data FIS
0x0008  2            0  Device-to-host non-data FIS retries
0x0009  2            0  Transition from drive PhyRdy to drive PhyNRdy
0x000a  2            5  Device-to-host register FISes sent due to a COMRESET
0x000b  2            0  CRC errors within host-to-device FIS
0x000d  2            0  Non-CRC errors within host-to-device FIS
0x000f  2            0  R_ERR response for host-to-device data FIS, CRC
0x0010  2            0  R_ERR response for host-to-device data FIS, non-CRC
0x0012  2            0  R_ERR response for host-to-device non-data FIS, CRC
0x0013  2            0  R_ERR response for host-to-device non-data FIS, non-CRC`

#### NTP 
This test simply uses ntp clock set to verify NTP connectivity. 
![Screenshot from 2023-03-03 10-52-05](https://user-images.githubusercontent.com/78443183/222967010-a233154e-e635-4560-8062-19ae11758d0d.png)





#### Stress-ng-memory-short: 5:00 minutes
This test uses the same stress-ng utility that the cpu test uses. Here it runs a stress test on the memory as can be seen in the screenshot below:
![Screenshot from 2023-03-03 11-13-27](https://user-images.githubusercontent.com/78443183/222966990-0fad033f-4220-43f4-b2c1-105197191045.png)

