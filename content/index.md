---
title: "Buku Saku Kepaniteraan Ilmu Penyakit Dalam"
tags:
  - moc
  - index
  - ipd
  - dashboard
cssclasses:
  - buku-saku
  - index
publish: true
---

# 📚 Buku Saku Kepaniteraan Ilmu Penyakit Dalam

> [!info] Tentang Vault Ini
> Buku saku koas stase Ilmu Penyakit Dalam (IPD) — Kurikulum 2025. Berisi **131 penyakit + 53 keterampilan** sesuai modul kepaniteraan klinik, dengan format Obsidian/Quartz-ready (frontmatter YAML, wikilink `[[NN-slug|Nama]]`, callout, dual-linking penyakit↔keterampilan↔komorbid/komplikasi).

---

## 🎯 Quick Navigation

| Tujuan | Link |
|---|---|
| ** semua penyakit** | [[penyakit/penyakit\|Penyakit (131 file)]] |
| ** semua keterampilan** | [[keterampilan/keterampilan\|Keterampilan (53 file)]] |
| ** pemeriksaan fisik lengkap** | [[pemeriksaan-fisik-head-to-toe\|Head-to-Toe Reference]] |
| ** level kompetensi** | [[skala-level-kompetensi\|Skala Level SKDI]] |
| ** glosarium istilah** | [[glosarium-ipd\|Glosarium IPD Komprehensif]] |
| ** referensi folder** | [[referensi/referensi\|Referensi]] |

---

## 📊 Dashboard Statistik Vault

> [!check] Statistik Total
> - **Total file markdown**: 192
> - **Total baris**: ~60.000+
> - **Penyakit**: 131 (sesuai modul BAB II — no. 1-131)
> - **Keterampilan**: 53 (sesuai modul BAB II — no. 1-53)
> - **Referensi**: 1 (pemeriksaan fisik head-to-toe)
> - **Meta**: 2 (skala level kompetensi + glosarium)
> - **Index/MOC**: 3 (index.md + 2 folder note)

### Statistik per Sistem Organ

```dataview
TABLE WITHOUT ID
  sistem AS "Sistem",
  length(rows) AS "Jumlah",
  SUM(rows.target_jumlah) AS "Target Kasus"
FROM "penyakit"
GROUP BY sistem
SORT sistem ASC
```

### Statistik per Level Kompetensi

```dataview
TABLE WITHOUT ID
  level_kompetensi AS "Level",
  length(rows) AS "Jumlah Penyakit"
FROM "penyakit"
GROUP BY level_kompetensi
SORT level_kompetensi DESC
```

### Tracker Capaian Penyakit (Belum Tercapai)

```dataview
TABLE
  level_kompetensi AS "Level",
  status AS "Status",
  tercapai_jumlah AS "Tercapai",
  target_jumlah AS "Target"
FROM "penyakit"
WHERE status != "tercapai"
SORT level_kompetensi DESC, sistem ASC
```

### Tracker Capaian Keterampilan (Belum Tercapai)

```dataview
TABLE
  level_kompetensi AS "Level",
  status AS "Status",
  tercapai_jumlah AS "Tercapai",
  target_jumlah AS "Target"
FROM "keterampilan"
WHERE status != "tercapai"
SORT level_kompetensi DESC, sistem ASC
```

### Progress Total

```dataview
TABLE WITHOUT ID
  "Penyakit tercapai" AS "Kategori",
  length(rows) AS "Jumlah"
FROM "penyakit"
WHERE status = "tercapai"
```

```dataview
TABLE WITHOUT ID
  "Keterampilan tercapai" AS "Kategori",
  length(rows) AS "Jumlah"
FROM "keterampilan"
WHERE status = "tercapai"
```

---

## 🏥 Daftar Lengkap Penyakit (131 file)

### 🔴 Gastrointestinal, Hepatobiler, Pankreas (49 file, no. 1-49)

#### Level 4A — Wajib diagnosis + tuntas tangani sendiri (13 file)

| No | Penyakit | Kategori | Link |
|---|---|---|---|
| 1 | Kandidiasis Mulut | gi-oral | [[01-kandidiasis-mulut\|Kandidiasis Mulut]] |
| 2 | Ulkus Mulut (Aptosa, Herpes) | gi-oral | [[02-ulkus-mulut\|Ulkus Mulut]] |
| 3 | Parotitis | gi-oral | [[03-parotitis\|Parotitis]] |
| 4 | Gastritis | gi-gastroduodenum | [[04-gastritis\|Gastritis]] |
| 5 | Gastroenteritis (Kolera, Giardiasis) | gi-usus | [[05-gastroenteritis\|Gastroenteritis]] |
| 6 | Refluks Gastroesofagus (GERD) | gi-esofagus | [[06-refluks-gastroesofagus\|GERD]] |
| 7 | Demam Tifoid | gi-usus | [[07-demam-tifoid\|Demam Tifoid]] |
| 8 | Intoleransi Makanan | gi-usus | [[08-intoleransi-makanan\|Intoleransi Makanan]] |
| 9 | Alergi Makanan | gi-usus | [[09-alergi-makanan\|Alergi Makanan]] |
| 10 | Keracunan Makanan | gi-usus | [[10-keracunan-makanan\|Keracunan Makanan]] |
| 11 | Hepatitis A | gi-hepar | [[11-hepatitis-a\|Hepatitis A]] |
| 12 | Disentri Basier & Amuba | gi-usus | [[12-disentri\|Disentri]] |
| 13 | Hemoroid Grade 1-2 | gi-usus | [[13-hemoroid\|Hemoroid]] |

#### Level 3A — Diagnosis + terapi awal elektif + rujuk (10 file)

| No | Penyakit | Kategori | Link |
|---|---|---|---|
| 14 | Glositis | gi-oral | [[14-glositis\|Glositis]] |
| 15 | Esofagitis Refluks | gi-esofagus | [[15-esofagitis-refluks\|Esofagitis Refluks]] |
| 16 | Ulkus Gaster & Duodenum | gi-gastroduodenum | [[16-ulkus-gaster-duodenum\|Ulkus Peptikum]] |
| 17 | Malabsorbsi | gi-usus | [[17-malabsorbsi\|Malabsorbsi]] |
| 18 | Hepatitis B | gi-hepar | [[18-hepatitis-b\|Hepatitis B]] |
| 19 | Perlemakan Hepar (NAFLD) | gi-hepar | [[19-perlemakan-hepar\|Perlemakan Hepar]] |
| 20 | Divertikulosis & Divertikulitis | gi-usus | [[20-divertikulosis-divertikulitis\|Divertikulosis]] |
| 21 | Kolitis | gi-usus | [[21-kolitis\|Kolitis]] |
| 22 | Irritable Bowel Syndrome | gi-usus | [[22-irritable-bowel-syndrome\|IBS]] |
| 23 | Proktitis | gi-usus | [[23-proktitis\|Proktitis]] |

#### Level 3B — Diagnosis + stabilisasi kedaruratan + rujuk emergensi (4 file)

| No | Penyakit | Kategori | Link |
|---|---|---|---|
| 24 | Lesi Korosif Esofagus | gi-esofagus | [[24-lesi-korosif-pada-esofagus\|Lesi Korosif]] |
| 25 | Botulisme | gi-usus | [[25-botulisme\|Botulisme]] |
| 26 | Kolesistitis Akut | gi-biliar | [[26-kolesistitis\|Kolesistitis]] |
| 27 | Perdarahan Gastrointestinal | gi-usus | [[27-perdarahan-gastrointestinal\|Perdarahan GI]] |

#### Level 2 — Diagnosis + rujuk (20 file)

| No | Penyakit | Kategori | Link |
|---|---|---|---|
| 28 | Leukoplakia | gi-oral | [[28-leukoplakia\|Leukoplakia]] |
| 29 | Akalasia | gi-esofagus | [[29-akalasia\|Akalasia]] |
| 30 | Varises Esofagus | gi-esofagus | [[30-varises-esofagus\|Varises Esofagus]] |
| 31 | Stenosis Pilorik | gi-gastroduodenum | [[31-stenosis-pilorik\|Stenosis Pilorik]] |
| 32 | Atresia Intestinal | gi-usus | [[32-atresia-intestinal\|Atresia Intestinal]] |
| 33 | Divertikulum Meckel | gi-usus | [[33-divertikulum-meckel\|Divertikulum Meckel]] |
| 34 | Fistula Umbilikal/Omphalocoele/Gastroschisis | gi-usus | [[34-fistula-umbilikal-omphalocoele-gastroschisis\|Defek Dinding Abdomen]] |
| 35 | Ileus | gi-usus | [[35-ileus\|Ileus]] |
| 36 | Hepatitis C | gi-hepar | [[36-hepatitis-c\|Hepatitis C]] |
| 37 | Sirosis Hepatis | gi-hepar | [[37-sirosis-hepatis\|Sirosis Hepatis]] |
| 38 | Gagal Hepar | gi-hepar | [[38-gagal-hepar\|Gagal Hepar]] |
| 39 | Neoplasma Hepar (HCC) | gi-hepar | [[39-neoplasma-hepar\|Neoplasma Hepar]] |
| 40 | Kolelitiasis | gi-biliar | [[40-kolelitiasis\|Kolelitiasis]] |
| 41 | Empiema & Hidrops Kandung Empedu | gi-biliar | [[41-empiema-dan-hidrops-kandung-empedu\|Empiema/Hidrops]] |
| 42 | Atresia Biliaris | gi-biliar | [[42-atresia-biliaris\|Atresia Biliaris]] |
| 43 | Pankreatitis | gi-pankreas | [[43-pankreatitis\|Pankreatitis]] |
| 44 | Karsinoma Pankreas | gi-pankreas | [[44-karsinoma-pankreas\|Karsinoma Pankreas]] |
| 45 | Polip & Adenoma | gi-neoplasma | [[45-polip-adenoma\|Polip/Adenoma]] |
| 46 | Karsinoma Kolon | gi-neoplasma | [[46-karsinoma-kolon\|Karsinoma Kolon]] |
| 47 | Limfoma | gi-neoplasma | [[47-limfoma\|Limfoma]] |

#### Level 1 — Aware & rujuk (2 file)

| No | Penyakit | Kategori | Link |
|---|---|---|---|
| 48 | Penyakit Crohn | gi-usus | [[48-penyakit-crohn\|Penyakit Crohn]] |
| 49 | Kolitis Ulseratif | gi-usus | [[49-kolitis-ulseratif\|Kolitis Ulseratif]] |

---

### 🔴 Endokrin, Metabolik, Nutrisi (61 file, no. 50-110 + 102b)

#### Level 4A — Wajib diagnosis + tuntas tangani sendiri (13 file)

| No | Penyakit | Kategori | Link |
|---|---|---|---|
| 50 | Diabetes Melitus Tipe 2 | dm | [[50-diabetes-melitus-tipe-2\|DM Tipe 2]] |
| 51 | Hipoglikemia Ringan | dm | [[51-hipoglikemia-ringan\|Hipoglikemia Ringan]] |
| 52 | Skrofuloderma | infeksi | [[52-skrofuloderma\|Skrofuloderma]] |
| 53 | Defisiensi Mineral | metabolik | [[53-defisiensi-mineral\|Defisiensi Mineral]] |
| 54 | Dislipidemia | metabolik | [[54-dislipidemia\|Dislipidemia]] |
| 55 | Hiperurisemia (Gout) | metabolik | [[55-hiperurisemia\|Hiperurisemia]] |
| 56 | Obesitas | metabolik | [[56-obesitas\|Obesitas]] |
| 57 | Anemia Defisiensi Besi | anemia | [[57-anemia-defisiensi-besi\|Anemia Defisiensi Besi]] |
| 58 | Limfadenitis | infeksi | [[58-limfadenitis\|Limfadenitis]] |
| 59 | Demam Dengue (DHF) | infeksi | [[59-demam-dengue\|DHF]] |
| 60 | Malaria | infeksi | [[60-malaria\|Malaria]] |
| 61 | Leptospirosis | infeksi | [[61-leptospirosis\|Leptospirosis]] |
| 62 | Reaksi Anafilaktik | infeksi | [[62-reaksi-anafilaktik\|Reaksi Anafilaktik]] |

#### Level 3A — Diagnosis + terapi awal elektif + rujuk (11 file)

| No | Penyakit | Kategori | Link |
|---|---|---|---|
| 63 | Diabetes Melitus Tipe Lain | dm | [[63-diabetes-melitus-tipe-lain\|DM Tipe Lain]] |
| 64 | Hipoparatiroid | paratiroid | [[64-hipoparatiroid\|Hipoparatiroid]] |
| 65 | Hipertiroid | tiroid | [[65-hipertiroid\|Hipertiroid]] |
| 66 | Goiter | tiroid | [[66-goiter\|Goiter]] |
| 67 | Anemia Hemolitik | anemia | [[67-anemia-hemolitik\|Anemia Hemolitik]] |
| 68 | Anemia Makrositik | anemia | [[68-anemia-makrositik\|Anemia Makrositik]] |
| 69 | Limfadenopati | infeksi | [[69-limfadenopati\|Limfadenopati]] |
| 70 | Toksoplasmosis | infeksi | [[70-toksoplasmosis\|Toksoplasmosis]] |
| 71 | Lupus Eritematosus Sistemik | imunologi | [[71-lupus-eritematosus-sistemik\|LES]] |
| 72 | Polimialgia Reumatik | imunologi | [[72-polimialgia-reumatik\|Polimialgia Reumatik]] |
| 73 | Artritis Reumatoid | imunologi | [[73-artritis-reumatoid\|Artritis Reumatoid]] |

#### Level 3B — Kedaruratan endokrin (10 file)

| No | Penyakit | Kategori | Link |
|---|---|---|---|
| 74 | Ketoasidosis Diabetikum | dm | [[74-ketoasidosis-diabetikum\|KAD]] |
| 75 | Hiperglikemi Hiperosmolar (HHS) | dm | [[75-hiperglikemi-hiperosmolar\|HHS]] |
| 76 | Hipoglikemia Berat | dm | [[76-hipoglikemia-berat\|Hipoglikemia Berat]] |
| 77 | Krisis Tirotoksikosis | tiroid | [[77-tirotoksikosis\|Krisis Tirotoksikosis]] |
| 78 | Cushing's Disease | adrenal | [[78-cushings-disease\|Cushing's Disease]] |
| 79 | Krisis Adrenal | adrenal | [[79-krisis-adrenal\|Krisis Adrenal]] |
| 80 | Sindrom Metabolik | metabolik | [[80-sindrom-metabolik\|Sindrom Metabolik]] |
| 81 | Bakteremia | infeksi | [[81-bakteremia\|Bakteremia]] |
| 82 | Dengue Shock Syndrome | infeksi | [[82-dengue-shock-syndrome\|DSS]] |
| 83 | Sepsis | infeksi | [[83-sepsis\|Sepsis]] |

#### Level 2 — Diagnosis + rujuk (18 file)

| No | Penyakit | Kategori | Link |
|---|---|---|---|
| 84 | Inkompatibilitas Darah | anemia | [[84-inkompatibilitas-darah\|Inkompatibilitas Darah]] |
| 85 | Hipotiroid | tiroid | [[85-hipotiroid\|Hipotiroid]] |
| 86 | Tiroiditis | tiroid | [[86-tiroiditis\|Tiroiditis]] |
| 87 | Hipogonadisme | hipofisis | [[87-hipogonadisme\|Hipogonadisme]] |
| 88 | Adenoma Tiroid | tiroid | [[88-adenoma-tiroid\|Adenoma Tiroid]] |
| 89 | Karsinoma Tiroid | tiroid | [[89-karsinoma-tiroid\|Karsinoma Tiroid]] |
| 90 | Anemia Aplastik | anemia | [[90-anemia-aplastik\|Anemia Aplastik]] |
| 91 | Anemia Megaloblastik | anemia | [[91-anemia-megaloblastik\|Anemia Megaloblastik]] |
| 92 | Hemoglobinopati (Thalasemia, Sickle Cell) | anemia | [[92-hemoglobinopati\|Hemoglobinopati]] |
| 93 | Polisitemia | anemia | [[93-polisitemia\|Polisitemia]] |
| 94 | Gangguan Pembekuan Darah | anemia | [[94-gangguan-pembekuan-darah\|Gangguan Pembekuan]] |
| 95 | DIC | anemia | [[95-dic\|DIC]] |
| 96 | Agranulositosis | anemia | [[96-agranulositosis\|Agranulositosis]] |
| 97 | Inkompatibilitas Golongan Darah | anemia | [[97-inkompatibilitas-golongan-darah\|Inkompatibilitas Golongan Darah]] |
| 98 | Leukemia Akut & Kronik | anemia | [[98-leukemia\|Leukemia]] |
| 99 | Leishmaniasis & Tripanosomiasis | infeksi | [[99-leishmaniasis-dan-tripanosomiasis\|Leishmaniasis/Tripanosomiasis]] |
| 100 | Eritema Multiforme (SJS, TEN) | imunologi | [[100-eritema-multiformis\|Eritema Multiforme]] |
| 101 | Imunodefisiensi | imunologi | [[101-imunodefisiensi\|Imunodefisiensi]] |

#### Level 1 — Aware & rujuk (9 file)

| No | Penyakit | Kategori | Link |
|---|---|---|---|
| 102b | Diabetes Insipidus | hipofisis | [[102b-diabetes-insipidus\|Diabetes Insipidus]] |
| 103 | Hiperparatiroid | tiroid | [[103-hiperparatiroid\|Hiperparatiroid]] |
| 104 | Addison's Disease | adrenal | [[104-addisons-disease\|Addison's Disease]] |
| 105 | Prolaktinemia | hipofisis | [[105-prolaktinemia\|Prolaktinemia]] |
| 106 | Porfiria | metabolik | [[106-porfiria\|Porfiria]] |
| 107 | Timoma | onkologi | [[107-timoma\|Timoma]] |
| 108 | Limfoma non-Hodgkin & Hodgkin | onkologi | [[108-limfoma-non-hodgkin-hodgkin\|Limfoma NHL/HL]] |
| 109 | Mieloma Multipel | onkologi | [[109-mieloma-multipel\|Mieloma Multipel]] |
| 110 | Poliarteritis Nodosa | imunologi | [[110-poliarteritis-nodosa\|Poliarteritis Nodosa]] |

**File bonus (komplikasi DM, bukan no. modul)**:
- [[102-penyakit-ginjal-diabetik|Penyakit Ginjal Diabetik]] — komplikasi DM

---

### 🔴 Saraf (8 file, no. 111-118)

| No | Penyakit | Level | Link |
|---|---|---|---|
| 111 | HIV/AIDS Tanpa Komplikasi | 4A | [[111-hiv-aids-tanpa-komplikasi\|HIV/AIDS]] |
| 112 | AIDS dengan Komplikasi | 3A | [[112-aids-dengan-komplikasi\|AIDS dengan Komplikasi]] |
| 113 | Referred Pain | 3A | [[113-referred-pain\|Referred Pain]] |
| 114 | Neuropati | 3A | [[114-neuropati\|Neuropati]] |
| 115 | Rabies | 3B | [[115-rabies\|Rabies]] |
| 116 | Ensefalopati | 3B | [[116-ensefalopati\|Ensefalopati]] |
| 117 | Ensefalopati Hipertensi | 3B | [[117-ensefalopati-hipertensi\|Ensefalopati Hipertensi]] |
| 118 | Toksoplasmosis Serebral | 2 | [[118-toksoplasmosis-serebral\|Toksoplasmosis Serebral]] |

---

### 🔴 Kardiovaskuler (5 file, no. 119-123)

| No | Penyakit | Level | Link |
|---|---|---|---|
| 119 | Hipertensi Esensial | 4A | [[119-hipertensi-esensial\|Hipertensi Esensial]] |
| 120 | Hipertensi Sekunder | 3A | [[120-hipertensi-sekunder\|Hipertensi Sekunder]] |
| 121 | Limfangitis | 3A | [[121-limfangitis\|Limfangitis]] |
| 122 | Limfadema | 3A | [[122-limfadema\|Limfadema]] |
| 123 | Syok | 3B | [[123-syok\|Syok]] |

---

### 🔴 Muskuloskeletal (7 file, no. 124-131)

| No | Penyakit | Level | Link |
|---|---|---|---|
| 124 | Penyakit Cacing Tambang | 4A | [[124-penyakit-cacing-tambang\|Cacing Tambang]] |
| 125 | Strongiloidiasis | 4A | [[125-strongiloidiasis\|Strongiloidiasis]] |
| 126 | Askariasis | 4A | [[126-askariasis\|Askariasis]] |
| 127 | Skistosomiasis | 4A | [[127-skistosomiasis\|Skistosomiasis]] |
| 128 | Taeniasis | 4A | [[128-taeniasis\|Taeniasis]] |
| 129 | Osteoporosis | 3A | [[129-osteoporosis\|Osteoporosis]] |
| 130 | Artritis & Osteoarthritis | 3A | [[130-artritis-osteoarthritis\|Osteoarthritis]] |
| 131 | Pes | 1 | [[131-pes\|Pes]] |

---

## 🩺 Daftar Lengkap Keterampilan (53 file)

### Sistem Respirasi (2 file)

| No | Keterampilan | Level | Link |
|---|---|---|---|
| 1 | Palpasi Kelenjar Tiroid | 4A | [[01-palpasi-kelenjar-tiroid\|Palpasi Tiroid]] |
| 2 | Oesophagoscopy | 2 | [[02-oesophagoscopy\|Oesophagoscopy]] |

### Sistem Gastrointestinal (14 file)

| No | Keterampilan | Level | Link |
|---|---|---|---|
| 3 | Inspeksi Bibir & Kavitas Oral | 4A | [[03-inspeksi-bibir-dan-kavitas-oral\|Inspeksi Oral]] |
| 4 | Inspeksi Abdomen | 4A | [[04-inspeksi-abdomen\|Inspeksi Abdomen]] |
| 5 | Inspeksi Lipat Paha/Inguinal | 4A | [[05-inspeksi-lipat-paha-saat-tekanan-abdomen-meningkat\|Inspeksi Inguinal]] |
| 6 | Palpasi Abdomen | 4A | [[06-palpasi-abdomen\|Palpasi Abdomen]] |
| 7 | Perkusi (Pekak Hati & Traube) | 4A | [[07-perkusi-pekak-hati-dan-area-traube\|Perkusi Hepar]] |
| 8 | Shifting Dullness | 4A | [[08-pemeriksaan-pekak-beralih-shifting-dullness\|Shifting Dullness]] |
| 9 | Fluid Thrill | 4A | [[09-pemeriksaan-undulasi-fluid-thrill\|Fluid Thrill]] |
| 10 | Pemasangan NGT | 4A | [[10-pemasangan-pipa-nasogastrik-ngt\|NGT]] |
| 11 | Nasogastric Suction | 4A | [[11-nasogastric-suction\|NGT Suction]] |
| 12 | Enema | 4A | [[12-enema\|Enema]] |
| 13 | Pengambilan Cairan Asites | 3 | [[13-pengambilan-cairan-asites\|Parasentesis]] |
| 14 | Endoskopi | 2 | [[14-endoskopi\|Endoskopi]] |
| 15 | Endoskopi Lambung | 2 | [[15-endoskopi-lambung\|Gastroskopi]] |
| 16 | Biopsi Hepar | 1 | [[16-biopsi-hepar\|Biopsi Hepar]] |

### Sistem Ginjal & Saluran Kemih (8 file)

| No | Keterampilan | Level | Link |
|---|---|---|---|
| 17 | Pemeriksaan Bimanual Ginjal | 4A | [[17-pemeriksaan-bimanual-ginjal\|Bimanual Ginjal]] |
| 18 | Nyeri Ketok Ginjal (CVAT) | 4A | [[18-pemeriksaan-nyeri-ketok-ginjal\|CVAT]] |
| 19 | Perkusi Kandung Kemih | 4A | [[19-perkusi-kandung-kemih\|Perkusi Bladder]] |
| 20 | Clean Intermittent Catheterization | 3 | [[20-clean-intermittent-catheterization\|CIC]] |
| 21 | Dialisis Ginjal | 2 | [[21-dialisis-ginjal\|Dialisis]] |
| 22 | Uroflowmetri | 1 | [[22-uroflowmetri\|Uroflowmetri]] |
| 23 | Micturating Cystography | 1 | [[23-micturating-cystography\|MCUG]] |
| 24 | Pemeriksaan Urodinamik | 1 | [[24-pemeriksaan-urodinamik\|Urodinamik]] |

### Sistem Endokrin (7 file)

| No | Keterampilan | Level | Link |
|---|---|---|---|
| 25 | Penilaian Status Gizi | 4A | [[25-penilaian-status-gizi\|Status Gizi]] |
| 26 | Penilaian Kelenjar Tiroid | 4A | [[26-penilaian-kelenjar-tiroid\|Penilaian Tiroid]] |
| 27 | Pengaturan Diet | 4A | [[27-pengaturan-diet\|Diet]] |
| 28 | Penatalaksanaan DM Tanpa Komplikasi | 4A | [[28-penatalaksanaan-dm-tanpa-komplikasi\|Manajemen DM]] |
| 29 | Pemberian Insulin DM | 4A | [[29-pemberian-insulin-dm-tanpa-komplikasi\|Insulin]] |
| 30 | POCT Gula Darah | 4A | [[30-pemeriksaan-gula-darah-poct\|POCT]] |
| 31 | Anamnesis & Konseling Endokrin | 4A | [[31-anamnesis-konseling-gangguan-metabolisme-endokrin\|Konseling Endokrin]] |

### Sistem Hematologi & Imunologi (6 file)

| No | Keterampilan | Level | Link |
|---|---|---|---|
| 32 | Palpasi Kelenjar Limfe | 4A | [[32-palpasi-kelenjar-limfe\|Palpasi KGB]] |
| 33 | Permintaan Hematologi Lengkap | 4A | [[33-permintaan-pemeriksaan-hematologi-lengkap\|Hematologi Lengkap]] |
| 34 | Permintaan Imunologi | 4A | [[34-permintaan-pemeriksaan-imunologi\|Imunologi]] |
| 35 | Skin Test | 4A | [[35-skin-test-sebelum-pemberian-obat-injeksi\|Skin Test]] |
| 36 | Konseling Anemia/Thalasemia/HIV | 4A | [[36-anamnesis-konseling-anemia-thalasemia-hiv\|Konseling Anemia/HIV]] |
| 37 | Penentuan Indikasi & Jenis Transfusi | 4A | [[37-penentuan-indikasi-dan-jenis-transfusi\|Transfusi]] |

### Lain-lain (16 file)

| No | Keterampilan | Level | Link |
|---|---|---|---|
| 38 | Penilaian Keadaan Umum | 4A | [[38-penilaian-keadaan-umum\|Keadaan Umum]] |
| 39 | Penilaian Antropometri (Habitus & Postur) | 4A | [[39-penilaian-antropometri-habitus-postur\|Antropometri]] |
| 40 | Penilaian Kesadaran | 4A | [[40-penilaian-kesadaran\|Kesadaran]] |
| 41 | Punksi Vena | 4A | [[41-punksi-vena\|Punksi Vena]] |
| 42 | Finger Prick | 4A | [[42-finger-prick\|Finger Prick]] |
| 43 | Interpretasi X-ray Foto Polos | 4A | [[43-permintaan-interpretasi-x-ray-foto-polos\|X-ray Polos]] |
| 44 | Menasehati Pasien Gaya Hidup | 4A | [[44-menasehati-pasien-gaya-hidup\|Konseling Gaya Hidup]] |
| 45 | Peresepan Rasional | 4A | [[45-peresepan-rasional\|Peresepan]] |
| 46 | Injeksi (ID/SC/IV/IM) | 4A | [[46-injeksi-berbagai-jenis\|Injeksi]] |
| 47 | Turgor Kulit (Dehidrasi) | 4A | [[47-pemeriksaan-turgor-kulit-dehidrasi\|Turgor Kulit]] |
| 48 | Menyusun Rencana Manajemen | 4A | [[48-menyusun-rencana-manajemen-kesehatan\|Rencana Manajemen]] |
| 49 | Konsultasi Terapi | 4A | [[49-konsultasi-terapi\|Konsultasi Terapi]] |
| 50 | Komunikasi Sejawat & Rujukan | 4A | [[50-komunikasi-sejawat-rujukan-konsultasi\|Komunikasi SBAR]] |
| 51 | Menulis Rekam Medik | 4A | [[51-menulis-rekam-medik-pelaporan\|Rekam Medik]] |
| 52 | Punksi Arteri | 3 | [[52-punksi-arteri\|Punksi Arteri]] |
| 53 | Interpretasi X-ray Kontras | 3 | [[53-permintaan-interpretasi-x-ray-dengan-kontras\|X-ray Kontras]] |

---

## 🚨 Kedaruratan IPD — Wajib Hafal

> [!warning] Top Kedaruratan yang Sering Muncul di UGD/OSLER

| Penyakit | Tanda Kunci | Tindakan Awal | Link |
|---|---|---|---|
| **Sepsis** | qSOFA ≥2, laktat >2 | Hour-1 bundle: kultur + AB + cairan 30 mL/kg | [[83-sepsis\|Sepsis]] |
| **Syok Septik** | Hipotensi refrakter cairan | Norepinefrin + ICU | [[123-syok\|Syok]] |
| **KAD** | Gula >250 + pH <7.3 + HCO3 <15 | Cairan + insulin + K | [[74-ketoasidosis-diabetikum\|KAD]] |
| **HHS** | Gula >600 + osmol >320 | Cairan AGRESIF (lebih penting dari insulin) | [[75-hiperglikemi-hiperosmolar\|HHS]] |
| **Hipoglikemia Berat** | Gula <54 + gangguan kesadaran | Glukagon 1 mg IM atau D25% IV | [[76-hipoglikemia-berat\|Hipoglikemia Berat]] |
| **Krisis Adrenal** | Hipotensi + hiponatremia + hiperkalemia | Hidrokortison 100 mg IV + NS | [[79-krisis-adrenal\|Krisis Adrenal]] |
| **Krisis Tirotoksikosis** | Demam >40 + takikardia + CNS | Beta-blocker → PTU → iodine → steroid | [[77-tirotoksikosis\|Krisis Tirotoksikosis]] |
| **Anafilaksis** | Onset cepat + 2 sistem organ | Epinefrin 0.3-0.5 mg IM anterolateral paha | [[62-reaksi-anafilaktik\|Anafilaksis]] |
| **DHF Grade III-IV** | Hipotensi + narrow pulse pressure | Bolus 10-20 mL/kg NS | [[82-dengue-shock-syndrome\|DSS]] |
| **Perdarahan GI Masif** | Hematemesis + syok | 2 IV line + PPI + transfusi | [[27-perdarahan-gastrointestinal\|Perdarahan GI]] |
| **Ensefalopati Hipertensi** | TD >220/140 + neuro | Lower TD pelan (20-25% dalam 1-2 jam) | [[117-ensefalopati-hipertensi\|Ensefalopati HT]] |
| **Kolesistitis Akut Berat** | Murphy + demam + leukositosis | Antibiotik IV + kolesistektomi emergensi | [[26-kolesistitis\|Kolesistitis]] |
| **Perforasi GI** | Nyeri akut + free air | Surgery emergensi | [[27-perdarahan-gastrointestinal\|Perdarahan GI]] |
| **Status Epileptikus** | Kejang >5 menit | Lorazepam 4 mg IV | [[116-ensefalopati\|Ensefalopati]] |
| **Tension Pneumothorax** | Tracheal deviation + hipotensi | Dekompresi segera (IV line 2nd ICS) | [[123-syok\|Syok]] |

---

## 🎯 Top 10 Penyakit Sering Keluar di Ujian (OSLER/MCQ)

1. **DM Tipe 2** — [[50-diabetes-melitus-tipe-2|DM]] — kriteria diagnosis, algoritma tatalaksana, target
2. **DHF** — [[59-demam-dengue|DHF]] — fase kritis (demam turun bukan sembuh), Plan A/B/C WHO
3. **Demam Tifoid** — [[07-demam-tifoid|Tifoid]] — lidah tifoid, bradikardia relatif, Widal warning
4. **Sepsis & Syok Septik** — [[83-sepsis|Sepsis]] — Hour-1 bundle, laktat, vasopressor
5. **Pneumonia** — [[111-hiv-aids-tanpa-komplikasi|HIV (PCP)]] — CURB-65, empirik antibiotik
6. **KAD** — [[74-ketoasidosis-diabetikum|KAD]] — triad, anion gap, K management
7. **CHF** — [[119-hipertensi-esensial|Hipertensi (KVD komorbid)]] — NYHA class, gallop S3
8. **Sirosis + Asites** — [[37-sirosis-hepatis|Sirosis]] — Child-Pugh, SBP, shifting dullness
9. **Anemia Defisiensi Besi** — [[57-anemia-defisiensi-besi|ADB]] — MCV, ferritin, suplemen Fe
10. **TB Paru** — [[111-hiv-aids-tanpa-komplikasi|HIV ko-infeksi]] — BTA, GeneXpert, OAT

## 🩺 Top 10 Keterampilan Sering di DOPS/Mini-CEX

1. **Palpasi Abdomen** — [[06-palpasi-abdomen|Palpasi]] — Murphy, McBurney, Rovsing, hepar, lien
2. **Punksi Vena** — [[41-punksi-vena|Punksi Vena]] — order of draw, tourniquet <1 min
3. **Injeksi IM** — [[46-injeksi-berbagai-jenis|Injeksi]] — Z-track, deltoid/vastus lateralis
4. **POCT Gula Darah** — [[30-pemeriksaan-gula-darah-poct|POCT]] — finger prick lateral
5. **NGT Placement** — [[10-pemasangan-pipa-nasogastrik-ngt|NGT]] — NEX measurement, verifikasi
6. **Penilaian Kesadaran** — [[40-penilaian-kesadaran|GCS]] — E4V5M6, AVPU
7. **Palpasi KGB** — [[32-palpasi-kelenjar-limfe|KGB]] — Virchow, karakteristik alarm
8. **Pemeriksaan Tiroid** — [[26-penilaian-kelenjar-tiroid|Tiroid]] — grading WHO, Pemberton
9. **CXR Interpretation** — [[43-permintaan-interpretasi-x-ray-foto-polos|CXR]] — ABCDEFG
10. **Peresepan Rasional** — [[45-peresepan-rasional|Resep]] — 5R, generik, singkatan dilarang

---

## 📋 Roadmap Belajar Stase IPD 8 Minggu

> [!tip] Strategi Belajar Berdasarkan Timeline

### Minggu 1-2: Orientasi & Penyakit Level 4A Prioritas
- **Fokus**: DM, Hipertensi, DHF, Tifoid, Pneumonia
- **Keterampilan**: Pemeriksaan fisik dasar (head-to-toe, palpasi abdomen, punksi vena)
- **Aktivitas**: Mulai jaga UGD + bangsal, logbook mulai
- **Target capaian**: 3-5 kasus level 4A

### Minggu 3-4: Penyakit Level 4A Lanjutan + Journal Reading
- **Fokus**: Hepatitis A/B, Gastroenteritis, Anemia, Malaria, Leptospirosis
- **Keterampilan**: NGT, POCT, injeksi, EKG dasar
- **Aktivitas**: Jaga UGD/bangsal, Journal Reading (10% bobot - minggu 2-4)
- **Target capaian**: 8-10 kasus level 4A

### Minggu 5: Penyakit Level 3A + Referat + DOPS #1
- **Fokus**: Hepatitis B kronik, Hipertiroid, LES, AR, Osteoporosis
- **Keterampilan**: Pemeriksaan tiroid, palpasi KGB, skin test
- **Aktivitas**: Referat (10% - minggu 5-6), Mini-CEX #1, DOPS #1 (5-7 minggu)
- **Target capaian**: 12-15 kasus

### Minggu 6: Penyakit Level 3B (Kedaruratan) + Mini-CEX #2
- **Fokus**: KAD, HHS, Sepsis, Perdarahan GI, Anafilaksis
- **Keterampilan**: Punksi arteri (AGD), resusitasi
- **Aktivitas**: Referat selesai, Mini-CEX #2, DOPS #2
- **Target capaian**: 18-20 kasus

### Minggu 7: Refleksi Kasus + OSLER Mulai
- **Fokus**: Review semua kasus, fokus kedaruratan
- **Keterampilan**: Refinemen DOPS, simulasi OSLER
- **Aktivitas**: Refleksi Kasus (10% - minggu 7), OSLER mulai (30% - minggu 7-8)
- **Target capaian**: 20-25 kasus

### Minggu 8: OSLER + MCQ + Logbook Final
- **Fokus**: Final review, simulasi MCQ
- **Keterampilan**: Semua siap
- **Aktivitas**: OSLER (30%), MCQ pre-durante-post (10%), Logbook final (10%)
- **Target capaian**: 25-30 kasus total (minimum sesuai modul)

---

## 📊 Metode Penilaian IPD (Bobot & Timing)

| Metode | Penguji | Bobot | Minggu | Format |
|---|---|---|---|---|
| **Referat** | FK | 10% | 5-6 | Karya tulis ilmiah kasus |
| **Jurnal Reading** | RS | 10% | 2-4 | Presentasi jurnal kelompok |
| **Refleksi Kasus** | FK | 10% | 7 | Laporan kasus + refleksi |
| **MCQ pre-durante-post** | FK | 10% | 8 | CBT/PBT |
| **Mini-CEX (2x)** | RS | 10% | 5-7 | Observasi interaksi pasien |
| **OSLER** | RS | 30% | 7-8 | Pemeriksaan pasien 1 jam + 10-15 pertanyaan |
| **DOPS (2x)** | RS | 10% | 5-7 | Observasi prosedural |
| **Logbook** | RS | 10% | 1-8 | Portofolio capaian kasus + keterampilan |
| | | **100%** | | |

### Konversi Nilai
| Huruf | Bobot | Rentang | Status |
|---|---|---|---|
| A | 4.00 | 81-100 | Lulus |
| B+ | 3.50 | 76-80 | Lulus |
| B | 3.00 | 71-75 | Lulus |
| C+ | 2.50 | 66-70 | Tidak Lulus |
| C | 2.00 | 61-65 | Tidak Lulus |
| D | 1.00 | 51-60 | Tidak Lulus (ulang ½ stase) |
| E | 0 | <50 | Tidak Lulus (ulang stase penuh) |

> [!warning] Remidi
> - Nilai C atau C+ → remidi maks 2x (departemen + akhir rotasi)
> - Nilai D → ulang separuh stase + ujian akhir departemen
> - Nilai E → ulang kepaniteraan klinik penuh + semua tahapan penilaian
> - Nilai max remidi = B

---

## 🧮 Quick Lab Reference

### Hematologi

| Parameter | Normal Dewasa |
|---|---|
| Hb | P 12-15, L 13-17 g/dL |
| Hematokrit | P 36-46%, L 41-53% |
| Leukosit | 4.000-11.000/μL |
| Trombosit | 150.000-400.000/μL |
| MCV | 80-100 fL (mikro <80, makro >100) |
| MCH | 27-31 pg |
| MCHC | 32-36 g/dL |
| RDW | 11,5-14,5% |
| Retikulosit | 0,5-2,5% |
| ESR | P <20, L <15 mm/jam |
| PT | 11-13 detik |
| APTT | 25-35 detik |
| INR | 0,8-1,2 (terapi warfarin 2-3) |
| Fibrinogen | 200-400 mg/dL |
| D-dimer | <0,5 μg/mL |

### Kimia Klinis

| Parameter | Normal |
|---|---|
| Glukosa puasa | 70-100 mg/dL (DM ≥126) |
| HbA1c | <5,7% (prediabetes 5,7-6,4%, DM ≥6,5%) |
| Ureum | 15-40 mg/dL |
| Kreatinin | 0,6-1,2 mg/dL |
| eGFR | ≥90 mL/min/1,73m² |
| SGOT (AST) | 10-40 U/L |
| SGPT (ALT) | 7-56 U/L |
| ALP | 44-147 U/L |
| GGT | 9-48 U/L |
| Bilirubin total | 0,3-1,2 mg/dL |
| Bilirubin direk | <0,3 mg/dL |
| Albumin | 3,5-5,0 g/dL |
| Total protein | 6-8 g/dL |
| Kolesterol total | <200 mg/dL |
| LDL | <100 mg/dL |
| HDL | P >50, L >40 mg/dL |
| Trigliserida | <150 mg/dL |
| Na | 135-145 mmol/L |
| K | 3,5-5,0 mmol/L |
| Cl | 95-105 mmol/L |
| HCO3 | 22-26 mmol/L |
| Ca | 8,5-10,5 mg/dL |
| P | 2,5-4,5 mg/dL |
| Mg | 1,7-2,2 mg/dL |
| TSH | 0,4-4,0 mIU/L |
| FT4 | 0,8-1,8 ng/dL |
| Cortisol pagi | 5-25 μg/dL |
| Ferritin | P 15-150, L 15-200 ng/mL (ADB <15-30) |
| TIBC | 240-450 μg/dL (ADB tinggi) |
| Vitamin B12 | 200-900 pg/mL (defisiensi <200) |
| Asam folat | >3 ng/mL |
| LDH | 140-280 U/L |
| CK | P <145, L <171 U/L |
| Troponin I | <0,04 ng/mL (MI >0,4) |
| BNP | <100 pg/mL (CHF >400) |
| CRP | <5 mg/L |
| Procalcitonin | <0,5 ng/mL (bakteri >2) |
| Laktat | <2 mmol/L (sepsis >4) |

### Analisis Gas Darah (ABG)

| Parameter | Normal | Asidosis | Alkalosis |
|---|---|---|---|
| pH | 7,35-7,45 | <7,35 | >7,45 |
| PaCO2 | 35-45 mmHg | ↑ (resp) / ↓ (metab komp) | ↓ (resp) / ↑ (metab komp) |
| HCO3 | 22-26 mmol/L | ↓ (metab) / ↑ (resp komp) | ↑ (metab) / ↓ (resp komp) |
| PaO2 | 80-100 mmHg | <60 = failure type 1 | — |
| SaO2 | >95% | <90% signifikan | — |
| Base Excess | -2 to +2 | negatif (asidosis metab) | positif (alkalosis metab) |
| Laktat | <2 mmol/L | >4 = sepsis berat | — |

### Urinalisis

| Parameter | Normal |
|---|---|
| BJ | 1,003-1,030 |
| pH | 4,5-8,0 |
| Protein | <150 mg/hari |
| Glukosa | negatif |
| Keton | negatif |
| Darah | negatif |
| Leukosit | <5/HPF |
| Eritrosit | <3/HPF |
| ACR | <30 mg/g normal, 30-300 mikro, >300 makro |

---

## 🧮 Formula Klinis Penting

### Acid-Base & Elektrolit
- **Anion Gap**: Na - (Cl + HCO3). Normal 8-12. Tinggi: laktat, keton, toksin.
- **Anion Gap (corrected for albumin)**: AG + 2,5 × (4 - albumin).
- **A-a Gradient**: (FiO2 × 713) - PaCO2/0,8 - PaO2. Normal <15.
- **Winter's Formula**: expected PaCO2 = 1,5 × HCO3 + 8 ± 2 (asidosis metab).
- **Corrected Na (hiperglikemia)**: Na + 1,6 × (glukosa - 100)/100.
- **Free Water Deficit**: TBW × (Na - 140) / 140.
- **Osmolality serum**: 2Na + glukosa/18 + BUN/2,8.
- **Osmolar Gap**: measured - calculated. Normal <10.

### Ginjal
- **FENa**: (UNa × SCr) / (UCr × SNa) × 100. Prerenal <1%, intrinsik >2%.
- **CKD-EPI GFR**: estimasi GFR (paling akurat dewasa).
- **Cockcroft-Gault**: ((140-age) × weight) / (72 × SCr) × (0,85 if female).

### Kardiologi
- **MAP**: DBP + 1/3(SBP - DBP). Target ≥65.
- **Cardiac Output (CO)**: SV × HR. Normal 4-8 L/min.
- **Cardiac Index (CI)**: CO / BSA. Normal 2,5-4,0.
- **SVR**: 80 × (MAP - CVP) / CO.
- **P/F Ratio**: PaO2/FiO2. ARDS <300.
- **QTc**: QT / √(RR interval). Normal <440 ms (P), <460 ms (W).

### Endokrin
- **HbA1c ↔ Mean Glucose**: HbA1c (%) ≈ (mean glucose + 46,7) / 28,7.
- **BMI**: BB / TB² (m²). Asia: <18,5 kurus, 18,5-22,9 normal, 23-24,9 overweight, ≥25 obesitas.
- **BB idaman (Broca)**: (TB - 100) - 10%.
- **Kalori basal**: P 30 kal/kg, W 25 kal/kg.

---

## 📊 Skor & Klasifikasi Klinis

### Sepsis
- **qSOFA** (skrining): RR ≥22, altered mentation, SBP ≤100. ≥2 = sepsis suspected.
- **SOFA**: ≥2 = organ dysfunction.
- **Surviving Sepsis Hour-1 Bundle**: lactate → blood culture → AB broad-spectrum → 30 mL/kg crystalloid → vasopressor if MAP <65.

### Hipertensi
- **PERHI 2019**: Pre-hipertensi 120-139/80-89, Stage 1 140-159/90-99, Stage 2 ≥160/100.
- **ACC/AHA 2017**: Elevated 120-129/<80, Stage 1 130-139/80-89, Stage 2 ≥140/90.
- **JNC 8**: ≥60 thn atau DM/CKD → target <150/90; lainnya <140/90.

### Kardiologi
- **NYHA Class I-IV**: severity CHF.
- **Killip Class I-IV**: severity MI.
- **CHA₂DS₂-VASc**: stroke risk AF. ≥2 P, ≥1 W → antikoagulasi.
- **HAS-BLED**: bleeding risk antikoagulasi.

### GI
- **Glasgow-Blatchford Score**: pre-endoscopy risk (≥1 = need intervention).
- **Rockall Score**: post-endoscopy mortality.
- **Child-Pugh (A, B, C)**: severity sirosis (bilirubin, albumin, INR, ascites, encephalopathy).
- **MELD**: transplant priority sirosis.
- **Forrest Classification**: bleeding ulcer stigmata.
- **Balthazar CT Score**: severity pancreatitis.
- **Atlanta Classification**: acute pancreatitis.
- **Hinchey Classification**: diverticulitis perforation.

### Neurologi
- **NIHSS**: stroke severity (0-42).
- **GCS**: E(4) + V(5) + M(6) = 15. <13 = sedang-berat, <8 = koma.
- **Hunt-Hess Scale**: SAH severity.
- **Cambridge-Rockall**: upper GI bleed.

### Respirasi
- **CURB-65 / CRB-65**: pneumonia mortality. Confusion, Urea/BUN, RR, BP, Age ≥65.
- **BTS Score**: pneumonia severity.
- **Wells Score**: DVT/PE probability.
- **Berlin Criteria**: ARDS (mild/moderate/severe based on P/F ratio).

### Onkologi
- **TNM Staging**: Tumor, Node, Metastasis.
- **Ann Arbor**: lymphoma staging (I-IV, A/B symptoms).
- **BCLC**: HCC staging.
- **Durie-Salmon / R-ISS**: multiple myeloma staging.
- **Dukes / Astler-Coller**: colorectal cancer.
- **Gleason Score**: prostate cancer (1-10).
- **FIGO**: gynecological cancer staging.

### Reumatologi
- **ACR/EULAR 2010 RA**: ≥6 = RA.
- **ACR/EULAR 2019 SLE**: ≥10 + ANA positif = SLE.
- **Jones Criteria**: rheumatic fever (major + minor).
- **DAS28**: RA disease activity (remission <2,6).
- **Centor Criteria**: strep throat (≥4 = treat).

### Endokrin
- **Whipple Triad**: hipoglycemia symptoms + low glucose + relief with glucose.
- **Burch-Wartofsky Score**: thyroid storm (≥45 highly suggestive).
- **Karnofsky Performance Scale**: cancer performance status (0-100).

---

## 🚦 Algoritma Diagnosis Cepat

### Demam Akut

```
Demam akut (>38°C)
├── Sumber jelas (anamnesis/PF)?
│   ├── Ya → treat sumber
│   └── Tidak → cek tanda alarm
│       ├── Hipotensi (SBP <90) → sepsis → Hour-1 bundle
│       ├── Takipnea (RR ≥22) + altered mentation → qSOFA ≥2 → sepsis
│       ├── Petekie/purpura → meningococcemia → kedaruratan
│       └── Tanda lokal:
│           ├── Batuk + sesak → CXR → pneumonia
│           ├── Diare → feses → gastroenteritis/disentri
│           ├── Nyeri perut → USG/CX erect → appendicitis/perforation
│           ├── Nyeri kostovertebral → UTI/pyelonefritis
│           ├── Sakit kepala berat + neck stiffness → LP → meningitis
│           └── rash → eritema multiforme/dengue
```

### Sesak Napas Akut

```
Sesak napas akut
├── SpO2 <90%? → O2 + cari penyebab
├── CXR:
│   ├── Opasitas focal → pneumonia
│   ├── Bilateral opacities → pulmonary edema/ARDS
│   ├── Hiperlusensi + garis pleura → pneumothorax
│   ├── Blunting kostofrenikus → efusi pleura
│   └── Normal → consider PE, asthma, COPD
├── EKG → MI?
├── ABG → hipoksemia + hipercapnia? (type 2 respiratory failure)
├── BNP/NT-proBNP → CHF?
└── D-dimer + Wells → PE?
```

### Nyeri Perut Akut

```
Nyeri perut akut
├── Lokasi:
│   ├── Epigastrium → gastritis/ulkus/pankreatitis/MI
│   ├── RUQ → kolesistitis/kolelitiasis/hepatitis
│   ├── RLQ (McBurney) → appendicitis
│   ├── LLQ → divertikulitis/OV torsion
│   ├── Suprapubik → sistitis/retensi
│   └── Generalized → peritonitis/obstruksi/aneurisma
├── Tanda alarm:
│   ├── Demam + leukositosis → sumber infeksi
│   ├── Rebound tenderness + rigid → peritonitis → surgery
│   ├── Free air (X-ray erect) → perforasi → surgery
│   └── Shock → sepsis/perdarahan → resusitasi
├── Labs: DPL, CRP, amylase/lipase, LFT, BUN/Cr, β-hCG (wanita)
└── Imaging: USG (biliary), CT (pancreatitis, appendicitis)
```

### Hipertensi Emergensi

```
TD >180/120 + organ damage?
├── Ya → HIPERTENSI EMERGENSI (kedaruratan)
│   ├── Ensefalopati → IV nicardipine/labetalol
│   ├── Stroke → IV nicardipine (target MAP turun 15% dalam 1 jam)
│   ├── MI → IV nitrogliserin + beta-blocker
│   ├── CHF acute → IV nitrogliserin + loop diuretic
│   ├── Dissection aorta → IV esmolol/nicardipine (target SBP 100-120)
│   ├── Eklampsia → IV hydralazine + magnesium sulfate
│   └── Renal failure → IV nicardipine/clevidipine
└── Tidak → HIPERTENSI URGENSI (turunkan oral perlahan dalam 24-48 jam)
```

### Hipoglikemia

```
Gula <70 mg/dL + gejala
├── Sadar & bisa self-treat → ATURAN 15-15 (15 g karbohidrat, recheck 15 min)
├── Tidak sadar / tidak bisa self-treat → KEDARURATAN
│   ├── IV access available → D25% 50 mL IV atau D40% 25 mL IV
│   ├── Tidak ada IV access → Glukagon 1 mg IM/SC
│   └── Setelah sadar → karbohidrat oral + observasi 4-6 jam
└── Cari penyebab: obat (insulin/SU), skipped meal, aktivitas, sepsis, Addison
```

---

## 💊 Obat Esensial IPD — Quick Reference

### Antibiotik Empirik Berdasarkan Sindrom

| Sindrom | Organisme Umum | Antibiotik Empirik |
|---|---|---|
| **Pneumonia komunitas** | S. pneumoniae, H. influenzae, atipikal | Ceftriaxon 1-2g IV + Azitromisin 500mg IV/PO |
| **Pneumonia nosokomial** | Pseudomonas, Klebsiella, MRSA | Piperacillin-tazobactam 4.5g IV + Vancomycin 1g IV |
| **Sepsis (community)** | Beragam Gram+/- | Ceftriaxon 2g IV + Azitromisin 500mg (atau sesuai sumber) |
| **Sepsis (nosokomial)** | Pseudomonas, MRSA | Piperacillin-tazobactam + Vancomycin |
| **UTI tidak rumit** | E. coli | Nitrofurantoin 100mg 2x/hari 5 hari atau TMP-SMX DS 2x/hari 3 hari |
| **Pielonefritis** | E. coli, Klebsiella | Ceftriaxon 1g IV atau siprofloksasin 500mg 2x/hari PO |
| **Selulitis** | Strep, Staph (MSSA) | Dikloksasilin 500mg PO q6h atau cefaleksin |
| **Selulitis (MRSA curiga)** | MRSA | Clindamycin, TMP-SMX, atau vankomisin IV |
| **Meningitis bakteri** | S. pneumoniae, N. meningitidis | Ceftriaxon 2g IV + Vankomycin + Dexamethason |
| **Peritonitis SBP** | E. coli, Klebsiella, pneumokokus | Cefotaxime 2g IV q8h atau ceftriaxon 1g IV |
| **Kolangitis** | Gram-negatif, anaerob | Piperacillin-tazobactam + metronidazole |

### Antimalaria (Kemenkes 2021)
- **P. falciparum uncomplicated**: DHP (Dihydroartemisinin-Piperaquine) 3 hari
- **P. vivax/malariae**: Klorokuin 3 hari + Primaquine 14 hari (cegah relapse - cek G6PD dulu)
- **Malaria berat**: Artesunat IV 2.4 mg/kg hari 0, 1, 2, lalu 1x/hari

### OAT (Obat Anti Tuberkulosis)
- **Regimen standar**: 2HRZE/4H₃R₃ (2 bulan intensif + 4 bulan lanjutan)
- **H** = Isoniazid (5 mg/kg), **R** = Rifampisin (10 mg/kg), **Z** = Pirazinamid (25 mg/kg), **E** = Etambutol (15 mg/kg)

### ARV Lini Pertama Indonesia 2024
- **TDF + 3TC + DTG** (Tenofovir 300mg + Lamivudine 300mg + Dolutegravir 50mg) — 1x/hari
- Alternatif: TDF + 3TC + EFV (Efavirenz 600mg)

### Antihipertensi (PERHI 2019)
- **1st line**: CCB (amlodipin 5-10mg), ARB (valsartan 80-320mg), ACE-I (kaptopril 12.5-25mg)
- **Step-up**: A+C → A+C+D (tiazid)
- **Kombinasi yang baik**: ACE-I/ARB + CCB (paling efektif)
- **Hindari**: ACE-I + ARB, ACE-I/ARB + aliskiren

### Steroid (Emergency)
- **Hidrokortison**: Krisis adrenal 100mg IV bolus → 50mg IV q6h
- **Metilprednisolon**: Anafilaksis refrakter 1-2 mg/kg IV, severe asthma 60-125mg IV
- **Deksametason**: Cerebral edema 10mg IV loading → 4mg q6h, thyroid storm 2mg q6h

### Antikoagulan
- **Warfarin**: Vit K antagonist. INR target 2-3 (atau 2.5-3.5 untuk mechanical valve). Antidot: Vit K, PCC.
- **Heparin UFH**: 60-70 U/kg bolus, lalu 12-15 U/kg/h infusion. Antidot: protamin.
- **LMWH**: Enoxaparin 1 mg/kg SC 2x/hari (therapeutic), 40mg SC 1x/hari (prophylactic).
- **DOAC**: Rivaroxaban, Apixaban, Dabigatran (tergantung indikasi).

---

## 📚 Referensi Utama yang Dipakai Vault Ini

| Sumber | Edisi | Tahun | Konten |
|---|---|---|---|
| **Setiati S, dkk** | Buku Ajar Ilmu Penyakit Dalam Jilid I-III Ed VI | 2017 | Interna Publishing — referensi utama IPD Indonesia |
| **Jameson JL, dkk** | Harrison's Principles of Internal Medicine Ed 21 | 2022 | McGraw-Hill — referensi internasional |
| **Bickley LS, Szilagyi PG** | Bates' Guide to Physical Examination Ed 12 | 2017 | Wolters Kluwer — pemeriksaan fisik |
| **Swartz MH** | Textbook of Physical Diagnosis Ed 7 | 2014 | Elsevier Saunders |
| **Thomas J, Monaghan T** | Oxford Handbook of Clinical Examination | 2014 | Oxford University Press |
| **Douglas G, Nicol F, Robertson C** | Macleod's Clinical Examination Ed 14 | 2018 | Elsevier |
| **IDI** | Panduan Keterampilan Klinis Bagi Dokter di FKTP | 2017 | IDI |
| **Perkeni** | Konsensus Pengelolaan DM Tipe 2 di Indonesia | 2021 | Perkeni |
| **American Diabetes Association** | Standards of Medical Care in Diabetes | 2024 | Diabetes Care |
| **WHO** | Various guidelines (TB, malaria, dengue, sepsis, anaphylaxis) | 2024 | WHO |
| **Surviving Sepsis Campaign** | International Guidelines | 2021 | SCCM/ESICM |
| **KDIGO** | Clinical Practice Guideline for CKD | 2024 | KDIGO |
| **American Thyroid Association** | Guidelines | 2024 | ATA |
| **AASLD/EASL** | Hepatitis B/C, NAFLD guidelines | 2024 | AASLD/EASL |
| **Tokyo Guidelines** | Acute Cholangitis/Cholecystitis | 2018 | Tokyo Guidelines |
| **IAP/APA** | Acute Pancreatitis Guidelines | 2012/2019 | IAP/APA |
| **ACG/WGO** | Gastroenterology guidelines | 2024 | ACG/WGO |
| **NCCN** | Clinical Practice Guidelines in Oncology | 2024 | NCCN |
| **EULAR/ACR** | Rheumatology classification criteria | 2019-2024 | EULAR/ACR |
| **PERHI** | Hipertensi Indonesia Guidelines | 2019 | PERHI |
| **JNC 8 / ACC-AHA** | Hypertension Guidelines | 2014/2017 | JNC/ACC-AHA |
| **Kemenkes RI** | Pedoman Nasional (TB, DHF, HIV, Malaria) | 2022-2024 | Kemenkes RI |

---

## 🔗 Skrining & Pencegahan IPD

### Skrining Rutin Dewasa

| Skrining | Usia | Frekuensi | Link Terkait |
|---|---|---|---|
| **TD** | ≥18 | Tiap kunjungan | [[119-hipertensi-esensial\|Hipertensi]] |
| **BMI** | ≥18 | Tiap kunjungan | [[56-obesitas\|Obesitas]] |
| **Gula darah** | ≥40 atau ≥30 + risiko | Tahunan | [[50-diabetes-melitus-tipe-2\|DM]] |
| **Lipid profil** | ≥35 P, ≥45 W atau risiko | 5 tahun (atau tahunan bila abnormal) | [[54-dislipidemia\|Dislipidemia]] |
| **HIV** | 15-65 atau risiko | Sekali, lalu sesuai risiko | [[111-hiv-aids-tanpa-komplikasi\|HIV]] |
| **HBsAg** | Hamil, risk group | Sekali | [[18-hepatitis-b\|Hepatitis B]] |
| **HCV** | 18-69 atau risk group | Sekali | [[36-hepatitis-c\|Hepatitis C]] |
| **CXR** | TB kontak, risk group | Sesuai indikasi | [[111-hiv-aids-tanpa-komplikasi\|TB screening]] |
| **Kolonoskopi** | ≥45-50 | 10 tahun (atau FIT tahunan) | [[46-karsinoma-kolon\|Karsinoma Kolon]] |
| **Mammography** | W ≥40-50 | 2 tahun | — |
| **Pap smear** | W 25-65 | 3 tahun (atau HPV co-test 5 tahun) | — |
| **Bone densitometry (DEXA)** | W ≥65, L ≥70 atau risiko | 2-5 tahun | [[129-osteoporosis\|Osteoporosis]] |
| **Funduskopi** | DM, hipertensi | Tahunan | [[50-diabetes-melitus-tipe-2\|DM]] |
| **ACR (urine)** | DM, hipertensi | Tahunan | [[102-penyakit-ginjal-diabetik\|PGD]] |
| **eGFR** | DM, hipertensi, CKD | Tahunan | [[102-penyakit-ginjal-diabetik\|PGD]] |
| **AFP + USG hepar** | Sirosis, HBV kronik | 6 bulanan | [[39-neoplasma-hepar\|HCC]] |

### Vaksinasi Dewasa

| Vaksin | Indikasi | Jadwal |
|---|---|---|
| **Influenza** | Semua dewasa | Tahunan |
| **Tetanus-Diphteria (Td)** | Semua | Booster 10 tahun |
| **MMR** | Tak punya imunitas | 1-2 dosis |
| **Varicella** | Tak punya imunitas | 2 dosis |
| **HPV** | W 9-26, L 9-21 | 2-3 dosis |
| **Hepatitis B** | Tak punya imunitas, risk | 3 dosis (0, 1, 6 bulan) |
| **Hepatitis A** | Travel, risk | 2 dosis (0, 6 bulan) |
| **Pneumokokal** | ≥65 atau imunokompromais | PCV13 + PPSV23 |
| **Zoster** | ≥50 | 2 dosis Shingrix |
| **BCG** | Bayi (TB endemic) | Sekali |
| **COVID-19** | Semua | Sesuai guideline terkini |

---

## 🚦 Kriteria Rujukan Ringkas

### Rujukan Emergensi (UGD/ICU)
| Kondisi | Kriteria |
|---|---|
| Sepsis + syok | MAP <65 refrakter cairan |
| KAD/HHS | pH <6.9, HCO3 <5, atau tidak respons 4-6 jam |
| Perdarahan GI masif | Hematemesis + syok atau Hb <7 |
| Hipertensi emergensi | TD >180/120 + organ damage |
| Status epileptikus | Kejang >5 menit refrakter benzo |
| Tension pneumothorax | Tracheal deviation + hipotensi |
| Anafilaksis refrakter | Epinefrin 2x tidak respons |
| Stroke akut | Onset <4.5 jam (r-TPA candidate) |
| MI (STEMI) | ST elevation → PCI/thrombolisis |
| Peritonitis/perforasi | Free air + rigid abdomen |

### Rujukan Elektif (Poli Spesialis)
| Kondisi | Spesialis |
|---|---|
| Hipertensi sekunder | Nefrologi/Endokrin |
| Hipertiroid | Endokrin |
| IBD (Crohn, UC) | Gastroenterologi |
| Sirosis kompensasi baik | Hepatologi |
| Artritis Reumatoid baru | Reumatologi |
| Limfadenopati alarm | Hematologi/Onkologi |
| TB MDR | Paru (DOTS) |
| Kanker baru diagnosis | Onkologi |
| CKD stage 3+ | Nefrologi |
| Penyakit jantung koroner stabil | Kardiologi |

---

## 🎯 Tips Sukses Stase IPD

### Manajemen Waktu

> [!tip] Strategi Harian
> - **Pagi (07.00-08.00)**: Morning report — siap presentasi kasus semalam
> - **Pagi (08.00-12.00)**: Bangsal/Poliklinik — lakukan anamnesis & PF untuk kasus baru
> - **Siang (12.00-13.00)**: Lunch break + review logbook
> - **Siang (13.00-15.00)**: Bedside teaching dengan DPK
> - **Sore (15.00-17.00)**: Visit pasien, update rekam medik, lapor DPK
> - **Malam (jaga)**: UGD — kasus akut, logbook

### Strategi Ujian

> [!tip] Persiapan Ujian
> **MCQ**: Hafal kriteria diagnosis (DM, hipertensi, KAD, DHF, sepsis), nilai lab rujukan, dosis obat esensial
> 
> **OSLER**: Praktik pemeriksaan fisik lengkap (head-to-toe), verbalisasikan setiap langkah, korelasi klinis dengan temuan
> 
> **Mini-CEX**: Latih komunikasi efektif dengan pasien, presentasi kasus terstruktur (SBAR)
> 
> **DOPS**: Kuasai prosedur dasar (punksi vena, injeksi, NGT, POCT), priming, aseptic technique, verbalisasi "kenapa"
> 
> **Logbook**: Update tiap hari, dokter pendidik tanda tangan, jangan menunggu akhir stase

### Pitfall yang Sering

> [!warning] Jebakan Umum
> 1. **Diagnosis dari urine strip** — tidak boleh untuk DM
> 2. **Widal sebagai diagnosis tifoid** — tidak andal, pakai Tubex/budi darah
> 3. **Start ARV saat IO aktif** — risiko IRIS, defer 2-8 minggu
> 4. **Barium saat curiga perforasi** — FATAL, gunakan water-soluble
> 5. **Stop ACE-I/ARB saat eGFR rendah** — salah, lanjutkan kecuali <15 atau hiperkalemia refrakter
> 6. **Aspirin/NSAID pada DHF** — DILARANG, risiko perdarahan
> 7. **Nifedipine SL untuk hipertensi emergensi** — turunkan terlalu cepat, risiko stroke iskemik
> 8. **Bolus cairan pada CHF** — bisa edema pulmonum
> 9. **Lupa tanya alergi sebelum resep** — risiko anafilaksia
> 10. **Lupa cek β-hCG wanita usia subur** — risiko teratogen

---

## ⚠️ Catatan Vault

1. **Nomor modul 102**: file `102-penyakit-ginjal-diabetik.md` adalah komplikasi DM (file bonus, dibuat di Batch E). Untuk no. modul 102 sebenarnya (Diabetes Insipidus), lihat `102b-diabetes-insipidus.md`.
2. **Beberapa wikilink** mungkin "unresolved" di Obsidian untuk penyakit yang belum dibuat (jika ada). Akan otomatis valid begitu file dibuat.
3. **Privacy**: Semua nama RS, dokter, bangsal, dan identitas spesifik telah diganti dengan placeholder generik (`Poli IPD`, `UGD`, `Bangsal Penyakit Dalam`, `[Nama RS]`, `[Dokter Pendidik]`).
4. **Dataview plugin** diperlukan untuk auto-statistik di index ini dan folder note. Install di Obsidian. Quartz mendukung Dataview via plugin resmi.
5. **Quartz publish** default `publish: true` untuk semua file klinis. MASTERPLAN (di luar vault) diberi `publish: false`.

---

## 🚀 Cara Pakai Vault Ini

### 1. Buka di Obsidian
1. Download & install Obsidian dari https://obsidian.md
2. Extract zip `buku-saku-ipd.zip`
3. Buka Obsidian → "Open folder as vault"
4. Pilih folder hasil extract `buku-saku-ipd/`
5. Tunggu indexing (1-2 menit)
6. (Opsional) Install **Dataview plugin** untuk auto-statistik di index.md
   - Settings → Community plugins → Browse → "Dataview" → Install & Enable
7. Graph view akan menampilkan cluster per sistem organ + cluster komorbid/komplikasi

### 2. Publish via Quartz (opsional)
1. Clone Quartz: `git clone https://github.com/jackyzha0/quartz`
2. Copy isi `buku-saku-ipd/` ke `quartz/content/`
3. Build: `npx quartz build --serve`
4. Deploy ke GitHub Pages, Vercel, dll.

### 3. Update Tracker Capaian
- Update field `status` di frontmatter: `belum-tercapai` → `in-progress` → `tercapai`
- Update `tercapai_jumlah` saat menemui kasus
- Dataview query di index ini akan auto-update statistik

### 4. Tag Pencarian Cepat
- `#sering-ujian` — topik yang sering keluar di MCQ/OSLER
- `#red-flag` — tanda bahaya/kedaruratan
- `#gawat-darurat` — kedaruratan IPD
- `#mcq-only` — level 3B yang hanya diuji MCQ

### 5. Search Cepat
- Ctrl+F di Obsidian untuk cari istilah
- Tag search: ketik `#tag` di search bar
- Backlink: klik tombol "Backlinks" di kanan atas untuk lihat file yang merujuk ke file ini

---

## 📦 Distribusi File

| File | Lokasi | Ukuran |
|---|---|---|
| **Vault ZIP** | `/home/z/my-project/download/buku-saku-ipd.zip` | 1.5 MB |
| **Vault folder** | `/home/z/my-project/download/buku-saku-ipd/` | 192 file |
| **Glosarium standalone** | `/home/z/my-project/download/glosarium-ipd-update.md` | 144 KB, 2.659 baris |

---

## 🔗 Link Internal

### Folder Note
- [[penyakit/penyakit|Penyakit (131 file)]] — folder note untuk semua penyakit
- [[keterampilan/keterampilan|Keterampilan (53 file)]] — folder note untuk semua keterampilan
- [[referensi/referensi|Referensi]] — folder note referensi

### File Meta
- [[skala-level-kompetensi|Skala Level Kompetensi SKDI]] — penjelasan level 4A/3A/3B/2/1
- [[glosarium-ipd|Glosarium IPD Komprehensif]] — 700+ istilah, eponim, formula, nilai rujukan lab

### File Referensi
- [[pemeriksaan-fisik-head-to-toe|Pemeriksaan Fisik Head to Toe]] — alur pemeriksaan fisik lengkap dari kepala hingga kaki

---

*Stase IPD — Kurikulum 2025. Total 192 file markdown, ~60.000+ baris. Disusun untuk koas stase Ilmu Penyakit Dalam.*

*"Belajar bukan untuk lulus ujian, tapi untuk menyelamatkan nyawa." — Pesan untuk diri sendiri*
