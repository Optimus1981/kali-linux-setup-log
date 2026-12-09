# Kali Linux (Xfce) - Setup & Troubleshooting Log

Persoonlijk logboek met geteste oplossingen voor hardware- en desktopproblemen op **Kali Linux (rolling, Xfce)**.

---

## 1. Flameshot: Screenshot portal timed out after 30 seconds
* **Foutmelding:** `flameshot: error: Screenshot portal timed out after 30 seconds` / `Kan scherm niet vastleggen`.
* **Oorzaak:** `xdg-desktop-portal-gtk` biedt op nieuwere Xfce-versies geen screenshot-ondersteuning meer via D-Bus.
* **Oplossing:**
  ```bash
  sudo apt update && sudo apt install -y xdg-desktop-portal-xapp
  systemctl --user restart xdg-desktop-portal
  ```
* **Bureaublad-snelkoppeling toevoegen:**
  ```bash
  cp /usr/share/applications/org.flameshot.Flameshot.desktop ~/Bureaublad/
  chmod +x ~/Bureaublad/org.flameshot.Flameshot.desktop
  ```

---

## 2. Bluetooth 6.0 (Realtek RTL8761BU): `command 0x2005 tx timeout (-110)`
* **Symptoom:** De Bluetooth-dongle reset continu (`Resetting usb device`, springt van `hci0` naar `hci1`/`hci2`).
* **Oorzaak:** USB-autosuspend schakelt de Realtek-chip tussentijds uit.
* **Oplossing:**
  ```bash
  echo "options btusb enable_autosuspend=n" | sudo tee /etc/modprobe.d/btusb-no-autosuspend.conf
  sudo modprobe -r btusb && sudo modprobe btusb
  ```

---

## 3. Blueman: `NetworkSetupError: Failed to add ip address 10.116.93.1`
* **Symptoom:** Foutmelding bij het opstarten of koppelen door Bluetooth-tethering (NAP/PAN).
* **Oplossing (in `zsh`):**
  ```zsh
  sudo apt install -y iptables bridge-utils net-tools dnsmasq-base
  gsettings set org.blueman.plugins.networking nap-enable false
  gsettings set org.blueman.general plugin-list '["!Network"]'
  ```

---

## 4. Windows-programma's onder Wine (Ashampoo Snap 365)
* **Bevinding:** Schermafbeelding- en opnametools die diepe Windows DirectX/Desktop Duplication-hooks gebruiken crashen onder Wine met een `page fault` en laten een verduisterd scherm achter.
* **Herstel & alternatief:** Sluit een vastgelopen Wine-overlay met `wineserver -k` en gebruik natieve Linux-tools zoals **Flameshot** of **OBS Studio**.
