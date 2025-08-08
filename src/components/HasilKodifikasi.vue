<template>
    <div class="p-6 overflow-auto">
      <h5 class="bg-success text-white px-4 py-2 rounded-pill d-inline-block mb-4">2. Pengelompokan Tema</h5>
      
      <table class="table-auto fw-full border-collapse table table-bordered w-100">
        <thead class="table-secondary">
          <tr>
            <th class="border px-4 py-2 fw-bold text-center align-top">No</th>
            <th class="border px-4 py-2 fw-bold text-center align-top">Kode Tematik</th>
            <th class="border px-4 py-2 fw-bold text-center align-top">Kutipan Wawancara</th>
            <th class="border px-4 py-2 fw-bold text-center align-top">Narasumber</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(item, index) in dataKodifikasi" :key="index">
            <td class="border px-4 py-2 align-top">{{ index + 1 }}</td>
            <td class="border px-4 py-2 align-top">
              <div v-for="kode in item.kode" :key="kode" class="fw-semibold">{{ kode }}</div>
            </td>
            <td class="border px-4 py-2 align-top">{{ item.kutipan }}</td>
            <td class="border px-4 py-2 align-top">{{ item.narasumber }}</td>
          </tr>
        </tbody>
      </table>
  
      <!-- Kotakan Keterangan -->
      <div class="balon-pesan border-2 rounded p-3 mt-4 mx-auto" 
           style="border-style: dashed; max-width: 800px;">
        <p class="mb-0 text-dark small text-center">
          Pelabelan tematik pada pernyataan narasumber berdasarkan makna yang terkandung, 
          lalu mengelompokkan pernyataan-pernyataan serupa ke dalam tema yang relevan.
        </p>
      </div>
  
    </div>
  </template>
  
  <script setup>
  const dataKodifikasi = [
    {
      kode: ['Pengurangan kertas', 'Digitalisasi'],
      kutipan: 'Dulu proses pelaporan masih manual. Setiap pegawai biayanya butuh mencetak CKPt dan CKP setiap bulan dan SKP tahunan',
      narasumber: 'N1:01, N1:11, N4:02, N4:06, N5:01, N5:02, N6:03, N7:03, N9:01, N10:01, N11:02, N12:03, N14:02, N15:01',
    },
    {
      kode: ['Otomatisasi proses'],
      kutipan: 'KiPApp memudahkan pemantauan progres kinerja dengan terotomatisasi proses',
      narasumber: 'N1:22, N1:23, N2:03, N4:10, N5:24, N6:12, N7:03, N7:05, N9:01, N12:06, N13:03, N14:06, N14:10',
    },
    {
      kode: ['Penyederhanaan layanan pelaporan'],
      kutipan: 'KiPApp mempercepat penilaian, tenaga manusia berkurang dan kemudahan monitoring',
      narasumber: 'N1:03, N1:08, N1:11, N1:13, N1:14, N1:22, N1:23, N2:01, N3:01, N3:04, N5:24, N6:02, N6:06, N8:02, N8:04, N8:05, N9:03, N10:18, N11:02, N11:12, N12:09, N12:07, N13:09, N14:05, N14:10',
    },
  ];
  </script>
  
  <style scoped>
  table {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  }
  .balon-pesan {
  border: 2px dashed #bbb;
  border-radius: 1rem;
  max-width: 500px;
  background-color: #fff;
  z-index: 1;
  font-size: 0.95rem;
  box-shadow: 0 2px 5px rgba(0,0,0,0.05);
}
  </style>
  