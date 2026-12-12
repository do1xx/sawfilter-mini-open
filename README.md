# SAWfilter mini – 868 MHz SAW filter for Meshtastic / MeshCore

*Design: Arne Jünemann, DL5IRO · Production: Dirk, DO1XX · First produced: October 2025*

Small SAW band-pass filter board for 868 MHz LoRa nodes and repeaters. It sits between the LoRa module and the antenna and suppresses strong signals outside the band, for example LTE 800 and GSM 900, which desensitise the receiver.

<img src="images/photo-ufl.jpg" alt="SAWfilter mini with u.FL connectors" width="480">

## Get it ready-made

Assembled and tested boards are available at **[elektronikreich.de](https://elektronikreich.de)**:

- **2 MHz version** – standard filter, recommended for every node and repeater
- **500 mW version** – for Heltec V4, T096 and other boards with high transmit power

## Design

Designed by **Arne Jünemann, DL5IRO**.

The RF layout is his work, including the dual connector footprint: one footprint takes either a **u.FL** connector or an **SMA edge connector**. The large ground pads above and below hold the SMA legs, the outer pad takes the SMA centre pin.

Built and sold by Dirk, DO1XX ([elektronikreich.de](https://elektronikreich.de)), who asked for a small u.FL filter for LoRa nodes and made minor changes for production.

## Specifications

| | |
|---|---|
| Frequency | 869 MHz |
| Filter package | 3.0 × 3.0 mm, 6 pads |
| Connectors | 2 × u.FL or 2 × SMA edge connector |
| Board size | 15.0 × 10.0 mm, 2 layers |

## Measurement

Transmission (S21) of the 2 MHz version with u.FL, 200 MHz span around 869 MHz:

![S21 measurement](measurements/s21-2mhz.jpg)

| Frequency | S21 |
|---|---|
| 848 MHz | −51.5 dB |
| 858 MHz | −49.6 dB |
| 868 MHz | −2.2 dB |
| 869 MHz | −2.2 dB |
| 870 MHz | −2.2 dB |
| 880 MHz | −30.5 dB |
| 890 MHz | −52.3 dB |

## Files

| Path | Content |
|---|---|
| `hardware/3030/` | KiCad project (schematic, PCB) |
| `hardware/3030/schematic.pdf` | Schematic |
| `hardware/3030/production/` | Gerber and drill files, also as ZIP for ordering |
| `hardware/lib/` | Symbols and footprints used |
| `images/render/` | KiCad renderings, top and bottom |
| `measurements/` | Measured curves |

## Enclosure

3D-printable enclosure for the SMA and u.FL versions on Printables: [SAW Filter Enclosure for Meshtastic / MeshCore – SMA & u.FL (868 MHz)](https://www.printables.com/model/1762160-saw-filter-enclosure-for-meshtastic-meshcore-sma-u).

## Build it yourself

| Ref | Part | Qty |
|---|---|---|
| X4 | SAW filter 869 MHz, 3.0 × 3.0 mm, 6 pads – 500 mW type: [AliExpress](https://s.click.aliexpress.com/e/_c4aWYsJj)* | 1 |
| J7, J8 | u.FL connector Hirose U.FL-R-SMT-1 (LCSC C88374) | 2 |
| or | SMA edge connector for 1.6 mm PCB | 2 |

\* Affiliate link: buying through it supports this project at no extra cost to you.

The board is small and the filter has no leads; soldering it by hand needs hot air or a reflow plate. Filter quality varies between sources; the link above is the one DO1XX recommends.

## Similarities and Differences of the three 869 MHz SAW Filters (3.0 × 3.0 mm)

All three devices (**Abracon AFII-SW-0050**, **SAW Components SF869C** and **Tai-Saw TA2532A**) are RoHS-compliant SMD SAW filters for the 869 MHz ISM band. They share a 3.0 × 3.0 mm package, 50 Ω single-ended ports, comparable pinout (Pin 2 = Input, Pin 5 = Output, remaining pins = Ground) and a passband centered around 868–870 MHz.

Typical insertion loss is in the range of 1.9–2.1 dB for all three parts. Maximum RF power handling is specified between 20 dBm and 27 dBm.

### Key differences

| Feature                      | Abracon AFII-SW-0050      | SAW Components SF869C     | Tai-Saw TA2532A           |
|-----------------------------|---------------------------|---------------------------|---------------------------|
| Passband                    | 868–870 MHz              | 868–870 MHz              | 865–873 MHz              |
| Typical Insertion Loss      | 2.1 dB                   | 2.0 dB                   | 1.9 dB                   |
| Max. Insertion Loss         | 2.3 dB                   | 3.0 dB                   | 3.5 dB                   |
| Typical VSWR                | 1.6                      | 1.3                      | ~1.4 (Return Loss 13 dB) |
| Max. RF Power               | +20 dBm                  | +25 dBm                  | +27 dBm                  |
| Out-of-band attenuation     | Very detailed            | Good                     | Basic                    |
| Operating Temperature       | –40 °C to +85 °C         | –40 °C to +85 °C         | –25 °C to +85 °C         |

- **Abracon AFII-SW-0050**: Most detailed out-of-band attenuation specification and tight passband ripple.
- **SAW Components SF869C**: Best typical VSWR and solid rejection performance.
- **Tai-Saw TA2532A**: Slightly wider passband and highest power rating, but looser maximum insertion-loss and less detailed attenuation specs.

## License

[CC BY-NC-SA 4.0](LICENSE)

- Building the board for your own use: welcome.
- Modified versions: allowed, under the same license and with credit to DL5IRO and DO1XX.
- Selling it, including small batches or on eBay/Tindie: only with permission. Commercial licence on request via [elektronikreich.de](https://elektronikreich.de).
