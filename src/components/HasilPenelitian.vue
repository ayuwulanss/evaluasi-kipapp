<template>
    <div class="bg-white text-dark py-5" id="hasil-penelitian">
      <div class="container">
  
        <h2 class="fw-bold mb-4 text-center text-uppercase">Hasil Evaluasi</h2>
  
        <div class="alert alert-info small mb-4">
        Hasil evaluasi yang ditampilkan di bawah merupakan potongan dari setiap tahap.
        Untuk melihat hasil lengkap dari masing-masing tahapan, silakan  
        <a 
          href="https://docs.google.com/spreadsheets/d/10XyzbjrX_W7yMbqVId3UTYa5627Tx4no/edit?usp=sharing&ouid=102368622212142354581&rtpof=true&sd=true" 
          target="_blank" 
          class="fw-bold text-decoration-underline"
        >unduh file Excel berikut</a>.
      </div>

        <h5 class="bg-success text-white px-4 py-2 rounded-pill d-inline-block mb-4">
          1. Kodifikasi Transkrip Wawancara
        </h5>
  
        <p class="mb-4">
          <strong>X</strong>: <span class="text-muted">Pertanyaan dari pewawancara</span><br>
          <strong>V</strong>: <span class="text-muted">Jawaban dari narasumber</span>
        </p>
  
        <table class="table table-bordered w-100">
          <tbody>
            <tr class="table-secondary">
              <td class="fw-bold text-center align-top" style="width: 60px;">X:</td>
              <td class="fw-bold text-justify">
                Sebelum ada KiPApp, bagaimana kondisi pelaporan kinerja dan manajemen kinerja pegawai dan bagaimana alurnya?
              </td>
            </tr>
  
            <tr>
              <td class="fw-bold text-center align-top">V:</td>
              <td class="text-justify">
  
                <div class="d-flex flex-column flex-lg-row align-items-start gap-3">
                  
                  <div class="flex-grow-1">
                    <div class="kotak mb-2 position-relative">
                      Saat saya bergabung, ada aplikasi sebelum KiPApp yang disebut SKP Online. 
                      Sebelumnya lagi, penilaian dilakukan secara manual menggunakan Excel 
                      <span id="n1-01" class="text-danger fw-bold">(N1-01)</span>.
                    </div>
                      KiPApp dibuat untuk mendukung merit system, guna melihat kematangan proses bisnis dan dukungan IT.
                      Tujuannya adalah agar ada sistem yang terintegrasi untuk penilaian kinerja.
                    <span class="text-danger fw-bold">(N1-02)</span>. 
                    KiPApp mulai digunakan pada tahun 2022 dan berfungsi sebagai tools penilaian kinerja secara digital. 
                    Seiring waktu, fiturnya semakin berkembang 
                    <span class="text-danger fw-bold">(N1-03)</span>.
                  </div>
  
                  <div class="position-relative" style="max-width: 300px;">
                    <div class="border rounded p-3 small">
                      <p class="mb-0">
                        <strong>Huruf ‘N’</strong> diikuti nomor urut narasumber dan terakhir nomor urut kemunculan pernyataan dalam transkrip.
                      </p>
                    </div>
  
                    <div class="position-absolute top-50 start-0 translate-middle-y" style="left: -20px;">
                      <svg width="20" height="20">
                        <path d="M20,10 Q10,10 0,10" stroke="black" stroke-width="2" fill="none"/>
                        <polygon points="0,10 5,5 5,15" fill="black"/>
                      </svg>
                    </div>
                  </div>
                </div>
              </td>
            </tr>
          </tbody>
        </table>

        
  
      </div>
    </div>
  </template>
  
  <script setup>
  // Tidak ada script tambahan
  </script>
  
  <style scoped>
  
  td {
    vertical-align: top;
    padding: 0.75rem;
  }
  .text-justify {
    text-align: justify;
  }
  .kotak {
    border: 2px solid #dc3545; /* merah Bootstrap */
    border-radius: 8px;
    padding: 12px;
    background-color: transparent; /* tanpa warna */
    position: relative;
  }
  </style>
  