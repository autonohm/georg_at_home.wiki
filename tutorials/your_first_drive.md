- [00 Setup](#00-setup)
- [01 Das erste Paket](#01-das-erste-paket)
- [02 verwaltetes Starten](#02-verwaltetes-starten)
- [03 Extra Software](#03-extra-software)
- [04 Eigener Code](#04-eigener-code)
- [05 Eigene Launchfile](#05-eigene-launchfile)
- [06 Pushen auf github](#06-pushen-auf-github)
- [Commits aus altem Repo übernehmen](#commits-aus-altem-repo--bernehmen)
- [Tipps](#tipps)

---

In diesem Tutorial wird schritt für schritt das `drive` Paket gestartet

> Es wird davon ausgegangen, dass eine Linux-Umgebung (zb Ubuntu oder WSL) **mit funktionierender Docker Installation**
> verwendet wird.  
> Zudem werden diese Pakete gebraucht `sudo apt install nano make git tree`

## 00 Setup

Zunächst holen wir uns das Repo:
> `cd` gerne zuvor in einen beliebigen Ordner, je nach deiner Organisationsweise.

```
git clone https://github.com/autonohm/georg_at_home.git
cd georg_at_home
```

(optional) Dann richten wir autocomplete für das `projectctl.bash` Skript ein.

```
./projectctl.bash install_completion
source ~/.bashrc
```

Als letztes builden wir das base Image für alle Container.  
Dieses Image baut auf das offizielle ROS Image auf, und enthält häufig gebrauchte Software für alle unserer Pakete.

```
./projectctl.bash build_base_image
```

## 01 Nur drive Paket verwenden

Nun sagen wir der `./projectctl.bash` alle anderen Pakete zu ignorieren.

Zunächst alle Pakete auflisten

```
./projectctl.bash check_pkgs
```  

<img width="634" height="36" alt="image" src="https://github.com/user-attachments/assets/11c7987c-e8d3-4d46-9e2e-bda92d0032d4" />

Alle von diesen Paketen, bis auf `drive` wollen wir ignorieren, also konfigurieren wir die `./projectctl.bash`:

```
nano projectctl.bash
```

Jetzt in `SKIP_PACKAGES=( )` alle Pakete eintragen, bei mir schaut das dann wie folgt aus:  
<img width="451" height="71" alt="image" src="https://github.com/user-attachments/assets/1a23ea98-18ef-4e71-b3d2-e51cdfb7ebbc" />  
wird zu  
<img width="451" height="71" alt="image" src="https://github.com/user-attachments/assets/20cda672-d6d3-4828-9a80-767127523350" />

Speichern, und danach zur überprüfung nochmal:

```
./projectctl.bash check_pkgs
```  

Diesmal sollte es so ausschauen. Schau ob alle anderen Pakete geskippt werden.  
<img width="624" height="121" alt="image" src="https://github.com/user-attachments/assets/8cbb3f3f-40f9-46f3-9347-764e8567a4af" />

# 02 Container bauen und starten

Um das Image für den Container zu bauen:

```
./projectctl.bash build
```

Um den container zu starten:

```
./projectctl.bash up
```

<br>

(Für später) Um den container zu stoppen:

```
./projectctl.bash down
```

Um den container zu restarten danach nochmal den `up` command machen.

# 03 Probleme Debuggen

Um die Logs anzuzeigen:

```
./projectctl.bash logs drive
```

| Problem                                         | Nachricht                                                                                                       | Lösung                                                                   |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Nutzer hat keine Docker Permission              | (nicht im container log)<br>`docker: Got permission denied while trying to connect to the Docker daemon...`     | `sudo usermod -aG docker $USER`;<br>`newgrp docker` oder rebooten        |
| EduArt base Netzwerkfehler (zb verbindungs-lag) | `terminate called after throwing an instance of 'eduart::robot::HardwareError'`<br>`what():  Request Timeout!.` | Bist du im Roboter WLAN?<br>Teste die Verbindung mit `ping 192.168.2.20` |
| Joystick nicht gefunden                         | `[georg.joy_node]: Couldn't open joystick /dev/georg_controller. Will retry every second.`                      | Joystick nicht eingesteckt oder nicht mit udev eingerichtet.<br>Ohne udev provisorisch mit `sudo ln -sf /dev/input/jsX /dev/georg_controller` einrichten (X ist ne Zahl) |
