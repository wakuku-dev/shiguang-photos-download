# Shiguang Photos User Guide

Shiguang Photos (拾光相册) is a photo and video manager for Windows that works much like Photos on iPhone. Browse photos and videos by date, see where they were taken on a map, and import from an iPhone over a cable.

- Publisher: Wakuku
- Requires: Windows 10 or Windows 11, 64-bit
- 中文：[使用说明](使用说明.md)

![Library](img/library-en.png)

## 1. Install

1. Download `ShiguangPhotos-Setup-<version>.zip`.
2. Right-click the zip file and choose **Extract All**. Do not run the installer from inside the zip.
3. Double-click the extracted `ShiguangPhotos-Setup-<version>.exe`.
4. If "Windows protected your PC" appears, choose **More info**, then **Run anyway**. The installer is not digitally signed yet, so Windows shows "Unknown publisher". Only use an installer you got from the publisher.
5. Choose the setup language and location, then follow the steps. By default it installs for the current user only and needs no administrator rights.

**Update:** run the new installer over the old version. Favorites, albums, and the dates and places you set are kept.

**Uninstall:** open **Settings > Apps > Installed apps**, find **拾光相册** and choose **Uninstall**. Your photos are not deleted. The library records stay in `%APPDATA%\拾光相册`. Delete that folder yourself if you no longer need it.

## 2. Get started

1. Open the app (**拾光相册** in the Start menu). Choose **+** next to **Folders** and pick the folders that hold your photos. You can add several, including folders on an external drive.
2. The app reads the photos and makes thumbnails in the background. A large collection takes a while, and you can use the app in the meantime.
3. Switch between **中文** and **English** at the bottom left.

Photos stay in their original folders. The app never moves, changes or uploads them.

## 3. Browse and organize

| To do this | Do this |
|---|---|
| View by year or month | Choose **Years**, **Months** or **All** above the library |
| Resize thumbnails | Drag the slider at the top, or hold Ctrl and scroll |
| Search | Type a place, date, camera or file name at the top right, such as "Singapore" or "October 2026" |
| Open a photo | Click it. Use the left and right arrow keys to move, and Esc to close |
| See photo details | Press I while a photo is open |
| Add to Favorites | Press F while a photo is open |
| Select several | Click the circle on a thumbnail, then Shift-click another to select the range. Ctrl+A selects all |
| Make an album | Select photos, then choose **Add to Album** |
| Delete | Select and press Delete. Photos go to **Recently Deleted** first and can be restored |
| See only screenshots | Choose **Screenshots**. If one is sorted wrongly, right-click it and choose **Not a Screenshot** or **Mark as Screenshot** |
| Clean up duplicates | Open **Duplicates**, choose which file to keep, tick groups or **Select all**, then choose **Delete Selected Copies** |
| Clean up iPhone 16:9 pairs | Shooting in 16:9 leaves two files: the name with `IMG_E` is the 16:9 version, the other is the 4:3 original. Open **Duplicates**, choose **iPhone 16:9 and Original**, pick which kind to keep, then **Select all** and delete. Without the 4:3 original, the cropped-away parts are gone |

Photos in **Recently Deleted** are still in their original folders. A file moves to the Windows Recycle Bin only after you delete the original there and confirm.

## 4. Map

![Map](img/map-en.png)

- Choose **Map** to see photos where they were taken. Zoom in for more detail, and click a photo to open it.
- Choose **Places** to browse by city.
- **Map Settings** lets you change the map or use an offline one. With an online map, the map provider can see the area you view, but photos are never uploaded.
- When you search for a place, the text you type is sent to OpenStreetMap. With the offline map, nothing is sent and you can search for cities only.

## 5. Import from iPhone

![Import from Phone](img/import-en.png)

1. Connect the iPhone to the PC with a cable and unlock it.
2. When the iPhone asks **Trust This Computer?**, tap **Trust**.
3. Choose **Import from Phone** at the top left and wait while the photos are read.
4. Select the months to import, check the save location, and choose **Import**.

Photos already in the library are skipped. Photos on the phone are only read, never changed or deleted. Keep the phone unlocked and connected during the import.

We suggest setting **Settings > Apps > Photos > Transfer to Mac or PC** to **Keep Originals** on the iPhone.

**If the newest photos are missing**
1. Keep the iPhone unlocked and choose **Read Again**.
2. If they are still missing, unplug the cable, restart the iPhone and connect it again.
3. Check whether **Optimize iPhone Storage** is on in **Settings > Apps > Photos**. If it is, originals may be only in iCloud and cannot be read over a cable.

You can also try an Android phone: after connecting, choose **File transfer** in the USB notification.

## 6. Fill in missing dates and places

Photos saved from WeChat and WhatsApp have usually lost their date and place. They are listed under **Missing Info**, and each one is marked with what it lacks. Screenshots never have a location, so they are not counted and have their own **Screenshots** filter.

- **Match Originals:** if the library has the original of the same photo, the date and place can be taken from it.
- **Suggest Places:** suggests a place from photos you took within 3 hours. Nothing is saved until you confirm.
- **Location:** select photos, choose **Location**, type the name of a hotel, sight or city, choose **Search**, pick a result, then save. You can also click the map or paste coordinates. If nothing is found, add the city or try the local name.
- **Adjust Date:** select photos and choose **Adjust Date**.
- **Date Is Correct:** if the date shown is right, choose this and the photo no longer counts as missing a date.

These changes are kept in the library and are not written to the original files.

## 7. Questions

**Do I lose photos when I unplug an external drive?** No. Favorites and albums come back when you reconnect it.

**Does it open HEIC and RAW?** Yes, with no extra codecs. It supports HEIC, JPG, PNG, WebP, TIFF and other photos, RAW from common cameras, and MOV, MP4, AVI, MKV and other videos.

**What if something goes wrong?** Send the publisher a screenshot and `%APPDATA%\拾光相册\library\log.txt`. The log may contain file and folder names, so you may want to look through it first.

## Copyright and licenses

Copyright © 2026-2027 Wakuku. Third-party components and map data are listed in `THIRD-PARTY.md` and in the app under **About > Third-Party Licenses**.
