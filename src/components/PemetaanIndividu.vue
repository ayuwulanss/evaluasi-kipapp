<template>
    <div class="container py-4 ">
      <div class="mb-4 mt-4">
        <h5 class="bg-success text-white px-4 py-2 rounded-pill d-inline-block mb-4">
          3. Pemetaan Hasil Kodifikasi ke Tabel Generik SI/TI
        </h5>
      </div>

      <div class="mb-3 text-start">
        <h5 class="fw-bold text-secondary text-center">Pak Affandi (N6)</h5>
      </div>
  
      <div class="table-responsive">
        <table class="table table-bordered table-sm align-middle">
          <thead class="table-light text-center">
            <tr> 
              <th>No.</th>
              <th>Sub Kategori</th>
              <th style="width: 80px">Kode</th>
              <th>Rel</th>
              <th>Sig</th>
              <th style="width: 80px">Ref</th>
              <th>Keterangan</th>
            </tr>
            <tr>
              <th colspan="7" >Mengurangi/Menekan Biaya (dari)</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(row, index) in rows" :key="index">
              <td class="text-center">{{ index + 1 }}</td>
              <td>{{ row.subKategori }}</td>
              <td class="text-center">{{ row.kode }}</td>
              <td class="text-center">{{ row.rel }}</td>
              <td class="text-center">{{ row.sig }}</td>
              <td class="text-center">{{ row.ref }}</td>
              <td>{{ row.keterangan }}</td>
            </tr>
          </tbody>
        </table>
      </div>
  
      <div class="mt-4">
        <div class="d-flex align-items-center">
          <div class="border border-2 border-secondary border-dashed rounded-circle me-2" style="width: 12px; height: 12px;"></div>
          <span class="text-muted">Setiap pernyataan narasumber dipetakan secara individu ke dalam Tabel Generik SI/TI 13 kategori dan 73 subkategori</span>
        </div>
      </div>
    </div>
  </template>
  
  <script>
  export default {
    name: "PemetaanIndividu",
    data() {
      return {
        rows: [
          { subKategori: "Biaya Telekomunikasi", kode: "RCO-01", rel: "-", sig: "", keterangan: "" },
          { subKategori: "Biaya Perjalanan", kode: "RCO-02", rel: "-", sig: "", keterangan: "" },
          { subKategori: "Biaya Operator", kode: "RCO-03", rel: "-", sig: "", keterangan: "" },
          { subKategori: "Biaya Pertemuan", kode: "RCO-04", rel: "-", sig: "", keterangan: "" },
          { subKategori: "Biaya Kegagalan Layanan", kode: "RCO-05", rel: "-", sig: "", keterangan: "" },
          { subKategori: "Biaya Distribusi", kode: "RCO-06", rel: "-", sig: "", keterangan: "" },
          { subKategori: "Biaya Pelatihan Per Karyawan", kode: "RCO-07", rel: "-", sig: "", keterangan: "" },
          { subKategori: "Biaya Pengembalian Barang yang Salah", kode: "RCO-08", rel: "-", sig: "", keterangan: "" },
          { subKategori: "Biaya Uang (Bunga Pinjaman)", kode: "RCO-09", rel: "-", sig: "", keterangan: "" },
          {
            subKategori: "Biaya Cetak Dokumen dan ATK",
            kode: "RCO-10",
            rel: "v",
            sig: "v",
            ref:"N6-02;  N6-03",
            keterangan: "Dulu mencetak SKP 3 lembar, CKP 2 lembar, CKP2 2 lembar, penilaian 4 lembar, DP3 4 lembar"
          }
        ]
      };
    }
  };
  </script>
  
  <style scoped>
  .border-dashed {
    border-style: dashed !important;
  }
  </style>