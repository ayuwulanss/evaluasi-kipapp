<template>
  <div class="container py-4">
    <div class="mb-4 mt-4">
      <h5 class="bg-success text-white px-4 py-2 rounded-pill d-inline-block mb-4">
        4. Daftar 19 Manfaat yang Teridentifikasi Relevan & Signifikan
      </h5>
    </div>

    <div class="row g-3">
      <div
        class="col-6 col-md-2"
        v-for="(box, index) in boxes"
        :key="index"
      >
        <div class="p-3 text-white text-center rounded-3 shadow-sm h-100 custom-box">
          <h5 class="fw-bold mb-2">{{ index + 1 }}</h5>
          <p class="mb-1">{{ box.text }}</p>
          <small class="fw-bold">{{ box.code }}</small>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      boxes: [
        { text: "Mengurangi/Menekan Biaya Cetak Dokumen dan ATK", code: "RCO-10" },
        { text: "Meningkatkan Produktivitas karena Restrukturisasi Pembagian Fungsi Kerja", code: "" },
        { text: "Meningkatkan Produktivitas karena Kemudahan Analisis", code: "IPR-01" },
        { text: "Meningkatkan Kepuasan Karyawan", code: "IPR-03" },
        { text: "Mempercepat Proses Pembuatan Laporan", code: "IPR-04" },
        { text: "Mempercepat Proses Pemeriksaan Permohonan", code: "APR-03" },
        { text: "Mempercepat Proses Pengambilan Keputusan", code: "APR-08" },
        { text: "Mengurangi Risiko dari Kehilangan Penyimpanan", code: "RRI-03" },
        { text: "Mengurangi Risiko dari Pemalsuan", code: "RRI-09" },
        { text: "Mengurangi Risiko dari Penipuan/Kecurangan Administrasi", code: "RRI-10" },
        { text: "Meningkatkan Kualitas Laporan", code: "IRE-02" },
        { text: "Meningkatkan Keakuratan dari Analisis", code: "IAC-02" },
        { text: "Meningkatkan Keakuratan dari Perencanaan", code: "IAC-04" },
        { text: "Meningkatkan Keakuratan dari Keputusan", code: "IAC-05" },
        { text: "Meningkatkan Mutu Layanan", code: "IIM-01" },
        { text: "Meningkatkan Citra karena Kepatuhan pada Aturan", code: "IIM-03" },
        { text: "Meningkatkan Kualitas Hasil Kerja", code: "IQU-01" },
        { text: "Meningkatkan Layanan Bersama", code: "IIS-01" },
        { text: "Memenuhi Hak dan Tanggung Jawab Staf", code: "IIS-02" },
      ]
    };
  }
};
</script>

<style scoped>
.custom-box {
  background-color: #a37705;
}
p {
  font-size: 0.85rem;
  margin-bottom: 0.3rem;
}
small {
  font-size: 0.75rem;
}
</style>
