# Game catalogue

Which games could we bring to the ATI Rage Pro through ATI 3D CIF? This is Subpixel Dynamics’ public research list. We’re exploring two routes, and the best one depends on the game and the exact release.

| Route | Working examples | What we want to investigate |
| --- | --- | --- |
| [CIFDrv](https://github.com/SubpixelDynamics/CIFDrv) · native Unreal Engine 1 renderer | Unreal, Unreal Tournament and experimental support for retail Deus Ex 1.002f | Can we build a renderer against the game’s own headers and load it on Windows 98? |
| [Glide2-CIF](https://github.com/SubpixelDynamics/Glide2-CIF) · Glide translation | Need for Speed II SE, using the 3dfx executable | Which other Windows games use the same Glide calls, especially those with no other hardware renderer? |

## Browse the research

| Catalogue | Entries | Coverage |
| --- | ---: | --- |
| [Unreal Engine 1](UE1.md) | 29 | 22 PC releases, three prototypes, three console releases and one later derivative. Includes engine branches and SDK references. |
| [3dfx Glide](Glide.md) | 331 | [293 Windows](Glide.md#windows) and [38 DOS](Glide.md#dos) entries, including demos, expansions and edition-specific patches. |
| [PC rendering APIs](Rendering-APIs.md) | 157 | Hardware alternatives, software fallbacks and disputed cases. |

The UE1 and Glide lists overlap by 20 entries, giving 340 distinct title and platform pairs. The API review is a separate comparison. Inclusion indicates research interest. Check the project links above for tested builds and hardware requirements.

Which cards support a game’s rendering API? The [Hardware Catalogue](https://github.com/SubpixelDynamics/Hardware-Catalogue) lists graphics processors, SDK versions and 86Box coverage. For example, the Matrox m3D uses PowerVR’s PCX2 chip and PowerSGL.

## Candidates worth a closer look

- **Rune and Star Trek: Deep Space Nine – The Fallen** have [game-specific renderer headers](UE1.md#pc-releases). The next question is whether the interfaces match the retail games closely enough for CIFDrv to load.
- **Pandemonium 2** is the only [Glide-required release](Rendering-APIs.md#glide-required) in this review. We want to identify which Glide functions it needs before estimating the work.
- **Red Baron 3D and Nuclear Strike** are among [16 releases with Glide as the only documented hardware path](Rendering-APIs.md#glide-only). They also have software rendering, so there’s a useful baseline for visual comparisons.
- **Diablo II** uses [Glide 3, Direct3D or software](Rendering-APIs.md#multi-api). Supporting its Glide path would take separate work from the Glide 2 path used by Need for Speed II SE.

DOS and console entries provide historical context. The current Windows DLLs target Windows games. We haven’t set a release schedule for the candidates.

## Help narrow the list

An exact version number or a photo of a renderer selection screen can settle an open question. [Open an issue](https://github.com/SubpixelDynamics/Game-Catalogue/issues) with the game, platform, edition, patch and evidence. For physical tests, include the card, VRAM, driver version and scene tested.
