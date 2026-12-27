# Wi-Fi Packet Capture with Intel Wireless 7265 on Linux Mint

![License](https://img.shields.io/badge/license-MIT-blue.svg)

This repository documents a successful setup for capturing Wi-Fi packets, including EAPOL handshakes, using the Intel Wireless 7265 adapter in monitor mode on Linux Mint. The goal is to demonstrate how to use this adapter for educational Wi-Fi analysis (e.g., capturing WPA handshakes) on your own network, without any driver modifications. All tests were performed ethically on my personal network.

## Hardware and Software Setup
- **Wi-Fi Adapter**: Intel Corporation Wireless 7265 (rev 61)
  - Driver: `iwlwifi` (stock, no modifications)
  - Firmware: Version as provided by `firmware-iwlwifi` package
  - Verified via: `lspci | grep Network`
    ```
    02:00.0 Network controller: Intel Corporation Wireless 7265 (rev 61)
    ```
- **Secondary Adapter** (not used in main tests): TP-Link TL-WN722N v2/v3 (Realtek RTL8188EUS, driver `8188eu`)
- **Operating System**: Linux Mint (based on Ubuntu 24.04)
  - Kernel: 6.14.0-33-generic
  - Verified via: `uname -a`
    ```
    Linux unit8200 6.14.0-33-generic #33~24.04.1-Ubuntu SMP PREEMPT_DYNAMIC Fri Sep 19 17:02:30 UTC 2 x86_64 x86_64 x86_64 GNU/Linux
    ```
- **Driver Details**:
  - `modinfo iwlwifi | grep -i version`
    ```
    srcversion:     FB9BBE8EA461C5285F8A7B9
    vermagic:       6.14.0-33-generic SMP preempt mod_unload modversions
    ```
- **Tools Used**:
  - Aircrack-ng suite (`airmon-ng`, `airodump-ng`, `aireplay-ng`, `aircrack-ng`)
  - Wireshark
  - `tcpdump`
- **Important Note**: No custom drivers or firmware modifications were made. All functionality was achieved using the stock `iwlwifi` driver and firmware from the Linux Mint/Ubuntu repositories.

## Background
The Intel Wireless 7265 is a common Wi-Fi adapter in laptops, but Intel officially states it does not support monitor mode or packet injection due to hardware/firmware limitations. However, the Linux `iwlwifi` driver (part of the kernel) enables monitor mode and, in some cases, packet injection, making it viable for educational Wi-Fi analysis. This repo confirms that monitor mode and EAPOL packet capture work out of the box on Linux Mint with a modern kernel.

## Test Process
The following steps were used to enable monitor mode, capture EAPOL packets (WPA 4-way handshake), and verify the results. All tests were performed on my own network (`SSID: SECRET`, `BSSID: C8:3A:35:CA:75:48`) for ethical and legal reasons.

### 1. Enable Monitor Mode
- Used `airmon-ng` to put the Intel 7265 (`wlp2s0`) into monitor mode on channel 1:
  ```bash
  sudo airmon-ng start wlp2s0 1
  ```
- Output confirmed monitor mode on `wlp2s0mon`:
  ```
  phy1    wlp2s0mon    iwlwifi    Intel Corporation Wireless 7265 (rev 61)
          (mac80211 monitor mode already enabled for [phy1]wlp2s0mon on [phy1]1)
  ```
- Note: Two `avahi-daemon` processes were flagged as potential interference. Killed them with:
  ```bash
  sudo airmon-ng check kill
  ```

### 2. Test Packet Injection
- Verified packet injection capability using `aireplay-ng`:
  ```bash
  sudo aireplay-ng --test wlp2s0mon
  ```
- Output confirmed injection worked:
  ```
  18:06:36  Trying broadcast probe requests...
  18:06:36  Injection is working!
  18:06:38  Found 3 APs
  18:06:38  Trying directed probe requests...
  18:06:38  C8:3A:35:CA:75:48 - channel: 1 - 'SECRET'
  18:06:41  Ping (min/avg/max): 1.306ms/7.267ms/134.789ms Power: -40.20
  18:06:41  30/30: 100%
  ```

### 3. Capture EAPOL Packets
- Used `airodump-ng` to capture packets, targeting my AP:
  ```bash
  sudo airodump-ng --bssid C8:3A:35:CA:75:48 --channel 1 --write eapol_capture wlp2s0mon
  ```
- Triggered a client reconnection using a deauthentication attack:
  ```bash
  sudo aireplay-ng --deauth 10 -a C8:3A:35:CA:75:48 wlp2s0mon
  ```
- Output showed a successful WPA handshake capture:
  ```
  CH  1 ][ Elapsed: 24 s ][ 2025-10-26 18:21 ][ WPA handshake: C8:3A:35:CA:75:48
  BSSID              PWR RXQ  Beacons    #Data, #/s  CH   MB   ENC CIPHER  AUTH ESSID
  C8:3A:35:CA:75:48  -42 100      271     2463  261   1  130   WPA2 CCMP   PSK  SECRET
  BSSID              STATION            PWR    Rate    Lost   Frames  Notes  Probes
  C8:3A:35:CA:75:48  76:D9:78:F2:86:9F  -40   24e- 6e     4     2295  EAPOL  SECRET
  ```

### 4. Verify Handshake
- Checked the capture file with `aircrack-ng`:
  ```bash
  aircrack-ng eapol_capture-01.cap
  ```
- Output confirmed a valid WPA handshake:
  ```
  Opening eapol_capture-01.cap
  Read 25887 packets.
  #  BSSID              ESSID                     Encryption
  1  C8:3A:35:CA:75:48  SECRET                 WPA (1 handshake)
  ```
- Note: `aircrack-ng` prompted for a dictionary to crack the handshake, which wasn’t pursued here but can be tested with a wordlist like `rockyou.txt` for educational purposes.

### 5. Alternative Capture with Tcpdump
- Captured raw 802.11 packets to verify monitor mode:
  ```bash
  sudo tcpdump -i wlp2s0mon -w capture.pcap
  ```
- Output:
  ```
  tcpdump: listening on wlp2s0mon, link-type IEEE802_11_RADIO (802.11 plus radiotap header), snapshot length 262144 bytes
  ^C14369 packets captured
  14499 packets received by filter
  0 packets dropped by kernel
  ```
- The capture file can be opened in Wireshark and filtered for `eapol` to inspect the 4-way handshake packets.

## Key Findings
- The Intel 7265 supports **monitor mode** and **packet injection** on Linux Mint with the stock `iwlwifi` driver, despite Intel’s official stance that these features are unsupported.
- **EAPOL capture** (WPA 4-way handshake) was successful, enabling analysis of Wi-Fi authentication (e.g., for password strength testing on your own network).
- No driver or firmware modifications were needed—everything worked with the default `firmware-iwlwifi` package and kernel 6.14.
- Deauthentication attacks triggered handshakes reliably, though targeting specific clients (e.g., `-c 76:D9:78:F2:86:9F`) may improve efficiency.
- The setup is robust for 2.4 GHz (channel 1 tested). 5 GHz support may be less reliable and wasn’t tested here.

## Tips for Others
- **Kill Interfering Processes**: Run `sudo airmon-ng check kill` to stop daemons like `avahi-daemon` that can disrupt monitor mode.
- **Channel Matching**: Ensure your AP’s channel matches your capture (use `iw dev wlp2s0mon set channel X` if needed).
- **Wireshark Analysis**: Filter for `eapol` in Wireshark to verify the 4-way handshake (look for Messages 1–4).
- **Ethical Use**: Only test on networks you own or have explicit permission to analyze. Unauthorized packet capture or injection is illegal.
- **Alternative Adapters**: For heavy pentesting, consider USB adapters like the TP-Link TL-WN722N (Realtek RTL8188EUS), which may offer better injection reliability.

## Next Steps
This setup can be extended to:
- Analyze EAPOL packets in Wireshark for deeper protocol understanding.
- Test handshake cracking with a wordlist (e.g., `rockyou.txt`) to evaluate Wi-Fi password strength.
- Experiment with 5 GHz channels (check `iw list` for supported frequencies).
- Compare performance with other adapters (e.g., TP-Link TL-WN722N).

## Acknowledgments
- Thanks to the Linux kernel team for the `iwlwifi` driver and the Aircrack-ng team for their tools.
- Community forums (e.g., Linux Mint, Stack Overflow, Reddit) provided valuable insights into `iwlwifi` capabilities.

## Disclaimer
This project is for **educational purposes only**. Wi-Fi packet capture and injection must be performed only on networks you own or have explicit permission to test. Unauthorized use is illegal and unethical.

## License

MIT — see [LICENSE](LICENSE).
