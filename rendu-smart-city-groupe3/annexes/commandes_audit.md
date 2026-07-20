# Commandes d'audit - à exécuter en lab uniquement

## Firmware Axis

```bash
mkdir -p work/firmware
binwalk -eM axis\_m1034\_5.95.bin -C work/firmware
find work/firmware -maxdepth 3 -type f | head
strings -a work/firmware/\*\* 2>/dev/null | grep -Ei "password|passwd|token|mqtt|rtsp|http|admin" | head -50
```

## Émulation / reconnaissance

```bash
sudo fat.py axis\_m1034\_5.95.bin
ip addr
nmap -sV -sC -p- <IP\_FIRMWARE\_EMULEE> -oN evidence/nmap\_axis.txt
```

## APK Android

```bash
jadx-gui InjuredAndroid.apk
apktool d InjuredAndroid.apk -o work/apk\_decoded
adb install -r InjuredAndroid.apk
adb shell pm list packages | grep injured
frida-ps -Uai | grep -i injured
```

## API / MQTT fictifs

```bash
nmap -sV -p 80,443,1883,8883 smartcity.local
mosquitto\_sub -h smartcity.local -p 1883 -t '#' -v
curl -k https://smartcity.local/api/devices/1
```

