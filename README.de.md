# LitLink — Virtuelles Audiokabel für den Mac: Lautstärke, EQ und Routing für jede App

LitLink ist ein kostenloser virtueller Audiotreiber und ein Lautstärkemixer pro App für macOS. Er leitet den Ton deines Macs und dein Mikrofon in jede App: Discord, OBS, Zoom, QuickTime oder deine DAW. Ein Schalter genügt, ohne Audio-MIDI-Setup. Pro ergänzt einen Equalizer mit bis zu 31 Bändern, Routing pro App und die Wiedergabe auf allen Geräten gleichzeitig.

**[LitLink kostenlos herunterladen](https://github.com/linguaholic/litlink-app/releases/latest)** · [Website auf Deutsch](https://litpads.app/de/litlink) · [LitLink Pro kaufen](https://litpads.app/de/litlink/kaufen) · [English README](README.md)

macOS 14 oder neuer · Apple Silicon und Intel · etwa 10,2 MB · von Apple notarisiert

> Die App selbst ist zurzeit auf Englisch. Die Namen der Schalter stehen deshalb hier so, wie du sie in LitLink siehst.

## Was ist LitLink?

LitLink fügt deinem Mac ein virtuelles Audiogerät hinzu, die **LitLink Audio Bridge**. Jede App kann es als Eingang auswählen und bekommt darüber den Ton deines Macs, dein Mikrofon oder beides. Anders als bei BlackHole und anderen virtuellen Audiokabeln musst du dafür nichts im Audio-MIDI-Setup zusammenbauen: LitLink richtet alles mit einem Schalter ein. Dazu kommt der Lautstärkemixer, den macOS nie hatte.

## LitLink Free (kostenlos, ohne Konto, ohne Zeitlimit)

- **Lautstärke pro App:** für jede App ein eigener Regler und eine Stummschaltung, in der App und in der Menüleiste.
- **System Audio Passthrough:** leitet den gesamten Ton des Macs in die LitLink Audio Bridge, während du ihn weiter hörst.
- **Mic Passthrough:** mischt dein Mikrofon dazu (USB, eingebaut, Audio-Interface oder Bluetooth-Headset wie AirPods).
- **Aufnahme:** nimmt Systemton, Mikrofon oder beides als WAV-Datei auf.
- **Menüleiste, Einrichtungshilfe und Einstellungen,** die einen Neustart überstehen.

## LitLink Pro (29 US$ einmalig oder 3,99 US$ im Monat, 7 Tage kostenlos testen)

- **Equalizer:** 3, 10 oder 31 Bänder oder parametrisch, 35 Presets, für eine App, eine Spur oder alles, was du hörst, dazu ein Limiter.
- **Lautstärke bis 400 %** für leise Apps.
- **Routing pro App:** jede App auf eine von 8 LitLink-Spuren oder direkt auf ein anderes Ausgabegerät.
- **Mehrere Ausgänge gleichzeitig:** Lautsprecher, Kopfhörer und Fernseher spielen zusammen und synchron.
- **Mix Mode und Hear yourself:** eine Mischung für Stream, Aufnahme und Anruf, und du hörst dich selbst mit sehr wenig Verzögerung.
- **Mehrspuraufnahme und Editor,** ein zweites Mikrofon oder Instrument, Audio-Unit-Effekte und eigene Spurnamen für OBS, Discord und deine DAW.

Eine Lizenz gilt für bis zu 2 Macs.

## In 5 Schritten loslegen

1. Lade den [LitLink-Installer](https://github.com/linguaholic/litlink-app/releases/latest) und öffne ihn.
2. Starte LitLink aus dem Ordner „Programme“.
3. Schalte **System Audio Passthrough** ein.
4. Wähle in Discord, OBS, Zoom oder einer anderen App **LitLink Audio Bridge** als Eingang.
5. Wenn du magst: Schalte **Mic Passthrough** ein, damit auch deine Stimme ankommt.

## Häufige Fragen

**Gibt es für den Mac einen Lautstärkemixer wie unter Windows?**
macOS hat nur eine Lautstärke für alles. LitLink ergänzt einen Lautstärkemixer kostenlos: Jede App, die Ton abspielt, bekommt einen eigenen Regler und eine Stummschaltung. Anleitung: [Lautstärke einzelner Apps am Mac regeln](https://litpads.app/de/litlink/lautstaerke-pro-app-mac).

**Ist LitLink eine Alternative zu SoundSource?**
Ja. Lautstärke pro App und Stummschalten sind in LitLink kostenlos. Pro (29 US$ einmalig) ergänzt EQ, Lautstärke bis 400 %, Audio-Unit-Effekte und einen eigenen Ausgang für jede App. SoundSource kostet 49 US$. Der EQ von LitLink wirkt auf Kopfhörern und Lautsprechern. Nimm SoundSource, wenn du fertige Korrekturprofile für genau dein Kopfhörermodell (Headphone EQ) oder Magic Boost möchtest.

**Ist LitLink eine Alternative zu BlackHole oder Loopback?**
Ja, um den Ton deines Macs und dein Mikrofon in andere Apps zu schicken (kostenlos) und einzelne Apps auf eigene Spuren oder Ausgänge (Pro). Nimm Loopback (99 US$), wenn du Geräte mit bis zu 64 Kanälen brauchst, und BlackHole, wenn du einen reinen Open-Source-Treiber ohne App möchtest. Mehr: [Virtuelles Audiokabel für den Mac](https://litpads.app/de/litlink/virtuelles-audiokabel-mac).

**Hat LitLink einen Equalizer für den Mac?**
Ja, in Pro: 3, 10 oder 31 Bänder oder parametrisch, mit 35 Presets. In der kostenlosen Version ist kein Equalizer enthalten, du kannst ihn aber 7 Tage ohne Karte testen. Mehr: [Equalizer für den Mac](https://litpads.app/de/litlink/equalizer-mac).

**Wie nehme ich den internen Ton am Mac auf?**
Schalte System Audio Passthrough ein und klick auf Record: Alles, was dein Mac abspielt, landet in einer WAV-Datei, kostenlos und ohne Zeitlimit. Anleitung: [Mac-Ton aufnehmen](https://litpads.app/de/litlink/mac-ton-aufnehmen).

**Ist LitLink sicher?**
LitLink ist mit einem Developer-ID-Zertifikat signiert und von Apple notarisiert. Der Treiber läuft als Core-Audio-Plug-in im Audiodienst von macOS, nicht als Kernel-Erweiterung.

**Wie entferne ich LitLink wieder?**
Klick in LitLink unten in der Seitenleiste auf **Uninstall Driver** und lösch danach LitLink aus dem Ordner „Programme“.

## Support

Auf Deutsch oder Englisch: [support@litpads.app](mailto:support@litpads.app)
