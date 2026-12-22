# Making Arduino Minimum System (ATmega328P-PU)

Desain skematik dan tata letak PCB **Sistem Minimum Arduino berbasis mikrokontroler ATmega328P-PU** yang dirancang menggunakan **EasyEDA**, lengkap dengan rangkaian regulator 5V `L7805CV`, osilator kristal 16 MHz, tombol reset + *auto-reset* serial DTR, serta ekspor model 3D PCB (`.obj`/`.mtl`).

---

## Struktur Repositori

```text
Making-arduino-minimum-system/
├── hardware/
│   ├── schematic/
│   │   ├── schematic.png        # Ekspor skematik rangkaian (EasyEDA)
│   │   └── schematic.svg        # Skematik vektor SVG
│   └── pcb/
│       ├── pcb_layout.png       # Layout jalur & silkscreen PCB
│       ├── pcb_layout.svg       # Layout PCB vektor SVG
│       └── pcb_3d_obj.zip       # Model 3D PCB (OBJ_PCB_sismik.obj & .mtl)
├── .gitignore
├── LICENSE
└── README.md
```

---

## Skematik & Layout PCB

### Skematik Rangkaian
![Skematik Sistem Minimum ATmega328P-PU](hardware/schematic/schematic.png)

### Layout PCB
![Layout PCB Sistem Minimum ATmega328P-PU](hardware/pcb/pcb_layout.png)

---

## Spesifikasi Hardware Utama

| Blok | Komponen Utama | Keterangan |
|---|---|---|
| Mikrokontroler | `ATmega328P-PU` (`U5`) | DIP-28 standar Arduino Uno |
| Regulator Daya | `L7805CV-HXY` (`U4`), `DC005` (`DC1`), `S1`, `C4 (10 µF)` | Input DC jack/sakelar + header daya 5V (`J1`) |
| Clock | `CRYSTAL1 (16 MHz)`, `C2 & C3 (22 pF)` | Osilator eksternal pada `PB6/XTAL1` & `PB7/XTAL2` |
| Reset & Pemrograman | `U1` (Reset Button), `R1 (10 kΩ)`, `C1 (0.1 µF)`, `P1` | Header serial (`TX`, `RX`, `+5V`, `GND`, `DTR/RESET`) |
| Indikator | `U10` Power LED + `R 330 Ω`, `U9` LED D13 + `R 330 Ω` | Indikator suplai 5V dan pin `PB5/D13` |
| Header Ekspansi | `J2 (A0–A5)`, `J3 (D0–D7)`, `U12 (D8–D13)` | Pinout kompatibel header Arduino |

---

## Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).
