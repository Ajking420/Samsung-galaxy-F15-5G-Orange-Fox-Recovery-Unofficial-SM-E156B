# Samsung-galaxy-F15-5G-Orange-Fox-Recovery-Unofficial-SM-E156B
Coustom Recovery For Samsung galaxy F15 5G Based on One Ui 7 --Orange Fox-- [ SM-E156B ]



# -------- Orange Fox Recovery For Samsung galaxy F15 5G -------- Unofficial -------
* stock recovery added in Twrp releases Look in Repositories 
* If you want to flash stock recovery you need to rename the file " Stock Recovery.tar = recovery.tar"
* Then flash in AP section via Odin or eros Tool



# Orange Fox Changelog

![images (1)](https://github.com/user-attachments/assets/5f140619-f8c5-4016-9536-8c8db94f964f)



V 2.0 --Stable-- 
------------------------
*  Added Fastbootd   [ Adb & Fastboot are Enabled In Recovery ]
*  Added Compatibility For GSI Roms  [ Flash GSI Useing Fastbootd ] 
*  Inbuilt Magisik 30.7 In FF Folder Or Fox Addon 
*  Terminal Fixed
*  Added Compatibility For Stock Rom


# Bugs
--------------
* Decryption
  


# Device Samsung galaxy F15 5G Based on Oue Ui 7.0 Android 15

![153144-v9-samsung-galaxy-f15-mobile-phone-hres-2](https://github.com/user-attachments/assets/3257dfe5-2ff1-46e5-9e1d-c746cca905eb)


#-----Guide---- 🔗

* ---- How To Flash ----
  
* Three Files Uploaded in Releases Tab Download Any One Of this make sure You Have A Unlocked Bootloader 

  *(1) Recovery Flashable Zip Addon Include
  --- If You Use Any Other Recovery Twrp Or Pitch black Just Download Recovery.zip File From Releases Move it To Sd Card        or Otg Or Other Mobile -- Reboot to Twrp or Other Recovery Flash The zip --

 
  *(2) Recovery.img
  --- Download Recovery.img move to sd card or otg--Reboot to twrp-- Select Install Image Locate Recovery.img Flash then        reboot to recovery 


  *(3) Recovery.tar (For 1st Time)
  --- Since You Unlock bootloader & you Have no Coustom Recovery Install For 1st Time ---

  *(a) For Pc User 
  
  *---Download Recovery.tar From Releases tab on to your Pc Download Odin3 Software and Samsung usb driver from samfw           website or Just google it -- Install Usb Driver Power Off Your Device --Conect your phone to pc via usb cable Then        Press ( Volume Up + Power) Button too Boot into Download Mode Then Press Volume Up to Continue Then Run Odin in pc
      Load Recovery.tar File in AP Section Press Start After power of your device Instantly Press ( Volume up + Power)          Button to boot in to recovery --- If it caused bootloop (Never Happened) repeat all Step and this time Download
      Patched-vbmeta.tar from releases and Rename it to vbmeta.tar and load vbmeta to userdata section in odin &                recovery.tar in AP section then Flash it.

  *(b) anathor mobile
  ---------------------
  *--- if you don't have pc then use your Friend mobile, as host  download eros apk from Google play connect your mobile         to    anathor mobile via type c to c or or if C to B with Otg open eros load recovery.tar in AP FLASH IT.

  #-----GSI Guide-----

  *--- Don't Flash Gsi Image -- system.img -- directly in system partition
  
  *--- use Fastbootd to Flash Gsi Rom ---
  *--- reboot your device into Orenge fox Recovery then tap reboot to Fastboot -- in 2nd mobile download bugjaggar app           from Google Play -- open bugjaggar connect your phone to 2nd phone via usb cable in bugjaggar goto fastboot               section       / flash ⚡ icon then run cmd  ...

   *  (1) fastboot erase system
   *  (2) fastboot flash system <space> then select gsi system.img and flash it
   *  (3) fastboot --disable-verity --disable-verification flash vbmeta <space> select patched-vbmeta.img flash it
   *  (4) fastboot -w
   *  (5) fastboot erase userdata
   *  (6) fastboot erase metadata
  
  # How to unlock 🔓 bootloader
  -----------------------------
 * --- unlock bootloader option is available only in onu ui 7 -- if you are in one ui 8 then downgrade to one ui 7
 * --- Downgrade ---
    *  download privious version firmware one ui 7 = android 15 from samfw site --but match the bit version if the same          bit   version not available for privious version firmware then -- bootloader unlocking is not officially supported        for you-- for now --but you try other Unofficial methods like bootloader downgrade -Youtube or google it-if               support.

  * --- if same bit version available for privious version firmware ui7 then --download it-- and extract file the run           odin  or eros tool load all files to thare sections and use csc file instead of home csc flash it
      when mobile boot in system connect to internet -log in Samsung account - go to setting --about device-- software ver
      -- tap on build version 7 time -- to activate developer option. then go to developer option active oem unlocking          and   usb debugging and. connect your phone to another mobile or pc then reboot -- when power off -- press                (volume  up + power) when devices on press volume up to unlock bootloader --

  # Orange Fox Recovery Unofficial By AJ Apurba @ajking420 For Galaxy F15 5G #
  
  join telegram for other stuff just search Samsung galaxy f15 5g in telegram 
