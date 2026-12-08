# ReaperJS

Classic REAPER JSFX effects with new, hardware-style GUIs. The audio code is kept
as in the original plugin; any fixes are listed below and in each plugin's header.

## Install with ReaPack

1. In REAPER: **Extensions → ReaPack → Import repositories…**
2. Paste this URL and click OK:

   ```
   https://github.com/rathjedrums/ReaperJS/raw/main/index.xml
   ```

3. **Extensions → ReaPack → Browse packages**, search for "Rackface", and install.

The plugins then appear in the FX browser under **JS: … (Rackface GUI)**.

## Plugins

| Plugin | Based on | Category |
|---|---|---|
| 1175 Compressor (Rackface GUI) | 1175 Compressor (Stillwell) | Dynamics |
| RS124 Compressor (Rackface GUI) | JClones_RS124 (JClones) — fixed 5–7 dB output peak at startup | Dynamics |

## Screenshots

### 1175 Compressor (Rackface GUI)

![1175 Compressor (Rackface GUI)](screenshots/1175-shot.png)

### RS124 Compressor (Rackface GUI)

![RS124 Compressor (Rackface GUI)](screenshots/rs124-shot.png)

## License

Each plugin keeps the license of the original it is based on. See the header of
each file. The 1175 is BSD-licensed © 2006 Thomas Scott Stillwell. The RS124 is
based on JClones' JSFXClones (MIT License, https://github.com/JClones/JSFXClones).
