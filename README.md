# NaNoMigDiskGo64

Amiga und C64 auf einem Tang Nano 20K, umschaltbar im Menü. Dazu ein echtes Amiga-Diskettenlaufwerk am Greaseweazle und eine Weboberfläche. Alles in einer Firmware für den Pico 2 W. Von FrankyByte.

**Version v0.2 · BETA** · [Download im Release](https://github.com/FrankyByte/NaNoMigDiskGo64/releases) · YouTube: FrankyByte · [www.franky-net.de](https://franky-net.de)

*English summary below.*

> BETA: Das Umschalten mit GO 64 lief bei mir schon mit den Testversionen auf einem Tang Nano 20K (Board 3923) mit Pico 2 W. Der Laufwerkstreiber kommt aus [NaNoMigDisk](https://github.com/FrankyByte/NaNoMigDisk) vB15. Die v0.2 mit beidem zusammen ist auf echter Hardware noch nicht getestet. Benutzung auf eigene Gefahr, und zum Schreiben erst eine Diskette nehmen, die nicht wichtig ist.

## Was es macht

Im Flash des Tang liegt der Amiga (NanoMig). Im Companion-Menü (Shift + F12) steht der Eintrag "GO 64". Wählst du ihn, lädt der Pico den C64-Core vom USB-Stick in den Tang und der C64 startet. Mit einer .bin-Datei dauerte das in den ersten Testversionen etwa 10 Sekunden, inzwischen geht es schneller.

Der Core kommt nur in den Arbeitsspeicher des FPGA, der Flash bleibt, wie er ist. Nach dem Aus- und Einschalten ist also wieder der Amiga da.

Läuft der Amiga, macht der Greaseweazle aus einem echten Laufwerk ein normales Laufwerk des NanoMig, standardmäßig DF0:. Das ist derselbe Treiber wie in NaNoMigDisk. Unter C64 ist er aus.

## Was du brauchst

- Tang Nano 20K mit NanoMig im Flash, auf der MiSTeryShield20k
- Pico 2 W als Companion
- vier Drähte vom Pico zum Tang (siehe unten)
- einen USB-Stick, FAT32, mit `c64.bin` und `Amiga.bin` im Hauptverzeichnis
- für den C64 ein 1541-DOS im Flash des Tang: `2dosa_c.bin` an 0x200000
- für das Diskettenlaufwerk einen Greaseweazle V4.1, ein Laufwerk und eine eigene 5-V-Versorgung dafür. Details stehen bei [NaNoMigDisk](https://github.com/FrankyByte/NaNoMigDisk). Ohne Greaseweazle geht der Rest trotzdem.

Die Cores sind nicht dabei. `Amiga.bin` ist die .bin für den Tang Nano 20K aus [NanoMig](https://github.com/MiSTle-Dev/NanoMig/releases), `c64.bin` die aus [C64Nano](https://github.com/MiSTle-Dev/C64Nano/releases), beide nur umbenannt. `Amiga.fs` und `c64.fs` gehen auch, sind aber rund achtmal so groß und laden viel langsamer.

Den C64-Core nicht in den Flash an 0x000000 schreiben, dort liegt der Amiga.

## Die vier Drähte

| Pico 2 W | Signal | Tang Nano 20K |
|---|---|---|
| GP12 (Pin 16) | TDI | TDI |
| GP13 (Pin 17) | TMS | TMS |
| GP14 (Pin 19) | TDO | TDO |
| GP15 (Pin 20) | TCK | TCK |

Die Lötpunkte sitzen auf der Oberseite des Tang unter dem Schriftzug "TANG NANO 20K". Von der USB-C-Seite zur HDMI-Seite: TMS, TCK, TDI, TDO.

![Lötpunkte, Bild aus FPGA-Companion](https://raw.githubusercontent.com/MiSTle-Dev/FPGA-Companion/v1.4.38/src/rp2040/jtag_tn20k.png)

Der BL616 auf dem Tang darf die JTAG-Leitungen nicht belegen. Mit dem Debugger aus FPGA-Companion v1.4.38 (meldet sich am PC als "Tang Nano 20K Debugger") geht es. Die Original-Firmware von Sipeed ("20K's FRIEND") blockiert sie laut FPGA-Companion.

## Aufspielen

| Datei | USB-Geräte hängen |
|---|---|
| `NaNoMigDiskGo64_v0.2_PICO2W.uf2` | an den USB-Buchsen der MiSTeryShield20k |
| `NaNoMigDiskGo64_v0.2_PICO2W_USB.uf2` | an einem Hub an der Micro-USB-Buchse des Pico (OTG-Adapter), auch der USB-Stick. Die Buchsen der Platine sind dann aus. |

1. Die passende .uf2 aus dem [neuesten Release](https://github.com/FrankyByte/NaNoMigDiskGo64/releases) laden.
2. Pico 2 W vom Tang abziehen, BOOTSEL gedrückt halten, per USB an den PC stecken, loslassen. Es erscheint das Laufwerk RP2350.
3. Die .uf2 auf das Laufwerk kopieren. Der Pico startet neu.
4. Mit Shift + F12 und "About" prüfen: Dort muss "NaNoMigDiskGo64 v0.2" stehen, bei der Micro-USB-Fassung mit "USB" dahinter.

Zurück geht es genauso, mit der .uf2 von [NaNoMigDisk](https://github.com/FrankyByte/NaNoMigDisk/releases) oder der normalen [FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion/releases).

## Bedienung

Shift + F12 öffnet das Companion-Menü:

- GO 64: lädt den C64 vom Stick
- GO Amiga: lädt den Amiga vom Stick. Aus- und Einschalten geht auch.
- Start: Amiga oder Start: C64 legt fest, was nach dem Einschalten läuft. Die Einstellung steht in `go64.cfg` auf der SD-Karte.
- Floppy Drive (Greaseweazle): Einstellungen für das echte Laufwerk, erklärt in der [Anleitung von NaNoMigDisk](https://github.com/FrankyByte/NaNoMigDisk/blob/main/ANLEITUNG.md)
- IP: die Adresse für die Weboberfläche

Bei "Start: C64" startet zuerst kurz der Amiga, denn der liegt im Flash. Danach lädt der Pico den C64. Drückst du vorher Esc, bleibt es beim Amiga.

Ist beim Umschalten noch etwas nicht auf der echten Diskette, schreibt der Pico das zuerst zurück. Klappt das nicht, schaltet er nicht um und zeigt "Floppy write error! Not switching."

## Weboberfläche

![Weboberfläche mit Beispielwerten](bilder/web_amiga.png)

Die Weboberfläche ist von Jens aus OWL (aus [tastatur-amiga](https://github.com/Jensausowl/tastatur-amiga)) und läuft unter Amiga und C64. Images einlegen, Dateien auf die SD-Karte laden und Reset kommen von ihm. Neu sind der Kasten "Computer" zum Umschalten und der Kasten für das echte Laufwerk, den es nur beim Amiga gibt. Sie ist deutsch oder englisch, je nach Sprache des Browsers. Ein Passwort hat sie nicht, also nur im eigenen Netz benutzen.

## Grenzen

- Nur Pico 2 W. Der Pico W hat zu wenig Speicher.
- Am Greaseweazle gehen nur normale AmigaDOS-Disketten (DD, 880 KB), keine kopiergeschützten und keine C64-Disketten.
- Während des Umschaltens startet der Pico neu, die Weboberfläche ist dann kurz weg.

## Quellcode

Der Quellcode liegt als `NaNoMigDiskGo64_v0.2_Quellcode.zip` im Release: ein Patch gegen FPGA-Companion v1.4.38, die geänderten Dateien einzeln und eine Bauanleitung (BAUEN.txt).

## Versionen

- v0.2: Greaseweazle-Treiber aus NaNoMigDisk vB15 eingebaut, Zurückschreiben vor dem Umschalten, zweite Fassung für den Micro-USB des Pico. Erste Version hier auf GitHub.
- v0.1: GO 64, GO Amiga, Start-Auswahl und Weboberfläche, noch ohne Diskettenlaufwerk (nicht veröffentlicht)

## Dank und Lizenz

- [FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion) und [NanoMig](https://github.com/MiSTle-Dev/NanoMig) von Till Harbaum und dem MiSTle-Team
- [C64Nano](https://github.com/MiSTle-Dev/C64Nano) vom MiSTle-Team
- [Greaseweazle](https://github.com/keirf/greaseweazle) von Keir Fraser
- Weboberfläche von Jens aus OWL ([tastatur-amiga](https://github.com/Jensausowl/tastatur-amiga)), Apache-2.0

NaNoMigDiskGo64 steht wie die FPGA-Companion unter der Apache-2.0-Lizenz, siehe `LICENSE`.

---

## English summary

NaNoMigDiskGo64 is a modified FPGA Companion firmware (based on v1.4.38) for the Pico 2 W on a Tang Nano 20K with the MiSTeryShield20k. The Amiga core (NanoMig) stays in the Tang's flash. The menu entry "GO 64" loads the C64 core from a USB stick into the FPGA's SRAM, "GO Amiga" goes back. After a power cycle the Amiga is back.

You need four JTAG wires from the Pico to the Tang (GP12 TDI, GP13 TMS, GP14 TDO, GP15 TCK), a FAT32 stick with `c64.bin` and `Amiga.bin` in its root directory (the renamed Tang Nano 20K .bin files from C64Nano and NanoMig, not included here) and a 1541 DOS (`2dosa_c.bin`) at 0x200000 in the Tang's flash. The BL616 must not occupy the JTAG lines. The debugger image from FPGA-Companion v1.4.38 works.

Open the menu with Shift + F12. "Start: Amiga/C64" selects the machine after power on. With C64 selected the Amiga starts first and the Pico then loads the C64. Press Esc to stay on the Amiga.

While the Amiga is running, a real floppy drive on a Greaseweazle V4.1 works as in [NaNoMigDisk](https://github.com/FrankyByte/NaNoMigDisk). Changed tracks are written back to the disk before the core is switched. If that fails, the core isn't switched. The web interface by Jens aus OWL runs with both cores and can switch them, too.

Use `..._PICO2W.uf2` for the USB ports of the shield and `..._PICO2W_USB.uf2` for a hub on the Pico's own micro USB port. Hold BOOTSEL, plug the Pico into the PC and copy the file to the RP2350 drive.

Beta: GO 64 worked on real hardware in earlier test builds. v0.2 with the floppy driver is not yet tested on real hardware. Use at your own risk. Apache-2.0.
