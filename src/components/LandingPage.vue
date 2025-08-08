<template>
    <div class="landing-page text-dark min-vh-100 d-flex align-items-center">
      <div class="container-fluid px-0">
        <div>
            <h1 class="fw-bold mb-3" style="font-size: 2.5rem;"> Evaluasi Sistem Monitoring Kinerja</h1>

          <h2 class="h4 text-secondary mb-4">Studi Kasus: KiPApp Badan Pusat Statistik</h2>
          <p class="mb-4 fs-5">
            Evaluasi penerapan aplikasi <strong>KiPApp</strong> dilakukan menggunakan kerangka kerja
             <em>Tabel generik SI/TI.</em> 
             Tujuan evaluasi ini adalah untuk meninjau apakah sistem mencapai tujuan dan membuat perubahan sebagaimana yang diharapkan sebagaimana yang direncanakan sebelum implementasinya.
            <br><br>
            Untuk melihat dokumen prosedur evaluasi lengkap, silakan <a href="https://drive.google.com/file/d/1Jm8qeYvhUJcevHcxN2EogJomJQDHRN-J/view?usp=drive_link" target="_blank" rel="noopener noreferrer"><strong>klik di sini</strong></a>.
          </p>

        <div>
          <a
            href="https://drive.google.com/file/d/180hAw-PhDLyVxypFSQ4dKXymRqHcBtWP/view?usp=sharing"
            class="btn btn-primary"
            target="_blank"
            rel="noopener"
          >
            Unduh Hasil Evaluasi
          </a>
        </div>
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
    function scrollToHasil() {
    const section = document.getElementById('hasil-penelitian');
    if (section) {
        section.scrollIntoView({ behavior: 'smooth' });
    }
    }
</script>

  