---
title: Connection issues
description: Server not getting an IP address, discovery problems
published: true
date: 2026-12-23T20:05:40.000Z
tags: 
editor: markdown
dateCreated: 2026-08-20T18:00:00.000Z
---

# Connection issues

## Server fails to get an IP address

Network connectivity problems after installation:

1. **Physical connection**
   - Ensure ethernet cable is properly connected and working
   - Try a different ethernet cable
   - Check that network port LEDs are active

2. **Network equipment issues**
   - Try connecting to a different network port
   - Restart your router/switch
   - Check if other devices can get IP addresses

3. **Network configuration**
   - Some networks require manual IP configuration instead of DHCP
   - Check if your network uses static IP assignments
   - Verify network subnet and DHCP range

## Red and amber ethernet port light

On most network cards, a red and amber port light, instead of solid green, usually means a degraded link. The port is connected, but at a lower speed than expected (for example 100 Mbps instead of 1 Gbps), or it cannot set up a stable link.

To check:

1. Connect a keyboard and monitor directly to the server.
2. On the console, choose option **8** to open a shell.
3. Run `dmesg | grep -i eth`. If your card uses the Intel I226-V, also run `dmesg | grep -i igc`, because `igc` is the driver for that card.
4. Look for errors about negotiation or resets. These mean the network card keeps dropping and restoring its link.

Try a different ethernet cable or a different port on your router or switch, as described above.

## Server unavailable or unreachable

If the server stopped starting after a TrueNAS update, see [Server did not come back after an update](/troubleshooting/start-after-update).

If your server shows as unavailable or unreachable, or setup keeps showing **Looking for servers...** while you can open TrueNAS, check the service that connects it to HexOS. It is called `websocat`.

> **Warning:** Repair the connection before you unclaim the server. HexOS repairs this service by itself only while the server is on your account, and you can't claim the server again until the service works.
{.is-warning}

1. In TrueNAS, click **System** > **Shell**.

   <details>
   <summary> Open Shell in TrueNAS </summary>

   ![open-shell.png](/troubleshooting/connection/open-shell.png){.medium .framed}
   </details>

2. Run `sudo cat /data/.vendor`. It should show `{"name": "HexOS"}`. This small file tells TrueNAS to connect to HexOS, and the service never starts without it. A `%` after the text is normal. If Shell asks for a password, type the one you use to sign in to TrueNAS. Nothing appears while you type.
   - If it says `No such file or directory`, create the file with the command below.
   - If it shows anything else, stop and send what it shows to [HexOS support](mailto:support@hexos.com).

   ```
   sudo bash -c 'set -C; echo "{\"name\": \"HexOS\"}" > /data/.vendor'
   ```

   <details>
   <summary> The file is there </summary>

   ![hexos-file.png](/troubleshooting/connection/hexos-file.png){.medium .framed}
   </details>

   <details>
   <summary> The file was missing and is created </summary>

   ![create-hexos-file.png](/troubleshooting/connection/create-hexos-file.png){.medium .framed}
   </details>

3. Run `sudo systemctl status websocat` and look for `active (running)`. Press the `q` key to close the status and get back to the command line.

   <details>
   <summary> The service is running </summary>

   ![service-running.png](/troubleshooting/connection/service-running.png){.medium .framed}
   </details>

4. If the service is not running, restart it with `sudo systemctl restart websocat`, then check the status again. If it still does not run, run `sudo python /usr/lib/python3/dist-packages/middlewared/scripts/vendor_service.py`, then check the status again. You can also start it with `sudo /usr/bin/start_vendor_service`.
5. If it still does not run, or it shows `active (running)` but the server is still unavailable after a few minutes, run `sudo systemctl stop websocat`, then `sudo /usr/bin/start_vendor_service` again. This also clears an old copy of the service that blocks a new start, for example when the start reports `websocat.service` as already loaded.
6. If the server is still unavailable, restart it. If that does not help, copy what the status command shows and send it to [HexOS support](mailto:support@hexos.com).

If you already unclaimed the server, open [Find your server](/getting-started/setup/CompleteSetup#find-your-server) once the service is running and claim it again. Keep your pools switched on when setup lists them.

> **Info:** HexOS uses an API key in TrueNAS named `HexOS2`. Servers set up before January 2026 can also have an older key named `HexOS`. Do not delete either key.
{.is-info}

## Why did HexOS disappear after a router or internet problem?

The server needs DNS, the service that looks up internet names, to download the HexOS app. If your router stops answering DNS requests, that download can fail, and HexOS can stay unavailable while TrueNAS still opens.

You do not need to start a repair yourself. While HexOS Cloud can still reach your server, it keeps trying to bring the app back, with longer waits between tries. After your router works again, wait at least an hour. If HexOS does not return, follow the steps above and contact [HexOS support](mailto:support@hexos.com). Do not reinstall HexOS for this.

## Why can one computer reach the server and another cannot?

If one computer can open your server, the server is running. Check the computer that cannot:

1. Connect it to the same home network as the server, not a guest network.
2. Pause any VPN on it.
3. In its browser, open your server's IP address.
4. On Windows, type `\\` and the IP address in the File Explorer address bar, for example `\\192.168.1.50`.

If the IP address works but the server's name does not, the problem is how your network looks up the name. Use the IP address. You do not need to reset the server or remove your mapped drives for this test.

## Does changing network settings rename my server?

No. Changing network settings in HexOS, such as switching to a static IP address, keeps your server's name. Versions before [October 16, 2026](/release-notes/command-deck/2026-10-16) could replace it with the TrueNAS hostname, or show a NetBIOS name error when that hostname was longer than 15 characters. Update HexOS if you see this.

To rename your server, open **Settings** > **Preferences** > **Personalization** and click the pencil beside the server's name. A name has 2 to 15 characters, starts with a letter, ends with a letter or number, and contains only letters, numbers and hyphens.

## Why does saving a gateway in TrueNAS show an error?

You may see `NetlinkError (22, Invalid argument)`. TrueNAS saves the new settings before it applies the network routes. So the error does not mean your old settings are still in place.

In TrueNAS, open **System** > **Network** and check the gateway under **Global Configuration**. Then check that HexOS and your apps still connect. If they do not, send [HexOS support](mailto:support@hexos.com) a screenshot of the error and of your network settings. Do not try other values without knowing what they do.

## Dashboard shows no pools, drives, CPU or memory

If your server is claimed and TrueNAS shows everything correctly, but the HexOS dashboard shows no pools, drives, CPU or memory information, check whether you can open the TrueNAS web interface over HTTPS.

The HexOS app in TrueNAS connects to TrueNAS over HTTPS, because HexOS requires a secure connection. If the TrueNAS web interface cannot be reached over `https` (for example, your browser shows `ERR_CONNECTION_REFUSED`), the HexOS app cannot connect.

One known cause is that the default self-signed SSL certificate in TrueNAS is missing its private key. This stops TrueNAS from listening over HTTPS.

You do not need to turn on the option to redirect to HTTPS, and you should not need to reinstall. If you cannot restore HTTPS access, [contact HexOS support](mailto:support@hexos.com).

## High CPU load or fan noise from start_vendor_service

`start_vendor_service` normally runs only once. For some users, a faulty IP change trigger restarts it again and again, which can cause high CPU load or fan noise.

1. In TrueNAS, click **System** > **Shell**.
2. Run `top` and check whether `start_vendor_service` is at the top of the list.
3. If it is, click **System** > **General** > **Save Debug** and send the saved debug file to [HexOS support](mailto:support@hexos.com). Staff can review it.

## Test network speed to your server

TrueNAS includes a tool called `iperf3` that measures the network speed between your server and another computer.

1. In TrueNAS, click **System** > **Shell**.
2. Run `iperf3 -s`. The server now waits for a test.
3. On another computer on the same network, install an `iperf3` client. Clients are available for download for Windows and macOS.
4. On that computer, run `iperf3 -c <truenas-ip>`. Replace `<truenas-ip>` with your server's IP address.

The client shows the speed it measured.

## TrueNAS does not serve HTTPS because the default certificate is missing

If the default self-signed certificate in TrueNAS has lost its private key or was removed, TrueNAS cannot serve HTTPS. You can create a new default certificate from the TrueNAS shell.

1. In TrueNAS, click **System** > **Shell**.
2. Run `midclt call certificate.setup_self_signed_cert_for_ui`. If it works, it prints `null` and creates a new certificate named `truenas_default`, or a numbered name such as `truenas_default_1`.
3. In the TrueNAS GUI settings, set **GUI SSL Certificate** to that certificate and click **Save**.
4. Accept the prompt to restart the web interface.

If no restart prompt appears, switch **GUI SSL Certificate** to the original `truenas_default` certificate and click **Save**. Then switch back to the new certificate and click **Save** again.

You may need to restart the whole server before HTTPS works again.

## Turn off IPv6 autoconfiguration

If IPv6 autoconfiguration on the TrueNAS network interface causes connection problems, you can turn it off in TrueNAS:

1. Open TrueNAS and click **System** > **Network**.
2. Under **Interfaces**, click the edit (pencil) icon on your network interface, for example `ens18`.
3. Clear the **Autoconfigure IPv6** box and click **Save**.
4. If TrueNAS asks for a default gateway, check the address shown and click **Register**. Close any error about not reaching the gateway.
5. Click **Test Changes**, then click **Save Changes**.

If TrueNAS shows a change still waiting, see [TrueNAS has network changes waiting](/troubleshooting/truenas-network-changes-waiting).

## Server discovery problems

If deck.hexos.com can't find your server:

1. **Network discovery requirements**
   - Server and browsing device must be on the same local network
   - Some corporate/guest networks block device discovery

2. **Firewall settings**
   - Check that your router/firewall isn't blocking mDNS discovery
   - Ensure ports 80, 443, and 5353 are not blocked

3. **Server status**
   - Verify the server has finished booting (wait 2-3 minutes)
   - Check server status lights/indicators
   - Try refreshing the discovery page

### First setup still cannot find your server

If you can open the TrueNAS dashboard but **Find my server** still shows no server after the checks above, [contact HexOS support](mailto:support@hexos.com). Tell us that you can reach TrueNAS and whether you have ever finished HexOS setup on this server. Support can check whether HexOS sees the installation on your account.

For a new installation where you have never finished setup, support may recommend a fresh install. You can reuse the same working HexOS installation USB without flashing it again.

> **Danger:** A fresh install erases the selected drive, including the current installation and its settings. If you have files, storage pools, apps or settings to keep, or you are unsure which drive holds HexOS, stop and ask support before continuing.
{.is-danger}

1. Plug the installation USB into the server and [boot from the USB](/getting-started/installation/InstallGuide#installation-process).
2. Follow the [installation steps](/getting-started/installation/InstallGuide#installation-menu). Choose only the drive that holds the new HexOS installation. Check its model and size before confirming erasure. If the installer offers an upgrade or a fresh install, choose the fresh install.
3. When installation succeeds, [remove the USB and restart](/getting-started/installation/InstallGuide#installation-complete). Wait for the server console to show its network address.
4. On a computer on the same network, sign in to [the Command Deck](https://deck.hexos.com) with your existing account and click **Find my server**. When the server appears, click **Claim** and [continue setup](/getting-started/setup/CompleteSetup#find-your-server). If it still does not appear, reply to support with what you see on the discovery screen.
