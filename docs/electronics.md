# Electronics plan

Proposed parts. Nothing has been ordered or tested. Prices and stock were looked up on 2026-12-25.

Lamp cable → 24 V driver inside the lamp → ESP32 controller → LED strip, with a touch sensor on the controller.

| Part | Proposal | Notes |
|---|---|---|
| LED strip | [WS2805 COB, 24 V, RGB + warm and cool white](https://www.superlightingled.com/dc24v-ws2805-rgb-cct-addressable-cob-led-strip-breakpoint-resume-p-6246.html) | 2700–6500 K, CRI above 90, 15 mm wide, cut every 71.4 mm, at most 26 W/m, about 1,300 lm/m in warm white. [Supported by WLED](https://kno.wled.ge/basics/compatible-led-strips/). About $44 for 5 m. |
| Driver | [UniLED ML2024, 24 V, 20 W](https://uniled.at/20w-mobeleinbau-netzteil-24v-dc-tuv-mm-f-zertifikat-ml2024-uniled) | 103 × 35.5 × 16.5 mm. The seller lists TÜV, SELV and the MM and F furniture marks. €12.60. |
| Controller | [QuinLED Dig-Uno](https://quinled.info/quinled-dig-uno-pre-assembled-v3-1-specifications/) | ESP32 board with a fuse and 24 V input, about 50 × 40 mm. Height unclear, 25 mm assumed. |
| Touch | TTP223 sensor with a copper foil pad | Hidden behind the oak. |

24 V replaces the original 5 V idea, because the addressable strips found with both warm and cool white run on 12 or 24 V. The controller makes the low voltage for the ESP32.

## Power

With the 20 W driver, cap the light at about 16 W in WLED.

| Lamp | Strip at full power | With the cap |
|---|---|---|
| Horizon, Tall | about 15 W | full |
| Dawn | about 7.5 W | full |
| Moon | about 20 W | about 80 % |
| Seam | about 5.5 W | full |
| Fins | about 28 W | about 57 % |

On Horizon, the controller's two outputs can run the upper and lower strip separately, so it can also light only upward.

## Touch

- Tap for on and off, hold to dim, double-tap to change between saved looks ([WLED button actions](https://kno.wled.ge/features/macros/)).
- The ESP32 stays powered, so the lamp also works from a phone.
- **Test first:** try the sensor on an oak offcut thinned to 3–5 mm before cutting a real panel.

## 230 V requirements

- A closed compartment around the driver's 230 V end that can only be opened with a tool
- A cable clamp in the mount, because the driver's page mentions no strain relief
- 24 V wiring kept outside that compartment
- Lamp cable H03VVH2-F, 2 × 0.75 mm²
- The driver must carry the protection class II symbol (a square inside a square). The seller's page does not state it. Without it, do not connect the driver to a two-wire cable.
- Elsäkerhetsverket says private people have [very limited room to build electrical products](https://www.elsakerhetsverket.se/privatpersoner/dina-elprodukter/tillverka-andra-och-laga-elprodukter) and take on the safety responsibility.
- Have an electrician check the lamp before it is plugged in.

## Alternatives considered

- [LED Trafo CV FLAT 24 V 20 W](https://www.led-technik-shop.de/led-trafo-steuerungen-zubehoer/led-trafo-netzteil-24v/led-trafo-einbau-24v/led-trafo-cv-flat-24v-20w): backup driver of the same size, with the MM mark, €17.99
- SELF SLT30-24VFG, 30 W, 246 × 30 × 16 mm: for lamps around 60 cm, too long here
- SELF SLT20-24VF-2S, 121 × 45 × 16 mm: no explicit furniture approval found
- 24 V plug-in adapter: keeps 230 V out of the lamp, but not chosen because the driver should be inside
- Mean Well APV-35: its datasheet rules out use in EU luminaires
