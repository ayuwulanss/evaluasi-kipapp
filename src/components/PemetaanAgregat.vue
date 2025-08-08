<template>
  <div class="container mt-4">
    <div class="mb-4 mt-4">
        <h5 class="bg-success text-white px-4 py-2 rounded-pill d-inline-block mb-4">
          4. Identifikasi Manfaat Aplikasi
        </h5>
      </div>

    <div class="table-responsive">
      <table class="table table-bordered text-center align-middle">
        <thead>
          <tr>
            <th colspan="3">Indikator</th>
            <th v-for="n in 15" :key="'nhead'+n">N{{ n }}<br>Rel&Sig.</th>
            <th>Total<br>Rel&Sig.</th>
            <th>Ket</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(row, index) in data" :key="index">
            <td>{{ index + 1 }}</td>
            <td class="text-start">{{ row.subKategori }}</td>
            <td class="kode-cell">{{ row.kode }}</td>
            <td v-for="n in 15" :key="'ncell'+n">{{ row[`n${n}`] }}</td>
            <td>{{ row.totalRelSig }}</td>
            <td>{{ row.ket }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      data: [
        {
          subKategori: 'Biaya Telekomunikasi',
          kode: 'RCO-01',
          ...this.fillSigns([]),
        },
        {
          subKategori: 'Biaya Cetak Dokumen dan ATK',
          kode: 'RCO-10',
          ...this.fillSigns([5, 6, 7, 8, 9, 10, 11, 12, 13]),
        },
        {
          subKategori: 'Biaya Inventori/Penyimpanan',
          kode: 'RCO-14',
          ...this.fillSigns([12]),
        },
        {
          subKategori: 'Biaya Kesalahan Penelitian',
          kode: 'RCO-15',
          ...this.fillSigns([]),
        }
      ]
    };
  },
  methods: {
    fillSigns(activeIndices = []) {
      const row = {};
      let total = 0;
      for (let i = 1; i <= 15; i++) {
        if (activeIndices.includes(i)) {
          row[`n${i}`] = '✔';
          total++;
        } else {
          row[`n${i}`] = '-';
        }
      }
      row.totalRelSig = total;
      row.ket = total >= 9 ? 'Ya' : 'Tidak';
      return row;
    }
  }
};
</script>

<style scoped>
th,
td {
  vertical-align: middle !important;
  font-size: 14px;
}
.kode-cell {
  min-width: 80px;
  max-width: 80px;
  word-break: break-word;
}
</style>
