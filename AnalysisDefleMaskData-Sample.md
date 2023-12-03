[[AnalysisDefleMaskData]] Analysis result sample.  
Decompressed and display a .DMF file compressed with zlib.
```
*This tool only targets SYSTEM_GAMEBOY (SYSTEM_SET = 0x04)
Array
(
    [FORMAT_FLAGS] => .DelekDefleMask.
    [File_Version] => 27
    [SYSTEM_SET] => 04
    [SYSTEM_TOTAL_CHANNELS] => 4
    [VISUAL_INFORMATION] => Array
        (
            [SongNameCharsCount] => 12
            [SongNameChars] => Test title 2
            [SongAuthorCharsCount] => 10
            [SongAuthorChars] => Test title
            [HighlightAInPatterns] => 3
            [HighlightBInPatterns] => 3
        )

    [MODULE_INFORMATION] => Array
        (
            [TimeBase] => 3
            [TickTime1] => 5
            [TickTime2] => 5
            [FramesMode] => 1
            [UsingCustomHZ] => 0
            [CustomHZvalue1] => 54
            [CustomHZvalue2] => 48
            [CustomHZvalue3] => 0
            [TOTAL_ROWS_PER_PATTERN] => 8
            [TOTAL_ROWS_IN_PATTERN_MATRIX] => 2
        )

    [PATTERN_MATRIX_VALUES] => Array
        (
            [SQ1] => Array
                (
                    [0] => 0000
                    [1] => 0100
                )

            [SQ2] => Array
                (
                    [0] => 0100
                    [1] => 0000
                )

            [WAV] => Array
                (
                    [0] => 0300
                    [1] => 0000
                )

            [NOI] => Array
                (
                    [0] => 0400
                    [1] => 0000
                )

        )

    [INSTRUMENTS_DATA] => Array
        (
            [0] => Array
                (
                    [InstrumentNameCharsCount] => 9
                    [InstrumentNameChars] => TestName1
                    [InstrumentMode] => 0
                    [ARPEGGIO_MACRO] => Array
                        (
                            [ENVELOPE_SIZE] => 7
                            [ENVELOPE_VALUE] => Array
                                (
                                    [0] => -2
                                    [1] => 2
                                    [2] => -12
                                    [3] => -13
                                    [4] => -11
                                    [5] => 9
                                    [6] => -14
                                )

                            [LOOP_POSITION] => -1
                            [ARPEGGIO_MACRO_MODE] => 0
                        )

                    [DUTY/NOISE_MACRO] => Array
                        (
                            [ENVELOPE_SIZE] => 9
                            [ENVELOPE_VALUE] => Array
                                (
                                    [0] => 1
                                    [1] => 2
                                    [2] => 1
                                    [3] => 1
                                    [4] => 3
                                    [5] => 2
                                    [6] => 2
                                    [7] => 2
                                    [8] => 3
                                )

                            [LOOP_POSITION] => 2
                        )

                    [WAVETABLE_MACRO] => Array
                        (
                            [ENVELOPE_SIZE] => 10
                            [ENVELOPE_VALUE] => Array
                                (
                                    [0] => 13
                                    [1] => 13
                                    [2] => 17
                                    [3] => 31
                                    [4] => 28
                                    [5] => 46
                                    [6] => 13
                                    [7] => 37
                                    [8] => 26
                                    [9] => 44
                                )

                            [LOOP_POSITION] => 1
                        )

                    [PER_SYSTEM_DATA] => Array
                        (
                            [EnvelopeVolume] => 15
                            [EnvelopeDirection] => 1
                            [EnvelopeLength] => 7
                            [SoundLength] => 61
                        )

                )

            [1] => Array
                (
                    [InstrumentNameCharsCount] => 5
                    [InstrumentNameChars] => Ins 1
                    [InstrumentMode] => 0
                    [ARPEGGIO_MACRO] => Array
                        (
                            [ENVELOPE_SIZE] => 4
                            [ENVELOPE_VALUE] => Array
                                (
                                    [0] => 0
                                    [1] => 0
                                    [2] => 0
                                    [3] => 0
                                )

                            [LOOP_POSITION] => -1
                            [ARPEGGIO_MACRO_MODE] => 0
                        )

                    [DUTY/NOISE_MACRO] => Array
                        (
                            [ENVELOPE_SIZE] => 10
                            [ENVELOPE_VALUE] => Array
                                (
                                    [0] => 1
                                    [1] => 2
                                    [2] => 0
                                    [3] => 0
                                    [4] => 0
                                    [5] => 0
                                    [6] => 0
                                    [7] => 0
                                    [8] => 0
                                    [9] => 0
                                )

                            [LOOP_POSITION] => 0
                        )

                    [WAVETABLE_MACRO] => Array
                        (
                            [ENVELOPE_SIZE] => 0
                            [ENVELOPE_VALUE] => Array
                                (
                                )

                        )

                    [PER_SYSTEM_DATA] => Array
                        (
                            [EnvelopeVolume] => 15
                            [EnvelopeDirection] => 0
                            [EnvelopeLength] => 3
                            [SoundLength] => 64
                        )

                )

        )

    [WAVETABLES_DATA] => Array
        (
            [TOTAL_WAVETABLES] => 2
            [0] => Array
                (
                    [WAVETABLE_SIZE] => 32
                    [WavetableData] => Array
                        (
                            [0] => 15
                            [1] => 15
                            [2] => 8
                            [3] => 6
                            [4] => 15
                            [5] => 15
                            [6] => 15
                            [7] => 15
                            [8] => 2
                            [9] => 15
                            [10] => 15
                            [11] => 14
                            [12] => 13
                            [13] => 11
                            [14] => 15
                            [15] => 15
                            [16] => 0
                            [17] => 0
                            [18] => 0
                            [19] => 0
                            [20] => 0
                            [21] => 0
                            [22] => 0
                            [23] => 0
                            [24] => 0
                            [25] => 1
                            [26] => 1
                            [27] => 1
                            [28] => 2
                            [29] => 6
                            [30] => 0
                            [31] => 14
                        )

                )

            [1] => Array
                (
                    [WAVETABLE_SIZE] => 32
                    [WavetableData] => Array
                        (
                            [0] => 15
                            [1] => 15
                            [2] => 15
                            [3] => 15
                            [4] => 15
                            [5] => 15
                            [6] => 15
                            [7] => 15
                            [8] => 15
                            [9] => 15
                            [10] => 15
                            [11] => 15
                            [12] => 15
                            [13] => 15
                            [14] => 15
                            [15] => 15
                            [16] => 0
                            [17] => 0
                            [18] => 0
                            [19] => 0
                            [20] => 0
                            [21] => 0
                            [22] => 0
                            [23] => 0
                            [24] => 0
                            [25] => 0
                            [26] => 0
                            [27] => 0
                            [28] => 0
                            [29] => 0
                            [30] => 0
                            [31] => 15
                        )

                )

        )

    [PATTERNS_DATA] => Array
        (
            [SQ1] => Array
                (
                    [CHANNEL_EFFECTS_COLUMNS_COUNT] => 1
                    [0] => Array
                        (
                            [PATTERN_MATRIX] => Array
                                (
                                    [0] => Array
                                        (
                                            [NoteForThisIndex] => 0100
                                            [OctaveForThisIndex] => 0100
                                            [VolumeForThisIndex] => 0100
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => 0900
                                                            [EffectValueForThisIndex] => 0400
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [1] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0100
                                            [VolumeForThisIndex] => 0200
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => 1000
                                                            [EffectValueForThisIndex] => 0400
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [2] => Array
                                        (
                                            [NoteForThisIndex] => 0300
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => 0300
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => 1100
                                                            [EffectValueForThisIndex] => 0400
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [3] => Array
                                        (
                                            [NoteForThisIndex] => 0400
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => 0400
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => 1200
                                                            [EffectValueForThisIndex] => 0400
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [4] => Array
                                        (
                                            [NoteForThisIndex] => 0500
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => 0500
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => 1300
                                                            [EffectValueForThisIndex] => 0400
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [5] => Array
                                        (
                                            [NoteForThisIndex] => 0200
                                            [OctaveForThisIndex] => 0100
                                            [VolumeForThisIndex] => 0600
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => 1400
                                                            [EffectValueForThisIndex] => 0400
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [6] => Array
                                        (
                                            [NoteForThisIndex] => 0700
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => 0700
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => 1500
                                                            [EffectValueForThisIndex] => 0400
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [7] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0100
                                            [VolumeForThisIndex] => 0800
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => 1600
                                                            [EffectValueForThisIndex] => 0400
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                )

                        )

                    [1] => Array
                        (
                            [PATTERN_MATRIX] => Array
                                (
                                    [0] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [1] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [2] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [3] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [4] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [5] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [6] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [7] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                )

                        )

                )

            [SQ2] => Array
                (
                    [CHANNEL_EFFECTS_COLUMNS_COUNT] => 1
                    [0] => Array
                        (
                            [PATTERN_MATRIX] => Array
                                (
                                    [0] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [1] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [2] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [3] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [4] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [5] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [6] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [7] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                )

                        )

                    [1] => Array
                        (
                            [PATTERN_MATRIX] => Array
                                (
                                    [0] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [1] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [2] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [3] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [4] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [5] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [6] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [7] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                )

                        )

                )

            [WAV] => Array
                (
                    [CHANNEL_EFFECTS_COLUMNS_COUNT] => 1
                    [0] => Array
                        (
                            [PATTERN_MATRIX] => Array
                                (
                                    [0] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [1] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [2] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [3] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [4] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [5] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [6] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [7] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                )

                        )

                    [1] => Array
                        (
                            [PATTERN_MATRIX] => Array
                                (
                                    [0] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [1] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [2] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [3] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [4] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [5] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [6] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [7] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                )

                        )

                )

            [NOI] => Array
                (
                    [CHANNEL_EFFECTS_COLUMNS_COUNT] => 1
                    [0] => Array
                        (
                            [PATTERN_MATRIX] => Array
                                (
                                    [0] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [1] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [2] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [3] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [4] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [5] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [6] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [7] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                )

                        )

                    [1] => Array
                        (
                            [PATTERN_MATRIX] => Array
                                (
                                    [0] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [1] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [2] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [3] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [4] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [5] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [6] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                    [7] => Array
                                        (
                                            [NoteForThisIndex] => 0000
                                            [OctaveForThisIndex] => 0000
                                            [VolumeForThisIndex] => ffff
                                            [Effect] => Array
                                                (
                                                    [0] => Array
                                                        (
                                                            [EffectCodeForThisIndex] => ffff
                                                            [EffectValueForThisIndex] => ffff
                                                        )

                                                )

                                            [InstrumentForThisIndex] => ffff
                                        )

                                )

                        )

                )

        )

)
```