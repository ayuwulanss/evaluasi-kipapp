<template>
  <div class="container py-4">
    <div class="mb-4 mt-4">
      <h5 class="bg-success text-white px-4 py-2 rounded-pill d-inline-block mb-4">
        5. Causal Loop Diagram (CLD) untuk Analisis Hubungan Sebab Akibat
      </h5>
    </div>

    <div class="text-center mb-4">
      <img
        src="@/assets/CLD.png"
        alt="Causal Loop Diagram"
        class="img-fluid rounded"
        style="max-height: 500px; background-color: transparent; box-shadow: none;"
      />
    </div>

    <div class="row justify-content-center mb-4">
      <div class="col-auto d-flex align-items-center me-4">
        <span class="legend-box me-2" style="background-color: #B4FF80;"></span>
        <span>Variabel Utama</span>
      </div>
      <div class="col-auto d-flex align-items-center">
        <span class="legend-box me-2" style="background-color: #FF9999;"></span>
        <span>Manfaat Utama</span>
      </div>
    </div>

    <div class="px-3">
      <p class="fw-bold mb-2">Diperoleh hasil 6 manfaat utama dari implementasi aplikasi KiPApp, yaitu:</p>
      <ol>
        <li>Meningkatkan Kualitas Hasil Kerja (IQU-01)</li>
        <li>Meningkatkan Akurasi Perencanaan (IAC-04)</li>
        <li>Meningkatkan Akurasi Keputusan (IAC-05)</li>
        <li>Meningkatkan Citra karena Kepatuhan terhadap Aturan (IIM-03)</li>
        <li>Mempercepat Proses Pengambilan Keputusan (APR-08)</li>
        <li>Mengurangi Biaya Cetak Dokumen/ATK (RCO-10)</li>
      </ol>
    </div>

  </div>
</template>

<script>
export default {};
</script>

<style scoped>
.legend-box {
  width: 20px;
  height: 20px;
  border-radius: 4px;
  display: inline-block;
}

img {
  box-shadow: none !important;
}
</style>
