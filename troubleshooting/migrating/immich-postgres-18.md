---
title: Updating Immich to use Postgres 18
description: Update an Immich app that still uses Postgres 15, from HexOS or by hand.
published: true
date: 2026-12-19T12:00:00.000Z
tags: 
editor: markdown
dateCreated: 2026-06-08T15:43:47.690Z
---

# Updating Immich to use Postgres 18

Immich keeps its database in Postgres. Older Immich installations use Postgres 15, and newer versions of the TrueNAS Immich app need Postgres 18 or newer. If you try to update one of these older installations in TrueNAS, you get this error:

`[EINVAL] immich.postgres_image_selector: Input should be 'vectorchord_18_image'`

Newer versions of the app call this setting `postgres.image_selector` and also offer Postgres 19, so your message can look a little different. It still names `vectorchord_18_image`.

In most cases HexOS moves the database to Postgres 18 for you when you update Immich from HexOS. Try that first. The steps by hand further down are only for installations HexOS can't move.

## Update Immich from HexOS

> **Requirement:** Immich must be running. If a failed update stopped it, start it first: open the Immich app in HexOS and click **Start**.
{.is-success}

1) Open the Immich app in HexOS
2) Click **Update now**, then confirm with **Yes, Update now**

<details>
  <summary> Update button in HexOS </summary>

![Immich app with the Update now button](/immich-pg18-guide/21.png =500x){.align-center}
</details>

3) Wait for the update to finish. To follow it, click the bell icon at the top of HexOS and open the **Jobs** tab.

If the update fails with a notification that the Postgres image is unavailable, the image registry was probably busy. Wait a few minutes, then click **Update now** again. Nothing has changed on your server at that point.

When Immich still uses Postgres 15, HexOS does these steps before the update:

- Checks that it can move the database safely. If it can't, it stops and shows a message. Nothing has changed at that point.
- Stops Immich
- Takes a ZFS snapshot of the dataset that holds Immich's database. The snapshot name starts with `hexos-immich-pg15-`. If HexOS can't take the snapshot, it stops there and tries to start Immich again.
- Moves the database to Postgres 18
- Starts Immich on Postgres 18, then updates it

Immich is offline while the database moves. That usually takes a few minutes, and longer for a big photo library. Don't start or stop Immich during this time.

4) When the update is done, open Immich and check that your photos and albums are there

HexOS keeps the snapshot. It is your way back if something goes wrong later, so don't delete it until you have checked Immich.

> **Info:** Automatic updates don't do this move, because it takes Immich offline for a while. If you see a message asking you to click **Update** on the app, click **Update now** on Immich yourself.
{.is-info}

### If HexOS shows a message instead

| Message says | What to do |
|---|---|
| Immich uses Postgres 15 on a version too old to move | Leave Immich running and contact [HexOS support](mailto:support@hexos.com). Include the chart version and the message. |
| The pool doesn't have room | Free up space on the pool that holds Immich's database, then click **Update now** again. HexOS needs about the size of the database plus 1 GB. |
| HexOS couldn't download what it needs | Check the server's internet connection, then try again |
| HexOS couldn't take a snapshot | Check that Immich is running, and start it if it isn't. Then try again. If it happens again, or Immich doesn't start, contact support. |
| The database is being moved, so Immich can't start yet | Wait for the move to finish, then click **Update now** on the app |
| `Input should be 'vectorchord_18_image'`, or a list that includes it | In TrueNAS, check the **Version** on Immich's **Application Info** card. If it is 1.14.0 or newer, follow [Update Immich by hand](#update-immich-by-hand). |
| Any other message | Contact [HexOS support](mailto:support@hexos.com). Don't change the database by hand. |

<details>
  <summary> Message for an installation that is too old </summary>

![Immich update notice](/immich-pg18-guide/legacy-update-notice.png){.medium .framed}
</details>

## Installing Immich over an old database

When you install Immich again over its old folders, you may see this message:

`Immich was not installed. Its database folder holds an older Immich database (Postgres 15) that this version can't open.`

Your albums, favorites and accounts are in that database. Keep the folder and contact [HexOS support](mailto:support@hexos.com) for help. Don't choose **Start clean** to get past the message, because it can delete Immich's data.

HexOS shows this message only when the newest database it can read in that folder is Postgres 15. If it can't read the folder, the install goes on without the message. The update steps on this page are for an Immich app that is still installed, so they don't fix this message.

## Update Immich by hand

Use these steps only when both of these are true:

- Immich is installed, and its update fails with a message that names `vectorchord_18_image`
- The TrueNAS chart **Version** of Immich is already 1.14.0 or newer, so HexOS can't move the database

You need access to the Immich web UI.

The commands below use `immich`, the name of the app on the TrueNAS **Apps** page. If your Immich app has a different name there, use that name in every path instead.

### Log in to the TrueNAS web UI

- Log in to the TrueNAS UI
   1) Navigate to [HexOS Deck](https://deck.hexos.com)
   2) Navigate to the **settings** panel by clicking it on the left sidebar
<details>
  <summary> Settings option in sidebar </summary>
  
![1.png](/immich-pg18-guide/1.png){.align-center}
</details>

   3) Click the **TrueNAS** button
   
<details>
  <summary> TrueNAS button in settings </summary>
  
![2.png](/immich-pg18-guide/2.png){.align-center}
    </details>
    
   4) Click the new **TrueNAS** button
   
<details>
  <summary> TrueNAS launch button </summary>
  
![3.png](/immich-pg18-guide/3.png){.align-center}
</details>

   5) Log in
       - The username will be `truenas_admin`
       - The password will be what you selected when first installing HexOS
<details>
  <summary> TrueNAS login screen </summary>
  
![4.png](/immich-pg18-guide/4.png){.align-center}
</details>

### Move the database to Postgres 18

1) Navigate to the **Apps** tab
<details>
  <summary> Apps tab in sidebar </summary>
  
![5.png](/immich-pg18-guide/5.png){.align-center}
</details>

2) Click on the Immich line
<details>
  <summary> Immich app in list </summary>
  
![6.png](/immich-pg18-guide/6.png){.align-center}
    </details>
    
3) Check the Immich **version** on the **Application Info** card

> **Info:** Use **Version**, the TrueNAS chart version. **App Version** is the version of Immich itself.
{.is-info}

<details>
  <summary> Immich version on info card </summary>
  
![8.png](/immich-pg18-guide/8.png){.align-center}
</details>

- If **Version** is older than 1.13.4, leave Immich running and contact [HexOS support](mailto:support@hexos.com). Stop here.
- If **Version** is 1.13.4 or newer but older than 1.14.0, stop here and [update Immich from HexOS](#update-immich-from-hexos) instead.
- If **Version** is 1.14.0 or newer, go on to the next step.

4) Stop Immich
<details>
  <summary> Stop button for Immich </summary>

![7.png](/immich-pg18-guide/7.png){.align-center}
</details>

5) On the **Application Info** card click **Edit**. Under **Storage Configuration** > **Postgres Data Storage**, write down the **Host Path**. Then leave the page without clicking **Update**.

> **Info:** If the **Type** under **Postgres Data Storage** is **ixVolume**, there is no host path. Use `/mnt/.ix-apps/app_mounts/immich/postgres_data` instead.
{.is-info}

6) Navigate to the **System** tab and then click **Shell**
<details>
  <summary> Shell option under System tab </summary>
  
![9.png](/immich-pg18-guide/9.png){.align-center}
</details>

7) Check that no other dataset sits inside the database folder. Replace `<host_path>` with the path from step 5, without a `/` at the end, then paste the command and press enter.

```
findmnt -rn -o TARGET | grep -F '<host_path>/'
```

The command should print nothing. If it prints a line, stop here and contact [HexOS support](mailto:support@hexos.com): the snapshot in the next step would leave part of the database out.

> **Tip:** To paste things in shell you need to press `Shift + Enter`
{.is-tip}

8) Take a snapshot of the database before Postgres 18 starts. Replace `<host_path>` with the path from step 5 again, keeping the quotes, then paste the command and press enter.

```
sudo zfs snapshot "$(findmnt -n -o SOURCE --target '<host_path>')@before-postgres-18-$(date +%Y%m%d-%H%M)"
```

For example, with the host path `/mnt/pool/Applications/immich/postgres_data` the command is

```
sudo zfs snapshot "$(findmnt -n -o SOURCE --target '/mnt/pool/Applications/immich/postgres_data')@before-postgres-18-$(date +%Y%m%d-%H%M)"
```

9) You will be asked to enter your password.
     - This is the same password used to log in to TrueNAS
     - There will be no input shown on screen as a security feature
     - When you finish entering your password you can press enter
<details>
  <summary> Shell password prompt </summary>
  
![10.png](/immich-pg18-guide/10.png){.align-center}
</details>

10) Check that the snapshot exists. Paste this command and press enter:

```
sudo zfs list -t snapshot -o name | grep before-postgres-18
```

The command should print one line ending in `@before-postgres-18-` and the date and time. If it prints nothing, or step 8 showed an error, stop here and contact [HexOS support](mailto:support@hexos.com).

> **Warning:** Don't skip the snapshot. Once Postgres 18 has started, Immich can't go back to the old Postgres 15 database. The snapshot is the only way back if the move fails. Keep it until you have checked that Immich works.
{.is-warning}

11) Modify the following command to include your Immich **version** from step 3

```
sudo nano /mnt/.ix-apps/app_configs/immich/versions/<insert_your_immich_version>/ix_values.yaml
```
In this example the command would be
```
sudo nano /mnt/.ix-apps/app_configs/immich/versions/1.14.13/ix_values.yaml
```

12) Paste the command from step 11 and press enter. If you are asked for your password again, enter it.

13) Use your arrow keys to scroll down to the `postgres_upgrade_image` section
<details>
  <summary> Postgres upgrade image section </summary>
  
![11.png](/immich-pg18-guide/11.png){.align-center}
</details>

14) Change the `tag` to `1.1.11`
<details>
  <summary> Editing the image tag </summary>
  
![12.png](/immich-pg18-guide/12.png){.align-center}
</details>

15) Save the changes

     1) Press `Control + X` to exit
     
<details>
  <summary> Nano exit prompt </summary>
  
![13.png](/immich-pg18-guide/13.png){.align-center}
</details>

     2) Press `Y` to save
<details>
  <summary> Nano save confirmation </summary>
  
![14.png](/immich-pg18-guide/14.png){.align-center}
</details>

     3) Press `Enter` to save the file name
<details>
  <summary> Nano file name prompt </summary>
  
![15.png](/immich-pg18-guide/15.png){.align-center}
</details>

16) Return to the **Apps** tab
<details>
  <summary> Apps tab in sidebar </summary>
  
![5.png](/immich-pg18-guide/5.png){.align-center}
</details>

17) Click on the Immich line
<details>
  <summary> Immich app in list </summary>
  
![16.png](/immich-pg18-guide/16.png){.align-center}
</details>

18) On the **Application Info** card click **Edit**
<details>
  <summary> Edit button on info card </summary>
  
![17.png](/immich-pg18-guide/17.png){.align-center}
</details>

19) Edit the **Postgres Image (CAUTION)** line to **Postgres 18**
<details>
  <summary> Postgres image selection </summary>
  
![18.png](/immich-pg18-guide/18.png){.align-center}
</details>

20) Scroll all the way down and click the **Update** button
21) Start the Immich app
<details>
  <summary> Start button for Immich </summary>
  
![19.png](/immich-pg18-guide/19.png){.align-center}
</details>

> **Info:** Starting Immich will take longer than usual this time.
{.is-info}

22) Once Immich has the **Running** status, open the web UI and make sure Immich is functioning normally
<details>
  <summary> Immich running status </summary>
  
![20.png](/immich-pg18-guide/20.png){.align-center}
</details>
23) Update the Immich app in HexOS
<details>
  <summary> Update button in HexOS deck </summary>
  
![21.png](/immich-pg18-guide/21.png =500x){.align-center} 
</details>

## If you still can't update Immich

If you are still having trouble updating Immich please reach out to [HexOS support](mailto:support@hexos.com). If Immich doesn't start on Postgres 18, leave it stopped, keep the snapshot and tell support its name.

## Community credits 

`sunny_raven` - Created the original guide in the HexOS forums

`BruteNas` - Provided the instructions for saving files in shell

Also a big thank you to everyone that contributed on [GitHub](https://github.com/truenas/apps/issues/4628) to find a solution

> **Contribute:** to help to improve HexOS documentation [join the #Docs channel on Discord](https://discord.com/invite/DjEp3WRHKz) today! Send feedback, suggestions or contribute a guide.
{.is-contribute}
