---
title: Schedule.Studio Support
---

# Schedule.Studio Support

Schedule.Studio is a construction and project scheduling app for iPhone, iPad and Mac from Red Oak Media House. It works on your device without an account or internet connection.

## Contact us

Email **support@bluewatermarlin.com**. On a Mac, you can also choose **Help > Send Feedback…** in the app.

Please tell us:
- your device and its iOS, iPadOS or macOS version;
- the Schedule.Studio version (shown in Settings);
- what you did, what you expected, and what happened instead;
- the file type, if the problem is with an import. Please don't send files with confidential project data unless you are happy to share them.

We usually reply within two business days.

## Common questions

**How do I work on the canvas?**
The canvas shows your schedule as bars on a timeline. Scroll to move, and pinch to zoom. Tap **+** to add an activity. Tap an activity for its quick editor, or double-tap it for the full form. Touch and hold an activity to drag it to another day or row. To link two activities, open one activity's quick editor, choose **Connect** and tap the other. The full guide is in **More (…) > Schedule.Studio Help** (on a Mac, the **Help** menu).

**Do I need an account?**
No. There is no sign-in. Your schedules are stored on your device and the app does not sync them; your device backups can include them.

**Which files can I import?**
CSV, TSV, Excel (.xlsx, and you choose the sheet), XER, Schedule XML (PMXML and MSPDI) and MPX files, such as those saved by Primavera P6 or Microsoft Project. Binary Microsoft Project .mpp files are not supported; save them as XML or MPX first. On iPhone and iPad, tap the Import Schedule button on the canvas toolbar, or **More (…) > Import Schedule…**. On a Mac, choose **File > Import…**. The list of file types and what the app reads from each is under **Supported file types** in **More > Schedule.Studio Help** (on a Mac, **Help > Supported File Formats**).

**My spreadsheet uses different column names. Can I still import it?**
Often, yes. For CSV, TSV and Excel files, the app matches the columns it can and shows a **Please check** screen when something needs your decision. There you can choose what each column means, the date order, the duration unit and the project start. Rows with problems are listed, and a value that cannot be read is left out, so check that list before you continue. **Remember these columns** is on by default, so the same choices are used next time; turn it off if you do not want them saved. Saved choices are under **Settings > Import Profiles**, where you can rename or delete them.

After an import, the app may offer a list of clean-up suggestions, such as a likely trade or a missing link. Nothing changes unless you apply one.

**Why was my file rejected?**
The app checks each file before importing it. If a file is not in a supported format, is damaged, or is missing required columns or fields such as an activity ID or name, the app says so and imports nothing. Export the file again from the source program and try again. Progress, date constraints, level-of-effort tasks and calendars (any working week, holidays and extra working days) are imported. What the app cannot hold exactly is approximated or left out, and the preview lists it under **Imported with warnings**: for example, part days count as full days, and repeating calendar exceptions and WBS summaries are left out. Some files are still refused, such as one with more than one project, percent durations or resource-dependent activities in Primavera P6 XML. If that does not explain it, email us the message you see.

**Is an imported schedule saved?**
An imported schedule appears on the canvas. Save it to keep it; a saved import opens again as you left it. On a Mac, choose **File > Save** (⌘S); this also saves your block schedules. If you close a Mac plan window with unsaved changes, the app asks you to Save, Don't Save or Cancel.

**What are block schedules?**
A block schedule is a separate short schedule for one part of the work, kept beside your Main schedule. To link one to Main, open a block activity's full form and type a Main activity's ID in **CPM Prerequisite Activity ID**. When you import a file as a block schedule, you can choose the Main activity in the import preview instead.

- **Save** keeps your work as the plan's next edition. **Editions…** lists earlier ones and can restore them.
- **Block Schedules…** lists all your block schedules.
- **Publish to Main…** appears when an activity of a linked block schedule is selected. It shows which Main dates would change. **Accept** adds a finish date constraint to the linked Main activity; **Reject** changes nothing.

On iPhone and iPad these are in the **More (…)** menu; on a Mac, **Block Schedules…**, **Editions…** and **Publish to Main…** are in the **Block Schedule** menu.

**How do I draft activities from notes or a photo?**
On iPhone and iPad, choose **More (…) > Draft Activities from Notes…** or **Draft Activities from Photo…**. On a Mac, use the buttons at the bottom left of the canvas. This needs a device that supports Apple Intelligence, with it turned on; if it is not available, the app says why. The suggested activities are listed for you to check, nothing changes until you choose **Apply**, and one Undo removes them.

Suggestions can be wrong or leave work out, so compare them with your notes before you apply them. For photos, a plain typed list works best.

**What is Look-Ahead?**
**Look-Ahead…** (in the More menu; on a Mac, at the bottom left of the canvas) lists the next three working weeks of your schedule, and you can share it as a PDF or CSV file. The dates come from your schedule. With Apple Intelligence, the app may add a short summary written on your device; check it before you share it. Otherwise it shows a plain summary and says why.

**Can I turn suggestions off?**
Yes. Open **Settings > Intelligence**. Each feature has its own switch: Draft from Notes, Draft from Photo, Look-Ahead Summary and Import Clean-Up. Turn off Draft from Notes, Draft from Photo and Look-Ahead Summary to stop the on-device model. The Look-Ahead list still works, and Import Clean-Up uses rules, not the model. The same screen shows whether the on-device model can run on this device.

**Can I ask Siri about my schedule?**
Say "What's critical this week in Schedule.Studio", or use the **What's Critical This Week** action in Shortcuts. It reads the schedule open in the app and changes nothing.

**How do I mark company holidays and non-working days?**
Open **Settings… > Company Calendar** and set the work week and blackout dates. They apply to every schedule: non-working days are shaded on the canvas, and finish dates move to the next working day.

**How do I export, share or print a schedule?**
On iPhone and iPad:
- To share the canvas as a picture of your schedule, tap **More (…) > Share…** and choose **PDF** or **Image (PNG)**. The image share sheet has no Save Image option; to keep a copy, choose **Save to Files**.
- To export the schedule as a PDF, a calendar file (.ics) or a CSV spreadsheet, or to print it, use the **Share and export** button beside More.

On a Mac, use Export or Print in the File menu.

**Can I send a schedule to other scheduling programs?**
Yes. On iPhone and iPad, open **Share and export > Other Schedule Formats**; on a Mac, open **File > Export**. Then choose Schedule XML (PMXML), Schedule XML (MSPDI) or XER. The files keep each calendar's working week, holidays (including company blackout dates) and extra working days. The app writes a file only when the format can hold the schedule exactly. A schedule with date constraints (including those made by dragging a bar or by **Publish to Main**), progress or level-of-effort activities is not written, and the message says why. XER also needs a WBS on every activity, and a schedule that did not come from an XER file is not written as XER when a link joins calendars with different working days; choose Schedule XML instead. The program that opens the file calculates its own dates, so check them after you open the file. MPX and .mpp files are not written.

PDF paper size and orientation, and the default export format, are set in Settings.

**Are there keyboard shortcuts?**
Yes, on iPad with a keyboard and on Mac. See **Keyboard shortcuts** in **More > Schedule.Studio Help** (on a Mac, **Help > Keyboard Shortcuts**). On iPad, the system uses ⌘, and ⌘? itself, so open Settings and Help from the More (…) menu there.

**Will updating the app keep my plans?**
They should. Updates are designed to keep the plans stored on your device. If a plan is missing after an update, or the app shows **Saved Schedule Not on This Device**, email us before you delete or reinstall the app. To be safe, export important schedules before you update, delete the app or move to a new device.

**How do I move my schedules to another device?**
Schedules are not synced between devices. Export them (CSV, for example) and import them on the other device.

**How do I delete my data?**
On iPhone or iPad, delete the app. This removes the schedules it saved on that device. A small encryption key and workspace record can stay in the device's keychain. On their own they contain none of your schedule content and cannot open anything, and they are removed when the device is erased.
On a Mac, delete the app and also delete the folder ~/Library/Containers/RedOakMediaHouse.CombinedScheduling, which holds the saved schedules. Files you exported elsewhere stay until you delete them.

## Privacy

Schedule.Studio does not collect any data. Notes, photos and schedules used for suggestions are processed on your device. Read the full privacy policy: https://redoakmediahouse.github.io/schedule-studio-site/privacy-policy.html

## Trademarks

Primavera P6 and Oracle are trademarks of Oracle and/or its affiliates. Microsoft Project and Excel are trademarks of the Microsoft group of companies. Apple, iPhone, iPad, Mac, Siri and Apple Intelligence are trademarks of Apple Inc. All other names are the property of their owners. Schedule.Studio is an independent product of Red Oak Media House and is not affiliated with, endorsed by or sponsored by any of them. Product names appear only to describe which file formats the app can read and write.
