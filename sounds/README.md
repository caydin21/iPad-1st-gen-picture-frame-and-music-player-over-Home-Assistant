# Sounds for Echo announcements

Short Turkish announcements that Home Assistant plays on the Amazon Echo devices
(Alexa can't speak Turkish itself). Each file is made once with Home Assistant's
Google AI TTS (voice: Aoede, so all of them sound like the same person) and converted to the format Alexa's `<audio>` tag needs:
MP3, mono, 24 kHz, 48 kbps.

| File | Text |
| --- | --- |
| `camasirlar-hazir.mp3` | Çamaşırlar hazır, makineden çıkartabilirsin. |
| `camasirlari-asmayi-unutma.mp3` | Çamaşırları asmayı unutma. |

Played with `script.echo_play_sound` (Alexa Media Player):

```yaml
action: script.echo_play_sound
data:
  sound: camasirlar-hazir
```

Convert a new recording with:

```
ffmpeg -i in.mp3 -af loudnorm=I=-16:TP=-1.5:LRA=11 -ac 1 -ar 24000 -codec:a libmp3lame -b:a 48k -map_metadata -1 out.mp3
```
