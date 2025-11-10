# PROPOSAL JUDUL TUGAS AKHIR
## TEKNIK ELEKTRO - SISTEM PROTEKSI KELISTRIKAN

---

## OPSI JUDUL 1
**"Analisis Koordinasi Overcurrent Relay dan Ground Fault Relay pada Sistem Distribusi Radial 20 kV Menggunakan Metode Time-Current Curve (TCC)"**

### Research Gap:
- Banyak penelitian sebelumnya fokus pada koordinasi relay arus lebih saja tanpa mempertimbangkan integrasi dengan ground fault relay secara simultan
- Kurangnya studi kasus pada sistem distribusi radial Indonesia dengan karakteristik beban yang dinamis
- Minimnya analisis sensitivitas setting relay terhadap variasi impedansi gangguan tanah

### State of the Art:
- **Teknologi Terkini**: Digital relay dengan kemampuan komunikasi IEC 61850
- **Metode Koordinasi**: Penggunaan software ETAP/DIgSILENT untuk simulasi TCC
- **Standar**: IEEE Std 242-2001 (Buff Book) dan IEEE C37.112 untuk ground fault protection
- **Trend**: Adaptive relay protection yang dapat menyesuaikan setting berdasarkan kondisi sistem real-time

### Kompleksitas:
- **Tinggi**: Analisis koordinasi multi-relay dengan berbagai karakteristik kurva
- **Sedang**: Perhitungan arus gangguan menggunakan metode impedansi
- **Rendah**: Perhitungan setting relay menggunakan formula standar IEEE

---

## OPSI JUDUL 2
**"Optimasi Setting Overcurrent dan Ground Fault Relay pada Jaringan Distribusi dengan Distributed Generation Menggunakan Metode Particle Swarm Optimization (PSO)"**

### Research Gap:
- Integrasi Distributed Generation (DG) seperti solar PV mengubah arah aliran daya dan mempengaruhi koordinasi relay konvensional
- Metode setting relay tradisional tidak optimal untuk sistem dengan DG
- Kurangnya penelitian tentang dampak DG terhadap sensitivitas ground fault relay

### State of the Art:
- **Teknologi**: Smart grid dengan bidirectional power flow
- **Metode Optimasi**: PSO, Genetic Algorithm (GA), dan Artificial Intelligence untuk relay coordination
- **Software**: MATLAB/Python untuk implementasi PSO
- **Standar**: IEEE 1547 untuk interconnection DG

### Kompleksitas:
- **Tinggi**: Pemodelan sistem dengan DG dan analisis berbagai skenario
- **Sedang**: Implementasi algoritma PSO (tersedia library siap pakai)
- **Rendah**: Perhitungan fitness function untuk optimasi

---

## OPSI JUDUL 3
**"Evaluasi Kinerja Koordinasi Overcurrent Relay dan Restricted Earth Fault (REF) Relay pada Transformator Distribusi Menggunakan Metode Plug Setting Multiplier (PSM)"**

### Research Gap:
- Restricted Earth Fault (REF) relay jarang dianalisis bersama dengan overcurrent relay pada level distribusi
- Kurangnya studi tentang blind spot protection pada transformator distribusi
- Minimnya data empiris tentang efektivitas REF dalam mendeteksi gangguan internal transformator

### State of the Art:
- **Teknologi**: Numerical relay dengan fungsi REF terintegrasi
- **Metode**: High impedance differential protection
- **Standar**: IEC 60255 untuk relay protection
- **Aplikasi**: SCADA integration untuk monitoring real-time

### Kompleksitas:
- **Tinggi**: Analisis zona proteksi dan koordinasi multi-level
- **Sedang**: Perhitungan PSM dan Time Multiplier Setting (TMS)
- **Rendah**: Simulasi menggunakan software proteksi standar

---

## OPSI JUDUL 4 (REKOMENDASI)
**"Studi Koordinasi Directional Overcurrent Relay (DOCR) dan Ground Fault Relay pada Sistem Loop Distribution 20 kV Menggunakan Metode Linear Programming"**

### Research Gap:
- Sistem loop distribution memerlukan directional relay namun koordinasinya lebih kompleks dibanding sistem radial
- Kurangnya penelitian tentang optimasi setting DOCR dengan mempertimbangkan ground fault protection secara bersamaan
- Minimnya studi kasus pada sistem loop di Indonesia dengan karakteristik beban industri

### State of the Art:
- **Teknologi**: Microprocessor-based DOCR dengan directional element
- **Metode**: Linear Programming (LP) untuk optimasi constraint-based
- **Software**: LINGO, MATLAB Optimization Toolbox, atau Python PuLP
- **Standar**: IEEE C37.113 untuk directional relay

### Kompleksitas:
- **Tinggi**: Analisis arah gangguan dan koordinasi pada sistem loop
- **Sedang**: Formulasi Linear Programming (metode simplex)
- **Rendah**: Perhitungan menggunakan solver otomatis

### Keunggulan Judul 4:
1. ✅ Kompleksitas tinggi (sistem loop lebih challenging)
2. ✅ Perhitungan tidak rumit (LP menggunakan solver)
3. ✅ Satu metode jelas (Linear Programming)
4. ✅ Mencakup overcurrent dan ground fault
5. ✅ Research gap jelas dan relevan
6. ✅ State of the art terkini

---

## OPSI JUDUL 5
**"Analisis Selektivitas Overcurrent dan Sensitive Earth Fault (SEF) Relay pada Sistem Distribusi dengan Kabel Bawah Tanah Menggunakan Metode Discrimination Time"**

### Research Gap:
- Kabel bawah tanah memiliki karakteristik gangguan tanah yang berbeda dengan saluran udara
- SEF relay dengan setting sangat sensitif (0.1-0.2 A) jarang diteliti koordinasinya dengan OCR
- Kurangnya data tentang time discrimination pada sistem dengan impedansi rendah

### State of the Art:
- **Teknologi**: Core Balance Current Transformer (CBCT) untuk deteksi arus bocor kecil
- **Metode**: Discrimination time 0.2-0.4 detik untuk koordinasi
- **Aplikasi**: Underground cable system di area urban
- **Standar**: IEC 60364 untuk earthing system

### Kompleksitas:
- **Tinggi**: Analisis karakteristik gangguan pada kabel bawah tanah
- **Sedang**: Perhitungan arus gangguan tanah dengan metode simetris
- **Rendah**: Setting SEF menggunakan tabel standar pabrikan

---

## REKOMENDASI METODOLOGI PENELITIAN

### Tahapan Umum:
1. **Studi Literatur**: Review standar IEEE/IEC dan jurnal terkait
2. **Pengumpulan Data**: Single line diagram, data beban, spesifikasi relay
3. **Perhitungan**: Arus gangguan (short circuit analysis)
4. **Setting Relay**: Menentukan pickup current, time dial, curve type
5. **Simulasi**: Menggunakan software (ETAP/DIgSILENT/MATLAB)
6. **Analisis**: Evaluasi koordinasi dan selektivitas
7. **Validasi**: Perbandingan dengan standar dan kondisi eksisting

### Software yang Direkomendasikan:
- **ETAP**: Untuk power system analysis dan relay coordination
- **DIgSILENT PowerFactory**: Simulasi sistem tenaga lengkap
- **MATLAB/Simulink**: Untuk implementasi algoritma optimasi
- **Python**: Alternatif open-source dengan library pandapower

### Perhitungan yang Diperlukan (Tidak Rumit):
1. Arus hubung singkat 3 fasa dan 1 fasa ke tanah
2. Pickup setting relay: Ip = (1.3 - 1.5) × Iload
3. Time Multiplier Setting (TMS)
4. Coordination Time Interval (CTI): 0.2 - 0.4 detik
5. Plug Setting Multiplier (PSM) = Ifault / Ipickup

---

## KESIMPULAN DAN SARAN

### Judul Terbaik untuk Kriteria Anda:
**OPSI 4** - "Studi Koordinasi Directional Overcurrent Relay (DOCR) dan Ground Fault Relay pada Sistem Loop Distribution 20 kV Menggunakan Metode Linear Programming"

### Alasan:
1. ✅ Kompleksitas tinggi namun terkendali
2. ✅ Perhitungan menggunakan solver (tidak manual rumit)
3. ✅ Satu metode jelas: Linear Programming
4. ✅ Mencakup kedua jenis relay yang Anda minati
5. ✅ Research gap signifikan dan state of the art jelas
6. ✅ Banyak referensi jurnal internasional tersedia
7. ✅ Aplikatif untuk industri (sistem loop banyak digunakan)

### Alternatif Jika Ingin Lebih Sederhana:
**OPSI 1** - Fokus pada koordinasi TCC dengan metode grafis dan perhitungan standar IEEE

### Referensi Jurnal Terkini (2020-2025):
1. IEEE Transactions on Power Delivery - Relay Coordination
2. IET Generation, Transmission & Distribution
3. Electric Power Systems Research - Protection Systems
4. International Journal of Electrical Power & Energy Systems

---

**Catatan**: Semua judul di atas telah disesuaikan dengan kriteria:
- Kompleksitas tinggi dalam analisis
- Perhitungan tidak rumit (menggunakan software/solver)
- Menggunakan 1 metode utama yang jelas
- Fokus pada overcurrent dan ground fault relay
- Memiliki research gap dan state of the art yang jelas

