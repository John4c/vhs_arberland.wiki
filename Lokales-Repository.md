## 1. Allgemein



## 2. Unter Windows

## 3. Unter WSL

### 3.1 Einrichten einer virtuellen Entwicklungsumgebung

Empfohlenes Setup in WSL:

1. Python-Umgebung:
   - `python3.14 -m venv .venv`
   - `source .venv/bin/activate`

2. Paketinstallation mit `pip install ...`

### 3.2 Fehler-Fixes

1. **Ausführungsfehler bei gemountetem Repository**
    - Fehler: Projekt lässt sich nicht ausführen, z.B. wegen Berechtigungsfehlern, fehlenden Symlinks oder Performance-Problemen bei Dateioperationen in gemounteten Ordnern.
    - Prüfen: Überprüfe, ob das Repository in einem gemounteten Ordner liegt (z.B. `pwd` zeigt `/mnt/c/...`).
    - Lösung: Kopiere das gesamte Repository in den User-Ordner (z.B. `cp -r /mnt/c/path/to/repo ~/vhs_arberland`). Stelle sicher, dass alle Pfade in Skripten und Konfigurationen aktualisiert werden.

2. **OpenCV-Kamerafehler**
    - Fehler: `Camera index out of range ... device_list->nb_devices is 0` --> OpenCV findet keine Kamera im WSL.
    - Prüfen mit `lsusb`
    - Lösung:
      - Im Code auf den tatsächlich vorhandenen Index setzen (häufig `0`)
      - In WSL ist Webcam-Passthrough oft nicht standardmäßig verfügbar. Dafür muss unter Windows die Webcam freigegeben werden. Das kann man mit dem Tool `usbipd` machen. (Nach Installation des Tools ist ein Neustart erforderlich!) Zum einfacheren Freigeben nach der Installation kann im VS Code der WSL-Umgebung mit der Extension "thecreativedodo.usbip-connect" gearbeitet werden.

3. **Öffnen eines Fensters**
    - Fehler: Die Ausführung scheitert an einer veralteten QT-Installation
    - Lösung: Installiere xcb neu mit `sudo apt install xcb`.

4. **Installation ROCm**
    - Fehler:
      - Beim Installieren von `torch/torchvision` über `pip` wurde eine große Wheel-Datei (ca. 6 GB) aus dem PyTorch-Index geladen.
      - `pip` verwendet standardmäßig das temporäre Verzeichnis `/tmp`, das als `tmpfs` eingebunden ist und nur ~3,8 GB Platz hat.
      - Dadurch schlägt der Download mit `OSError: [Errno 28] No space left on device` fehl, obwohl auf der Root-Partition ausreichend Speicher frei ist.
    - Lösung: `pip` so starten, dass temporäre Dateien auf einem größeren Dateisystem landen:
      ```bash
      mkdir -p ~/pip-temp
      TMPDIR=~/pip-temp pip3 install --no-cache-dir torch torchvision --index-url https://download.pytorch.org/whl/rocm7.2
      ```