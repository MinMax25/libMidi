# libMidi

**English** | [日本語](README.ja.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/MinMax25/libMidi/blob/master/LICENSE.txt)
[![.NET](https://img.shields.io/badge/.NET-10.0-blueviolet)](https://dotnet.microsoft.com/)

A .NET library for reading, analyzing, editing, converting, and saving Standard MIDI Files (SMF).

libMidi 2.1.0 targets `net10.0` without an OS-specific suffix. Version 2.0.0 targets `net10.0-windows7.0`.

## Features

- Reading and writing SMF Format 0 and Format 1
- Conversion between Format 0 and Format 1
- Track splitting by channel, instrument, or multitimbral track
- Message models for channel messages, meta events, and system exclusive (SysEx) messages
- Analysis of tempo maps, time signatures, channels in use, instrument standards (GM / GM2 / GS / XG), and drum channels
- Adding, deleting, and filtering events
- Analysis of Yamaha XF information headers, karaoke, and style information
- Exporting XF karaoke lyrics as SRT or text

## Requirements

- .NET 10 SDK for building and .NET 10 Runtime for execution.
- Library compatibility CI targets Windows, Linux, and macOS on x64 and Arm64. Supported operating systems for consuming applications depend on their own requirements.

## Build

```console
dotnet build libMidi.sln
```

To use the library from another project, add a project reference to `libMidi.csproj`.

```console
dotnet add <consuming-project> reference <path-to-libMidi.csproj>
```

## Basic usage

### Load a MIDI file

```csharp
using libMidi.Messages;
using libMidi.SMF;

MidiData midi = SMFLoader.Load("input.mid");

Console.WriteLine(midi.Format);
Console.WriteLine($"Tracks: {midi.NumberOfTrack}");
Console.WriteLine($"Division: {midi.Division}");

foreach (MidiEvent<NoteOn> note in midi.GetAllEvents<NoteOn>())
{
    Console.WriteLine($"tick={note.AbsoluteTick}, ch={note.Channel}, note={note.Message.Pitch}");
}
```

### Convert and save

```csharp
using libMidi.SMF;
using libMidi.SMF.enums;

MidiData source = SMFLoader.Load("input.mid");
var converted = new MidiData();

SMFConverter.Convert(ConvertType.Format0, source, converted);

converted.FilePath = "output.mid";
SMFConverter.SaveMidiData(converted, SMFEncode.UTF8, filter: false);
```

`ConvertType` supports the following values:

- `Format0`: Merge all tracks into Format 0
- `Format1`: Split Format 0 into tracks by channel (copy Format 1)
- `Instrument`: Split tracks by instrument
- `MultiTimber`: Split tracks containing multiple channels by channel

`SaveMidiData` writes to `MidiData.FilePath`. Enabled filters are applied by default; specify `filter: false` to preserve all events. Text event output encoding can be selected from `SMFEncode.UTF8` and `SMFEncode.SJIS`.

### Settings and instrument definitions

Version 2.1.0 supports reading and writing CP932 without requiring the consuming application to register a code page provider.

The default settings root is the application base directory. To use another writable directory, set `ConverterSetting.Root` before loading MIDI or accessing `SMFConverter.Def` or `InstMap.Map`.

- Settings are saved to `Config/Config.json` under Root.
- Place instrument definitions `GM.json`, `GS.json`, and `XG.json` under `Config/Instrument/` in Root. An alternative instrument definition directory can be specified with `InstMap.Initialize(path)`.

## Save compatibility in 2.1.0

- In split MIDI filenames, the characters `/\<>:"|?*` and control characters below U+0020 in track names are replaced with underscores. Replacement applies only to filenames; MIDI track names are preserved.
- Structural line breaks in SRT generated from XF use CRLF regardless of the operating system.

## Known limitations

- Some System Common and System Real Time message handling remains unimplemented.
- Some message `Length` values and reinitialization of `InstMap` have known limitations. Configure the instrument definition root at startup.
- Pass a single filename as the explicit filename for `SaveSetMidiData`. Handling of absolute paths or names containing separators is not yet defined.

## License

[MIT License](https://github.com/MinMax25/libMidi/blob/master/LICENSE.txt)
