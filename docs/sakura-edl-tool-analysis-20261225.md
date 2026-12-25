# Attached `sakura.exe` and `preloader_k6989v1_64.bin` — static RE note

Date: 2026-12-25 JST. Scope: read-only reverse engineering of the two owner
attachments. **Neither file was executed. No network request was sent to the
tool's servers, and no device write/flash/reboot was performed.**

## Identity and bottom line

| Item | Findings |
|---|---|
| `sakura.exe` | 43,750,400 bytes, SHA-256 `b477ee6fe1066315eda7e4d386ca132cb992d5b61cbdcb635a622cd4e12b5195` (matches attachment hash) |
| `preloader_k6989v1_64.bin` | 881,812 bytes, SHA-256 `aae657c343c8ccc28d23b65dafa0b42f178e2a7a588e4ac7db03d69382ca65cf` (matches attachment hash) |
| Tool identity | `sakura` / PE version `1.8.452.0`, .NET Framework 4.8 VB.NET, PE32 x86, currently **unsigned**; version comments contain `AdaniChell Multi Tool` and trademark `RAMDANI` |
| Protection/packaging | .NET Reactor 6.x (control-flow/anti-tamper/anti-ILDASM), Costura.Fody, Newtonsoft.Json; 3 PE sections, one CLR metadata root, many embedded dependencies. `requireAdministrator` manifest |
| What it is | **Not an EDL-only flasher.** A multi-platform phone service tool with MTK BROM/preloader/DA, Qualcomm EDL Sahara/Firehose, Samsung Odin, Spreadtrum/Unisoc, HiSilicon config, Fastboot etc. It also contains vendor-auth/SLA bypass features |
| Exact model list | **Server-side, not a flat embedded list.** `Server.LoadModel(protocol)` fetches per-brand JSON over HTTP; there are EDL/MTK/SPD model caches. Exact retail model names cannot be established offline from this exe alone |
| Preloader target | Actual implementation messages point to **MTK MT6989 (Dimensity 9300 family)**; filename board ID `k6989v1_64` is a common board name for multiple MT6989 devices. It is **not** a Qualcomm/SM8975 image for OnePlus16 unit2 |
| Relation between files | Preloader is **not embedded** in any Sakura resource and no 40/56/64/256-byte prefix occurs in the exe. They are separate files from the same package request; Sakura does bundle separate MT6989 DA payloads |

## `sakura.exe` details

### PE / .NET provenance

- PE `TimeDateStamp` is unreliable (future-looking/protector-manipulated);
  no Authenticode signature. PE resource version:
  FileDescription/ProductName `sakura`, FileVersion/ProductVersion
  `1.8.452.0`, InternalName/OriginalFilename `sakura.exe`, comments
  `AdaniChell Multi Tool`, trademark `RAMDANI`.
- `mscoree!_CorExeMain` is the only import; CLR metadata is present
  (v4.0.30319), metadata root RVA `0x446358`, size `0x126af4`.
  ILSpy 8.2 lists **662 classes**, including many unobfuscated `sakura.*`
  classes. .NET Reactor has obfuscated some method control flow, but class and
  property names remain readable enough for static analysis.
- Managed resources (74 entries) include Costura dependency bundles and:
  `sakura.payload.da_xml_arm64_6989.bin`,
  `..._6989_vivo.bin`, `..._6989_v2.bin`, `..._6991.bin`,
  `..._6897.bin`, `..._6878.bin`, `..._6985.bin`, `..._6983.bin`,
  `..._9500.bin`, `sakura.mt6993-v46-allinone-signature.bin`,
  `sakura.payload.vivo_sla_6989_41a0.bin`, `hakujoudai_enc.bin`,
  `heapbait_arm_enc.bin`, `heapbait_arm64_enc.bin`, `sakura.misc.bin`,
  `sakura.ui.zip`, `sakura.update.exe`, and TCL Gotu2 JSON/key-looking
  resources. The last group is not reproduced here; it appears to contain
  auth endpoints and private-key material.
- `sakura.misc.bin` is a 512KiB `boot-recovery`/`recovery`/`--fastboot`
  buffer, not a model list. The UI ZIP contains i18n dictionaries and
  generic images (FRP/userdata/UFS etc.).

### Functions and target platforms

Readable classes show modules for:

- **MediaTek**: BROM/preloader commands, DA upload, XML/DA2, XFlash binary
  protocol, partition read/write, SLA/auth, exploits/configurator flags
  `Espresso`, `Px90`, `Carbonara`, `HeapBait`, `AllinoneSignature`,
  `OplusAuth` local/server signing, `hakujoudai`, TCL Gotu2, Vivo SLA.
  `MTKConfig` also contains `DaPrepatched`, `LocalDA`, `LocalEMI`,
  `ProbeDaCommands`, `Repartition`, `FormatALL`, etc.
- **Qualcomm**: Sahara definitions, Firehose upload/flashing, Qualcomm XML,
  GPT/partition helpers, `OneplusAuth` / OPPO-related handling, EDL/QCN/IMEI.
- **Other**: Samsung Odin (Tar/Odin types), Spreadtrum/Unisoc FDL/Diag
  config types, HiSilicon `HisiConfig`, Fastboot/ADB utilities.
- **Cloud/service features**: `SakuraV2Client`, `SakuraV2Guard`,
  `SakuraV2Heartbeat`, `SakuraV2MachineId`, `SakuraV2Register`,
  `LogUploader`, `UpdateChecker`, `Server` model downloads. The exe is
  network-enabled and includes an embedded `sakura.update.exe`.

UI dictionary (`sakura.ui.zip`) includes explicit strings for OnePlus auth
(`failed to get device_timestamp`), OPPO Allowance V2 patch, Vivo/Infinix
remote SLA patches, TCL BROM auth, Xiaomi EDL authentication, Huawei/Samsung
ID, Samsung Odin and Unisoc Diag. These are feature/auth clues, not proof of
support for every model of those brands.

### Supported chip families observed in bundled payload names / strings

- MTK DA payload resource names: **MT6989** (also vivo/v2 variants),
  **MT6991**, **MT6897**, **MT6878**, **MT6985**, **MT6983**, **MT9500**;
  also `mt6993-v46-allinone-signature.bin`.
- Readable code/UI also mentions: MT6983, MT6989, MT6897_PROBE, MT6991_O,
  MT6991, MT6985_V1/V2, MT6878, MT6881, MT6899_8450, MT6899, MT6899_V2,
  MT6858, MT6993_1, MT6993_V25/V4.7. Some UI strings themselves say
  MT6993 LoadAddr was not built and refuse EXT upload, and mention MT6878
  DA non-response, so presence is not equal to fully working support.
- Qualcomm module/classes exist; exact Qualcomm retail models depend on
  server `ModelConfigEDL` and loaders. No blanket claim that all Qualcomm EDL
  devices are supported.

### The model-list question

The app does not contain a plain per-device support table for this build.
`Server.TryLoadModels<T>` calls `LoadModel(protocol)` and deserializes a
`Dictionary<string, List<T>>`; `LoadAllModel` fills EDL, MTK and SPD caches.
The JSON properties are:

- EDL: `Model`, `SOS`, `ProjId`, `Serial`, `Operation[]`
- MTK: `Model`, `Customda`, `Danofarse`, `AuthFile`, `DaFile`, `Prepatched`,
  `NoExploit`, `Espresso`, `Px90`, `Carbonara`, `HeapBait`, `OplusMisc`
- SPD: `Model`, `SOC`

Thus the exact retail model list is fetched dynamically by protocol and
brand; `LoadMTKBrands`, `LoadEDLBrands`, `LoadSPDBrands` read names from that
server response. We did not call the server. Unreadable/encrypted resources
could still contain other data, but no static per-model list was recovered.
The public `MultiFlash Tool`/`SakuraEDL` repositories share the general
platform/name lineage, but their old README chip table should not be used
as the definitive list for this heavily extended, version 1.8.452.0 build.

## `preloader_k6989v1_64.bin` details

### Container and GFH fields

- Start magic: `MMM\x01`; **bare GFH** (not UFS_BOOT/EMMC_BOOT-wrapped).
  The first GFH chain has size/type entries:
  `0x00 FILE_INFO (type 0) size 0x38`,
  `0x38 size 0x0c type 1`, `0x44 size 0x64 type 7`,
  `0xa8 size 0x14 type 2`, `0xbc size 0x30 type 8`,
  `0xec size 0x10 type 0x60`, then content at `0xfc/0x100`.
- GFH_FILE_INFO decoded with the MediaTek GFH layout:
  `file_version=1`, `file_type=0x0101`, `flash_dev=5`, `sig_type=5`,
  `load_addr=0x02000f00`, `file_len=881812`,
  `max_size=0x100000`, `content_offset=0x100`, `sig_len=1644`,
  `jump_offset=0x100`, `attr=0xc2600001`.
  `file_end == actual file size == 881812` exactly.
- At `0x288` the `AND_ROMINFO_v` block contains `MT6752` as its platform
  text. This is inconsistent with filename and code below; it may be a
  legacy template field, but it is a real discrepancy and should be resolved
  against an official stock preloader before any use.
- At `0x9aa62` and throughout the code are MT6989 implementation strings:
  41 matches of `MT6989` (mostly `platform/mt6989/src/...` source paths),
  `MT6989W_ECID:%X %X %X %X`, `platform/mt6989/src/core/download.c`, etc.
  No OPPO/OnePlus/Xiaomi/realme OEM strings were found. `vivo_select_charging_current_limit`
  is a legacy MediaTek driver string, not proof of a specific OEM.

### Signature verification

- Signature region starts at `0xd6e28 = file_len - sig_len`.
  `num_blocks=2`; Block1 at `0xd6e2c` magic `0xe291f358`, size 1324;
  Block2 at `0xd7358` magic `0xe291f358`, size 316. End equals file end.
- Both inner RSA-2048 moduli (block1 root and block2 image) have SHA-256
  `89bb751b467d0bfcbd4cff1c773bf23ebe6f033fedb0fbb962eac752f4f08f89`.
  They are identical in this image. Both Block1 and Block2 signatures pass
  **RSA-PSS/SHA-256, salt length 32** using the embedded modulus/exponent.
  SHA-256 of bytes `[0:file_len-sig_len]` exactly matches Block2's content
  hash. These facts establish structural integrity, not that a retail phone
  trusts the key or that the image is an official stock release.
- The public `mtk-lk-tools` MediaTek test-key moduli (hashes `952a0d4b…`,
  `9af8a28b…`) do **not** match this preloader. So it is not the common
  publicly-shipped test-key image; production trust was not tested.
- `k6989v1_64` is a shared board string: public Geekbench pages list it for
  multiple MT6989 phones (e.g. vivo X100, vivo X200 FE/V2503, realme RMX5060,
  vivo V2339A). It is not enough to identify a single retail model.

## Practical conclusion / cautions

- The preloader is a plausible MT6989‑family signed image but has an
  unresolved `MT6752` ROM_INFO mismatch; do not flash it by filename alone.
- Sakura offers far more than ordinary flashing (BROM/DA exploits, vendor
  authentication/SLA patches, partition erase/format, service credentials).
  The executable is unsigned, Reactor-obfuscated, admin-level, network
  connected and self-updating. Running it on a working/bricked daily phone
  is not a low-risk recovery step. No execution or server contact was done.
- The preloader does not match OnePlus16/SM8975; it is not a recovery image
  for unit2. The prior recommendation remains an authorized service-center
  EDL flow with a matching 302 package.

Local analysis artifacts: `E:\rootsec_diag\sakura-re\` (read-only working
copies, extracted resources, ILSpy type files, scripts, logs).
External structural references used only for format understanding:
TheGammaSqueeze/mtk-lk-tools README/preloader_resign.py, and public
Geekbench motherboard reports. No external code was executed.
