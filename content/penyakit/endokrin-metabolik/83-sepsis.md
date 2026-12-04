---
title: "Sepsis"
tags:
  - penyakit
  - endokrin-metabolik
  - skdi-3b
level_kompetensi: 3B
sistem: endokrin-metabolik
kategori: infeksi
nomor_modul: 83
aliases:
  - "Sepsis"
  - "Severe Sepsis"
  - "Septic Shock"
  - "SIRS"
status: belum-tercapai
target_jumlah: 1
tercapai_jumlah: 0
komorbid:
  - "[[81-bakteremia|Bakteremia]]"
  - "[[123-syok|Syok]]"
  - "[[82-dengue-shock-syndrome|Dengue Shock Syndrome]]"
  - "[[74-ketoasidosis-diabetikum|Ketoasidosis Diabetikum]]"
komplikasi:
  - "[[123-syok|Septic Shock]]"
  - "[[116-ensefalopati|Ensefalopati]]"
  - "Acute Respiratory Distress Syndrome (ARDS)"
  - "Multi-Organ Dysfunction Syndrome (MODS)"
cssclasses:
  - buku-saku
  - endokrin-metabolik
publish: true
---

# Sepsis

> [!info] Level Kompetensi SKDI: 3B
> Dokter umum harus bisa mendiagnosis sepsis dini, memberikan terapi awal kedaruratan (Hour-1 Bundle Surviving Sepsis Campaign), lalu merujuk emergensi ke fasilitas dengan ICU.

> [!check] Tracker Capaian
> Target: **1 kasus** | Tercapai: **0** | Status: belum-tercapai

> [!example] Cerita Pembuka
> Pak Yusuf, laki-laki 62 tahun, dibawa ke UGD dengan napas cepat dan kesadaran menurun sejak pagi. Keluarga bilang pasien sudah 3 hari batuk berdahak kuning hijau, demam tinggi (39°C), menggigil, dan kemarin mulun sesak. Hari ini tidak mau makan-minum, bicara pelo, dan "tidak ngeh" saat dipanggil. Saat tiba: GCS E3V4M5, TD 86/52 mmHg, nadi 118x/menit lemah, RR 28x/menit, SpO2 90% room air, suhu 38,9°C, jari dingin mottled, urine sangat sedikit sejak subuh. Pasien khas sepsis berat dari pneumonia — dan kita punya **1 jam emas** untuk bertindak.

## Konsep Dasar & Cara Mikirnya

Sepsis (definisi **Sepsis-3**, Singer 2016) adalah **disfungsi organ mengancam jiwa** akibat **respons host yang disregulasi terhadap infeksi**. Cara mikirnya begini: infeksi bukanlah masalah utama — yang membunuh pasien adalah **respons imun yang terlalu hebat dan tidak terkontrol** (pro-inflammatory cytokine storm) yang menyebabkan vasodilatasi masif, kebocoran kapiler, hipokoagulabilitas (DIC), dan akhirnya hipoperfusi organ multipel.

Beberapa konsep penting yang sering bikin bingung:
- **SIRS (Systemic Inflammatory Response Syndrome)** — konsep lama (Sepsis-1/2) yang menggunakan 2 dari 4 kriteria (demam/hipotermia, takikardia, takipneu, leukositosis/leukopenia). **Sepsis-3 sudah TIDAK lagi pakai SIRS** karena terlalu sensitif (bukan spesifik sepsis).
- **Sepsis** (Sepsis-3) = infeksi + disfungsi organ (SOFA ≥2 atau peningkatan ≥2 dari baseline).
- **Septic shock** = sepsis + **hipotensi refrakter cairan** + **laktat >2 mmol/L** + **vasopressor untuk MAP ≥65**. Mortalitas 40%+.
- **qSOFA** (quick SOFA) — skrining cepat di UGD/ruang rawat: **2 dari 3** kriteria (RR ≥22, altered mentation GCS <15, SBP ≤100) → curiga sepsis, lakukan SOFA lengkap.

Patofisiologi sepsis adalah gangguan **3 pilar sirkulasi**:
1. **Vasoplegia** — NO dan mediator inflamasi menyebabkan vasodilatasi masif → hipotensi.
2. **Hipovolemia relatif** — kebocoran kapiler (capillary leak) → cairan ketiga ruang → edema interstisial, hipovolemia.
3. **Disfungsi miokard** — "septic cardiomyopathy" → kontraktilitas turun (CK naik, EF turun).

Akibatnya → **hipoperfusi jaringan → hipoksia seluler → disfungsi organ multipel → MODS → kematian**. Laktat naik karena **anaerobic metabolism** (hipoperfusi) dan **disfungsi clearance hepar**.

Etiologi terbanyak (sumber infeksi):
- **Pneumonia** (~50%) — paling sering di komunitas.
- **Infeksi saluran kemih** (UTI, pyelonephritis).
- **Infeksi abdomen** — peritonitis, kolangitis, abses.
- **Kulit & soft tissue** — selulitis, fasceitis, luka bakar.
- **Kateter & prostesis** — kateter IV/urin, prostesis sendi.
- **Meningitis** — lihat file ensefalitis.

Organisme tersering:
- **Gram positif**: Staphylococcus aureus (termasuk MRSA), Streptococcus pneumoniae, Enterococcus.
- **Gram negatif**: Escherichia coli, Klebsiella pneumoniae, Pseudomonas aeruginosa (nosokomial, resisten).
- **Anaerob**: Bacteroides (infeksi abdomen).
- **Fungi**: Candida (imunokompromai, kateter lama).

Faktor risiko: lansia, DM, CKD, sirosis, keganasan, imunosupresi (steroid, kemoterapi), kateter/prostesis, luka bakar, malnutrisi.

## Klasifikasi / Subtipe

### Definisi Sepsis-3 (2016)
| Kondisi | Kriteria |
|---|---|
| **Infeksi** | Diduga infeksi + antibiotik diberikan |
| **Sepsis** | SOFA ≥2 (atau increase ≥2) akibat infeksi |
| **Septic shock** | Sepsis + (a) vasopressor untuk MAP ≥65, DAN (b) laktat >2 mmol/L setelah resusitasi cairan adekuat |

### qSOFA — Skrining Cepat (tidak untuk diagnosis, hanya skrining)
2 dari 3 berikut:
- **RR ≥22x/menit**
- **Altered mentation** (GCS <15)
- **SBP ≤100 mmHg**

### Skor SOFA (Sequential Organ Failure Assessment)
| Sistem | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| PaO2/FiO2 | ≥400 | <400 | <300 | <200 + ventilasi | <100 + ventilasi |
| Platelet | ≥150 | <150 | <100 | <50 | <20 |
| Bilirubin | <1,2 | 1,2-1,9 | 2,0-5,9 | 6,0-11,9 | >12,0 |
| Kardiovaskular | MAP ≥70 | MAP <70 | Dopamin ≤5 atau dobutamine | Dopamin >5 atau epi/norepi ≤0,1 | Epi/norepi >0,1 |
| GCS | 15 | 13-14 | 10-12 | 6-9 | <6 |
| Kreatinin | <1,2 | 1,2-1,9 | 2,0-3,4 | 3,5-4,9 atau urine <500 mL/h | >5,0 atau urine <200 mL/h |

SOFA ≥2 dari baseline = disfungsi organ → **diagnosis sepsis**.

## Subjective (Anamnesis)

### Keluhan utama & riwayat penyakit
- **Demam** (umumnya >38°C) — tetapi **hipotermia <36°C adalah tanda berat** dan prognostik buruk (mortalitas lebih tinggi).
- **Menggigil, otot pegal** — rigors menandakan bakteremia.
- **Keluhan sumber infeksi**: batuk berdahak (pneumonia), disuri/frequency (UTI), nyeri perut (abdomen), nyeri luka/kulit (soft tissue), sakit kepala + leher kaku (meningitis).
- **Lemah, malaise, anoreksia** — gejala sistemik.
- **Kebingungan, somnolen** — hipoperfusi otak, khas sepsis pada lansia.
- **Oliguri** — <0,5 mL/kg/jam = hipoperfusi ginjal.
- **Sesak napas** — asidosis metabolik kompensasi atau ARDS.

### Riwayat penyakit & komorbid
- DM (risiko 2-3x), CKD, sirosis, keganasan, HIV, penggunaan steroid/kemoterapi.
- Kateter IV/urin lama, prosedur invasif baru (catheterisasi, operasi).
- Luka kronis (ulkus DM), luka bakar.
- Obat-obatan: imunosupresan, antibiotik baru-baru ini (resistensi).

> [!warning] Red Flag — Sepsis Berat / Septic Shock
> - **Hipotensi** (SBP <90 atau MAP <65) yang tidak membaik dengan cairan.
> **Laktat >4 mmol/L** (hipoperfusi berat).
> - **Hipotermia** (<36°C) — prognostik buruk.
> - **Kesadaran menurun** (GCS <13), confusion.
> - **Oliguri** (<0,5 mL/kg/jam) atau anuria.
> - **Cyanosis, kulit mottled, cold clammy** — hipoperfusi perifer berat.
> - **Petechie, perdarahan** — DIC.
> - **Sianosis, SpO2 <90%** — ARDS.
> - qSOFA ≥2 → **curiga sepsis**, lakukan SOFA lengkap dan mulai Hour-1 Bundle.
> - Septic shock = sepsis + laktat >2 + vasopressor-dependent → **ICU segera**.

## Objective (Pemeriksaan Fisik & Penunjang)

### Pemeriksaan fisik (lihat [[38-penilaian-keadaan-umum|Penilaian Keadaan Umum]] & [[40-penilaian-kesadaran|Penilaian Kesadaran]])

**Tanda vital — wajib cek ulang setiap 15-30 menit saat resusitasi:**
- **TD** — hipotensi (SBP <90, MAP <65) = shock. Periksa kedua lengan.
- **Nadi** — takikardia (>90x/menit) kompensasi; **bradikardia** pada sepsis berat/lansia = prognostik buruk.
- **RR** — takipneu (≥22x/menit) — qSOFA, atau asidosis metabolik kompensasi (Kussmaul).
- **Suhu** — demam >38°C atau **hipotermia <36°C** (berat!).
- **SpO2** — hipoksemia (ARDS, pneumonia).
- **GCS** — penurunan kesadaran = hipoperfusi otak (qSOFA).

**Pemeriksaan umum:**
- **Kulit** — warm flushed (early distributive shock) atau **cold clammy mottled** (late/shock berat). Petechie/purpura = DIC (meningococcemia).
- **Capillary refill time** — >3 detik = hipoperfusi.
- **JVP** — rendah (hipovolemia) atau normal/tinggi (kardiogenik, sepsis dengan cardiac dysfunction).

**Cari sumber infeksi:**
- **Paru** — ronki/krepitasi, dullness, suara napas menurun (pneumonia, efusi, empiema).
- **Abdomen** — nyeri tekan, rebound, guardring (peritonitis), Murphy positive (kolesistitis), Courvoisier (kolangitis), suprapubic tenderness (UTI).
- **Kulit & soft tissue** — selulitis, abses, fasceitis (crepitus), luka gangren.
- **Meningeal** — leher kaku, Kernig/Brudzinski positive (meningitis).
- **Kateter** — kemerahan, pus di insersi (line infection).

### Pemeriksaan Penunjang

**Laboratorium (lihat [[33-permintaan-pemeriksaan-hematologi-lengkap|Pemeriksaan Hematologi Lengkap]]):**
- **Laktat** — >2 mmol/L (hipoperfusi), >4 berat. **PENTING — Ukur saat datang dan ulang 2-4 jam** (target: turun ≥20% dalam 2 jam).
- **DPL** — leukositosis (>12.000) atau **leukopenia (<4.000)**, trombositopenia (<150.000 atau penurunan >50% dari baseline = DIC).
- **CRP & prokalsitonin** — meningkat (PCT lebih spesifik infeksi bakteri).
- **BUN & kreatinin** — naik (AKI).
- **LFT** — bilirubin, AST/ALT naik (hipoperfusi hepar).
- **Elektrolit** — Na, K, Ca, Mg (sering terganggu).
- **Glukosa** — hiperglikemia stress atau hipoglikemia (sepsis berat).
- **ABG** (lihat [[52-punksi-arteri|Punksi Arteri]]) — asidosis metabolik (pH <7,35, HCO3 <22, BE negatif), hipoksemia, hipokapnia (kompensasi).
- **Koagulologi** — PT/APT memanjang, D-dimer naik, fibrinogen turun = DIC.
- **Kultur** — **DARAH 2 SET** dari 2 lokasi berbeda sebelum antibiotik! Tambah urine, sputum, luka, CSF (bila curiga meningitis).

**Imaging (lihat [[43-permintaan-interpretasi-x-ray-foto-polos|Interpretasi X-Ray]]):**
- **CXR** — infiltrat (pneumonia), efusi, ARDS (bilateral infiltrate).
- **USG abdomen** — abses, kolesistitis, batu ginjal, hydronephrosis.
- **CT abdomen/pelvis** — bila curiga sumber intra-abdomen.
- **EKG** — iskemia, aritmia (AF pada sepsis).

**Echo** (bila tersedia) — EF turun (septic cardiomyopathy), hipovolemia (IVC collapse).

## Assessment (Penegakan Diagnosis)

### Kriteria diagnosis (Sepsis-3)
1. **Diduga infeksi** (gejala klinis + kultur diambil / antibiotik direncanakan).
2. **SOFA ≥2** (atau peningkatan ≥2 dari baseline) — disfungsi organ akut.
3. **Septic shock** bila: hipotensi (MAP <65) **+** laktat >2 mmol/L **+** membutuhkan vasopressor untuk capai MAP ≥65.

### Diagnosis banding
- **SIRS non-infeksi** — pankreatitis akut, trauma besar, luka bakar, perdarahan (tanpa infeksi).
- **Syok kardiogenik** — gallop S3, ronki, JVD, echo EF turun (tanpa infeksi primer).
- **Syok hipovolemik** — perdarahan, dehidrasi berat (KAD, gastroenteritis) — lihat file [[123-syok|Syok]].
- **Syok anafilaktik** — onset mendadak setelah alergen, urtikaria, bronkospasme — lihat file [[62-reaksi-anafilaktik|Reaksi Anafilaktik]].
- **Krisis adrenal** — hipotensi, hiponatremia, hiperkalemia, riwayat steroid — lihat file [[79-krisis-adrenal|Krisis Adrenal]].

> [!quote] Pedoman Surviving Sepsis Campaign 2021
> - **Hour-1 Bundle** — semua elemen harus dilakukan **dalam 1 jam pertama** sepsis dikenali.
> - Tidak ada lagi "3-hour bundle" dan "6-hour bundle" — semua jadi 1 jam.
> - Laktat diukur ulang bila awal >2 mmol/L.
> - 30 mL/kg crystalloid untuk sepsis-induced hypoperfusion (laktat ≥4 atau shock).
> - Norepinephrine sebagai vasopressor lini pertama.

## Plan (Tatalaksana Kedaruratan — Hour-1 Bundle + Rujuk Emergensi)

### A. Hour-1 Bundle Surviving Sepsis Campaign 2021 (WAJIB dalam 1 JAM)

**1. Ukur laktat** — bila >2 mmol/L, ulang dalam 2-4 jam (target: turun ≥20%/2 jam atau normalisasi).

**2. Ambil kultur darah 2 set + kultur sumber** (urine, sputum, luka, CSF) **SEBELUM antibiotik** — tetapi **JANGAN tunda antibiotik** lebih dari 45 menit menunggu kultur.

**3. Berikan antibiotik broad-spectrum IV** (lihat [[45-peresepan-rasional|Peresepan Rasional]] & [[46-injeksi-berbagai-jenis|Injeksi IV]]):
- **Komunitas, sumber paru**: ceftriaxon 2 g IV + azitromisin 500 mg IV (atipikal).
- **Komunitas, sumber abdomen/UTI**: ceftriaxon 2 g IV + metronidazol 500 mg IV.
- **Nosokomial / kateter / resisten**: piperacillin-tazobactam 4,5 g IV + vancomycin 1 g IV (cover MRSA, Pseudomonas).
- **Imunokompromai**: meropenem 1 g IV + vancomycin 1 g IV.
- **Bila curiga meningitis**: ceftriaxon 2 g IV + vancomycin 1 g IV + ampisilin 2 g IV (Listeria pada lansia/immunocompromised).
- Dosis awal **DOUBLE** untuk mencapai kadar bakterisidal cepat.
- **STOP** bila ada de-escalation setelah kultur (48-72 jam).

**4. Resusitasi cairan 30 mL/kg crystalloid IV bolus** (NS atau RL — RL lebih disukai karena tidak menyebabkan asidosis hiperkloremik):
- Berikan dalam **3 jam pertama**.
- Bila hipotensi atau laktat ≥4: bolus 500 mL dalam 15-30 menit, ulang bila perlu (sering 1-2 L total).
- **Reassess** setelah bolus: JVP, capillary refill, MAP, urine, laktat, USG paru (jangan over-resusitasi → edema paru).
- Target: MAP ≥65, urine ≥0,5 mL/kg/jam, laktat turun.

**5. Vasopressor bila MAP <65 setelah cairan** (lihat [[45-peresepan-rasional|Peresepan Rasional]]):
- **Norepinephrine** 0,05-0,5 μg/kg/min IV (lini pertama — via central line idealnya, tapi boleh perifer emergensi).
- Tambah **vasopressin** 0,03 U/min bila NE tidak cukup.
- **Epinephrine** bila masih refrakter.
- Hindari dopamine (more arrhythmias) kecuali bradikardia absolut.

### B. Tatalaksana Lanjut di ICU

**6. Source control** — drainage abses, debridement, remove kateter terinfeksi, surgery bila peritonitis. Idealnya dalam 6-12 jam.

**7. Re-measure laktat** — bila tidak turun ≥20% dalam 2 jam → cari hipoperfusi persisten, tambah inotrop (dobutamine) bila curiga cardiac dysfunction.

**8. Steroid** — hidrokortison 200 mg/hari (50 mg IV q6h atau continuous) bila **shock refrakter** (vasopressor masih dibutuhkan setelah cairan adekuat). Jangan digunakan routinely.

**9. Bicarbonate** — **TIDAK direkomendasikan** untuk asidosis laktat, kecuali pH <7,1 dengan hipotensi refrakter (membantu katekolamin kerja).

**10. Monitoring ketat**:
- TD intra-arterial (continuous), CVP (target 8-12), ScvO2 (target ≥70%).
- Urine output per jam, GCS, suhu.
- ABG, laktat, DPL, elektrolit setiap 6-12 jam.
- CXR serial bila curiga ARDS.

### C. Kriteria Rujuk Emergensi ke ICU

**SEMUA sepsis dengan salah satu** berikut → ICU:
- Septic shock (vasopressor-dependent).
- Laktat >4 mmol/L yang tidak turun setelah resusitasi.
- Hipotensi refrakter cairan.
- Disfungsi organ multipel (AKI yang butuh dialisis, ARDS yang butuh ventilasi, DIC, encefalopati berat).
- GCS <8 (butuh intubasi perlindungan jalan napas).

**Rujuk emergensi** — bila fasilitas tidak punya ICU/vasopressor/intubator:
- Stabilkan dengan Hour-1 Bundle di UGD.
- Pasang 2 IV line besar, O2, monitor.
- **Komunikasi dengan RS rujukan sebelum transfer** — pastikan bed tersedia, kirim data lengkap.
- Pendamping tenaga kesehatan selama transfer (perawat/dokter dengan kemampuan resusitasi).
- Dokumentasi lengkap (jam pertama, obat, laktat serial).

## Komplikasi & Prognosis

### Komplikasi
- **Septic shock** — hipotensi refrakter, mortalitas 40%.
- **ARDS** — hipoksemia berat, butuh ventilasi mekanik.
- **AKI** — butuh dialisis sementara/permanen.
- **DIC** — perdarahan + trombosis.
- **Ensefalopati sepsis** — confusion, koma, kognitif menetap pasca-ICU.
- **Multi-Organ Dysfunction Syndrome (MODS)** — gagal organ multipel, mortalitas tinggi.
- **Critical illness polyneuropathy / myopathy** — lemah menetap pasca-ICU.
- **Post-intensive care syndrome (PICS)** — kognitif, fisik, psikologis.

### Prognosis
- **Sepsis tanpa shock**: mortalitas ~10%.
- **Septic shock**: mortalitas 30-40%.
- Faktor buruk: lansia, komorbid (DM, CKD, sirosis, keganasan), laktat tinggi, jumlah organ yang gagal, kepatuhan bundle rendah.
- Setiap **1 jam keterlambatan** antibiotik dalam septic shock → mortalitas naik ~7,6%.

## Yang Sering Bikin Salah

> [!tip] Yang Sering Bikin Salah
> 1. **Menunggu kultur baru beri antibiotik** — antibiotik HARUS diberikan dalam 1 jam, kultur diambil sebelum antibiotik tetapi tidak menunggu hasil. Keterlambatan antibiotik mematikan.
> 2. **Tidak ukur laktat** — laktat adalah penanda hipoperfusi paling sensitif. Bisa normal padahal pasien shock (terutama pada sepsis dengan kompensasi). Selalu ukur dan ulang.
> 3. **Over-resusitasi cairan** — 30 mL/kg adalah titik awal, bukan target akhir. Cairan positif >5 L dalam 24 jam pertama → edema paru, abdominal compartment syndrome. Reassess tiap bolus.
> 4. **Pakai SIRS untuk diagnosis** — Sepsis-3 sudah tidak pakai SIRS. Gunakan qSOFA untuk skrining dan SOFA untuk diagnosis.
> 5. **Dopamine sebagai vasopressor lini pertama** — lebih banyak aritmia. Pakai **norepinephrine**.
> 6. **Steroid routinely** — hanya bila shock refrakter vasopressor. Bukan untuk semua sepsis.
> 7. **Bicarbonate untuk asidosis** — tidak membantu kecuali pH <7,1 + hipotensi. Malah bisa overload natrium.
> 8. **Tidak cari source control** — antibiotik saja tidak cukup bila ada abses/kateter terinfeksi. Drainage/removal esensial.
> 9. **Tidak edukasi keluarga tentang prognosa** — sepsis berat mortalitas tinggi. Diskusi goals of care dan code status sejak awal.
> 10. **Lupa skrining komorbid** — DM, CKD, imunosupresi mempengaruhi pilihan antibiotik dan prognosis.

## Balik ke Kasus Pak Yusuf

Pak Yusuf memenuhi **qSOFA = 3** (RR 28, SBP 86, GCS E3V4M5) → curiga sepsis berat. Sumber: pneumonia (batuk berdahak kuning hijau 3 hari + ronki). SOFA: PaO2/FiO2 ~ (SpO2 90% room air → est 300-400, skor 1-2), platelet belum, bilirubin belum, MAP <70 (skor 1), GCS 13 (skor 1), kreatinin belum — minimal SOFA 2-3. **Diagnosis: sepsis dari pneumonia komunitas**, mendekati septic shock (hipotensi + oliguri + laktat harus segera cek).

**Hour-1 Bundle dilakukan:**
1. Laktat diukur = 5,2 mmol/L (berat, hipoperfusi).
2. 2 set kultur darah + kultur sputum + urinalisis diambil.
3. **Ceftriaxon 2 g IV + azitromisin 500 mg IV** diberikan dalam menit ke-40.
4. **RL 1.500 mL bolus** (30 mL/kg, BB 50 kg) dalam 30 menit → TD 95/60, MAP 70, urine mulai keluar 20 mL/h.
5. MAP masih <65 setelah cairan kedua (1 L tambahan) → mulai **norepinephrine 0,1 μg/kg/min** perifer (central line akan dipasang di ICU), TD 105/65, MAP 75.
6. Source control: O2 nasal 5 L (SpO2 95%), CXR: infiltrat bilateral (pneumonia berat).
7. Laktat 2 jam: 3,8 (turun 27% — adekuat).
8. **Rujuk ICU emergensi** dengan pendamping, transfer data lengkap, keluarga sudah informed consent dan informed refusal (prognosis 30-40%).

## Ringkasan Cepat (Key Points)

- **Sepsis (Sepsis-3)** = infeksi + SOFA ≥2 (disfungsi organ).
- **qSOFA** (skrining): RR ≥22, GCS <15, SBP ≤100 — 2 dari 3 curiga sepsis.
- **Septic shock** = sepsis + laktat >2 + vasopressor-dependent — mortalitas 40%.
- **Hour-1 Bundle SSC 2021** (semua dalam 1 jam): laktat → kultur → antibiotik → 30 mL/kg cairan → vasopressor bila MAP <65.
- **Antibiotik JANGAN ditunda** menunggu kultur. Dosis awal double.
- **Norepinephrine** vasopressor lini pertama. Steroid hanya bila refractory.
- **Laktat diukur ulang** (target turun ≥20%/2 jam) — penanda keberhasilan resusitasi.
- **Source control** esensial — drain abses, remove kateter, surgery bila perlu.
- **Rujuk ICU emergensi** bila shock, laktat >4 refrakter, disfungsi organ multipel, GCS <8.
- **Keterlambatan antibiotik 1 jam** → mortalitas naik ~7,6%.

## Keterampilan Terkait

- [[38-penilaian-keadaan-umum|Penilaian Keadaan Umum]] — tanda vital, hipoperfusi perifer
- [[40-penilaian-kesadaran|Penilaian Kesadaran]] — GCS untuk qSOFA & SOFA
- [[41-punksi-vena|Punksi Vena]] — 2 IV line besar + kultur darah
- [[46-injeksi-berbagai-jenis|Injeksi IV]] — antibiotik, vasopressor IV
- [[52-punksi-arteri|Punksi Arteri]] — ABG & laktat arteri, blood gas monitoring
- [[33-permintaan-pemeriksaan-hematologi-lengkap|Pemeriksaan Hematologi Lengkap]] — DPL, laktat, elektrolit, koagulologi
- [[43-permintaan-interpretasi-x-ray-foto-polos|Interpretasi X-Ray]] — CXR pneumonia, USG abdomen sumber
- [[45-peresepan-rasional|Peresepan Rasional]] — antibiotik broad-spectrum & vasopressor

## Komorbid & Komplikasi Terkait

**Komorbid yang sering menyertai:**
- [[81-bakteremia|Bakteremia]] — infeksi sistemik tanpa disfungsi organ (bisa progred ke sepsis)
- [[123-syok|Syok]] — sepsis adalah penyebab utama syok distributif
- [[82-dengue-shock-syndrome|Dengue Shock Syndrome]] — penyebab spesifik sepsis-like shock di Indonesia
- [[74-ketoasidosis-diabetikum|Ketoasidosis Diabetikum]] — pasien DM dengan KAD rentan infeksi & sepsis
- [[79-krisis-adrenal|Krisis Adrenal]] — diagnosis banding shock, khususnya pasien dengan steroid kronik

**Komplikasi yang bisa terjadi:**
- Septic shock (mortalitas 40%)
- [[116-ensefalopati|Ensefalopati]] — sepsis-associated encephalopathy
- Acute Respiratory Distress Syndrome (ARDS)
- Acute Kidney Injury (AKI) — butuh dialisis
- Disseminated Intravascular Coagulation (DIC)
- Multi-Organ Dysfunction Syndrome (MODS)

## Referensi

1. Singer M, dkk. The Third International Consensus Definitions for Sepsis and Septic Shock (Sepsis-3). JAMA. 2016;315(8):801-810.
2. Evans L, dkk. Surviving Sepsis Campaign: International Guidelines for Management of Sepsis and Septic Shock 2021. Crit Care Med. 2021;49(11):e1063-e1143.
3. Setiati S, dkk. Buku Ajar Ilmu Penyakit Dalam Jilid III Edisi VI. 2017. Jakarta: Interna Publishing. Bab Sepsis dan Syok Septik.
4. Jameson JL, dkk. Harrison's Principles of Internal Medicine. Ed 21. 2022. New York: McGraw-Hill. Bab Sepsis and Septic Shock.
5. Seymour CW, dkk. Time to Treatment and Mortality during Mandated Emergency Care for Sepsis. N Engl J Med. 2017;376(23):2235-2244.
6. Rhodes A, dkk. Surviving Sepsis Campaign: International Guidelines for Management of Sepsis and Septic Shock 2016. Intensive Care Med. 2017;43(3):304-377.
7. Kementerian Kesehatan RI. Pedoman Pelayanan Kegawatdaruratan Sepsis. 2019.
