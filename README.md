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

| Plugin | Based on(and changes) | Category |
|---|---|---|
| 1175 Compressor (Rackface GUI) | 1175 Compressor (Stillwell) | Dynamics |
| RS124 Compressor (Rackface GUI) | JClones_RS124 (JClones) — fixed 5–7 dB output peak at startup | Dynamics |
| Classic Master Limiter (Rackface GUI) | JClones_Classic_Master_Limiter (JClones) — added adjustable output ceiling | Dynamics |
| RBJ Highpass/Lowpass Filters (Rackface GUI) | RBJ Highpass/Lowpass Filters (Stillwell) | Filter |
| RBJ Highpass/Lowpass Filters 2 (Rackface GUI) | RBJ Highpass/Lowpass Filters (Stillwell) — added curve display and live analyser | Filter |
| Transient Controller (Rackface GUI) | Transient Controller (Michael Gruhn / LOSER) | Dynamics |
| Fairly Childish (Rackface GUI) | Fairly Childish Compressor/Limiter (Stillwell) — added ON/OFF switch | Dynamics |
| Fairly Childish Stereo (Rackface GUI) | Fairly Childish Stereo Compressor/Limiter (Stillwell) — added ON/OFF switch | Dynamics |
| Fairly Childish Rev2 (Rackface GUI) | Modified version of Fairly Childish (Stillwell) — added tube/transformer saturation | Dynamics |
| Fairly Childish Stereo Rev2 (Rackface GUI) | Modified version of Fairly Childish Stereo (Stillwell) — added tube/transformer saturation | Dynamics |

## Screenshots

### 1175 Compressor (Rackface GUI)

![1175 Compressor (Rackface GUI)](screenshots/1175-shot.png)

### RS124 Compressor (Rackface GUI)

![RS124 Compressor (Rackface GUI)](screenshots/rs124-shot.png)

### Classic Master Limiter (Rackface GUI)

![Classic Master Limiter (Rackface GUI)](screenshots/classic-master-limiter-shot.png)

### RBJ Highpass/Lowpass Filters (Rackface GUI)

![RBJ Highpass/Lowpass Filters (Rackface GUI)](screenshots/rbj-filter-shot.png)

### RBJ Highpass/Lowpass Filters 2 (Rackface GUI)

![RBJ Highpass/Lowpass Filters 2 (Rackface GUI)](screenshots/rbj-filter-2-shot.png)

### Transient Controller (Rackface GUI)

![Transient Controller (Rackface GUI)](screenshots/transient-controller-shot.png)

### Fairly Childish (Rackface GUI)

![Fairly Childish (Rackface GUI)](screenshots/fairly-childish-shot.png)

### Fairly Childish Stereo (Rackface GUI)

![Fairly Childish Stereo (Rackface GUI)](screenshots/fairly-childish-stereo-shot.png)

### Fairly Childish Rev2 (Rackface GUI)

![Fairly Childish Rev2 (Rackface GUI)](screenshots/fairly-childish-rev2-shot.png)

### Fairly Childish Stereo Rev2 (Rackface GUI)

![Fairly Childish Stereo Rev2 (Rackface GUI)](screenshots/fairly-childish-stereo-rev2-shot.png)

## License

Each plugin keeps the license of the original it is based on. See the header of
each file. The 1175 and the RBJ
Highpass/Lowpass Filters (1 and 2) and Fairly Childish (mono and stereo) are BSD-licensed © 2006 Thomas Scott Stillwell. The RS124 and the
Classic Master Limiter are based on JClones' JSFXClones (MIT License, https://github.com/JClones/JSFXClones). The Transient Controller is
© 2007 Michael Gruhn (LOSER), released under the GPL (https://www.gnu.org/licenses/gpl.html). The Fairly Childish Rev2 plugins
are ReaperJS-modified versions of Stillwell's code (same BSD licence, changes marked in the
source); they are not official Stillwell releases.
