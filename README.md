# ArduinoUnoQ-Demo

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target && \
xfconf-query -c xfce4-power-manager -p /xfce4-power-manager/lock-screen-suspend-hibernate -n -t bool -s false && \
xfconf-query -c xfce4-session -p /shutdown/LockScreen -n -t bool -s false && \
mkdir -p ~/.config/autostart && \
printf '%s\n' \
'[Desktop Entry]' \
'Type=Application' \
'Name=Disable Screen Blanking' \
"Exec=sh -c 'xset s off; xset s noblank; xset -dpms'" \
'X-GNOME-Autostart-enabled=true' \
> ~/.config/autostart/noblank.desktop && \
if [ "${XDG_SESSION_TYPE:-}" = "x11" ]; then
    xset s off
    xset s noblank
    xset -dpms
fi
```


```bash
sudo reboot
```

then after reboot verify:


```bash
echo "===== SYSTEM SLEEP ====="
systemctl is-enabled sleep.target suspend.target hibernate.target hybrid-sleep.target

echo "===== DISPLAY SESSION ====="
echo "${XDG_SESSION_TYPE:-unknown}"

echo "===== DISPLAY POWER ====="
xset q 2>&1 | grep -A 4 'DPMS'

echo "===== XFCE POWER SETTINGS ====="
xfconf-query -c xfce4-power-manager -lv 2>&1

echo "===== AUTOSTART ====="
ls -l ~/.config/autostart/noblank.desktop
```

should output the following:

```bash
===== SYSTEM SLEEP =====
masked
masked
masked
masked

===== DISPLAY SESSION =====
x11

===== DISPLAY POWER =====
DPMS (Energy Star):
  Standby: 0    Suspend: 0    Off: 0
  DPMS is Disabled

===== XFCE POWER SETTINGS =====
/xfce4-power-manager/lock-screen-suspend-hibernate  false

===== AUTOSTART =====
-rw-r--r-- 1 arduino arduino 173 Nov 20 13:30 /home/arduino/.config/autostart/noblank.desktop
```
