# Few thoughts on conformance files

## 1. Valid files

### 1.1 Basic

**Input:**
AV1 bitstream with a static Sequence Header OBU for the entire bitstream. No multiple frames per temporal unit where previous frame is delayed using show_existing_frame mechanism. No metadata OBUs. No tile list OBUs.

**val_basic.mp4:**
All basic shall requirements set, should requirements are followed. Obey all [general requirement rules](https://aomediacodec.github.io/av1-isobmff/#brands) and [align](https://aomediacodec.github.io/av1-isobmff/#av1codecconfigurationbox-semantics) Sequence Header OBU with AV1CodecConfigurationRecord. Only one frame per ISOBMFF sample. Sequence header OBU is not stored in configuration record, every sync sample includes the sequence header OBU in the beginning of the sample. obu_has_size=1 fields are always set except in the last sample. No temporal unit delimiters in samples.

### 1.2 Multiple frames per sample

**Input:**
AV1 bitstream with a static Sequence Header OBU for the entire bitstream. Multiple frames per temporal unit are present where previous frame is delayed using `show_existing_frame=1` mechanism. No metadata OBUs. No tile list OBUs.

**val_multi_frames_samples.mp4:**
All basic shall requirements set. Obey all [general requirement rules](https://aomediacodec.github.io/av1-isobmff/#brands) and [align](https://aomediacodec.github.io/av1-isobmff/#av1codecconfigurationbox-semantics) Sequence Header OBU with AV1CodecConfigurationRecord. Some samples store multiple frames in a single sample. [AV1MultiFrameSampleGroupEntry](https://aomediacodec.github.io/av1-isobmff/#av1multiframesamplegroupentry) is used to signal those samples. Everything else is aligned with `basic.mp4`.

### 1.3 Fragmented with switch frames

**Input:**
Equidistant switch frames with alternating video resolutions.

**val_fragmented_switches.mp4:**
Fragmented mp4 with switch frames on every chunk boundary. Switch frame sample group [AV1SwitchFrameSampleGroupEntry](https://aomediacodec.github.io/av1-isobmff/#av1switchframesamplegroupentry) is used to signal switch frames.

### 1.4 Metadata OBUs

**Input:**
No T.35 metadata OBUs are present in the input bitstream. Input bitstream contains the following metadata OUBs:

- METADATA_TYPE_HDR_CLL
- METADATA_TYPE_HDR_MDCV
- METADATA_TYPE_SCALABILITY

**val_metadata.mp4:**
[AV1MetadataSampleGroupEntry](https://aomediacodec.github.io/av1-isobmff/#metadatasamplegroupentry) used to signal samples carrying metadata. Samples carryting the metadata OBUs follow the correct placement of the metadata OBUs.

### 1.5 Delayed random access points

Key Frames with the `show_frame flag = 0` are called Delayed Random Access Points. Delayed Random Access Points have the additional property that if a future Key Frame Dependent Recovery Point exists, all frames following that Key Frame Dependent Recovery Point can be decoded. A Key Frame Dependent Recovery Point is a frame with `show_existing_frame = 1` that refers to a previous Delayed Random Access Points.

[AV1ForwardKeyFrameSampleGroupEntry](https://aomediacodec.github.io/av1-isobmff/#av1forwardkeyframesamplegroupentry) sample group.

> TBD: Check if libaom can generate them.

### 1.6 Multiple sample entries

**Input:**
Bitstream with multiple changing Sequence header OBUs

**val_multiSH.mp4:**
Single AV1 track with multiple sample entries where every new sequence lands in a newsample entry.
Track header information is represents all sample entries (e.g.: max rendering dimensions, etc.)

## 2. Invalid files

### 2.1 Codec config mismatch

Decoder configuration information mismatch between the Sequence Header OBU and the [AV1CodecConfigurationBox](https://aomediacodec.github.io/av1-isobmff/#av1codecconfigurationbox-section).

**Input:**
AV1 bitstream with a static Sequence Header OBU for the entire bitstream.

**inv_config.mp4:**
MP4 file with the [AV1CodecConfigurationBox](https://aomediacodec.github.io/av1-isobmff/#av1codecconfigurationbox-section) having differing values compared to the Sequence Header OBU (e.g.: mismatch in video resolution, profile, level, tier, subsampling etc.)

### 2.2 Multiple sequence headers in config record

Store 2 (multiple) sequence header OBUs in a configOBUs array of the same [AV1CodecConfigurationRecord](https://aomediacodec.github.io/av1-isobmff/#av1codecconfigurationbox-syntax).

### 2.3 Sync samples

Every RAP sample shall have a Sequence Header OBU before the first frame header OBU. However static Sequence Header OBU can also be in the sample entry. In this testcase only sample entry includes the Sequence Header OBU but not the sync samples themselves. When demultiplexing this invalid mp4 file we will have a perfectly valid AV1 bitstream.

**Input:**
AV1 bitstream with a static Sequence Header OBU for the entire bitstream

**Output inv_sync_samples.mp4:**
MP4 file with the Sequence Header OBU stored inside the AV1CodecConfigurationRecord and no Sequence Header OBUs in any of the sync samples of the track.

### 2.4 Unmatching color information

Color info between ‘colr’ box and sequence header OBU differs.
