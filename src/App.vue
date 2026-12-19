<!-- 

Kita ingin membuat aplikasi dengan fitur:

Input nama barang.

Input harga barang.

Input jumlah barang.

Tombol simpan.

Menampilkan daftar barang.

Menghitung total harga seluruh barang.

-->
<script setup>
import { ref, computed } from 'vue'

// data input
const nama = ref('')
const harga = ref(10000)
const jumlah = ref(1)

// daftar barang
const daftarBarang = ref([])

// simpan barang
function simpanBarang() { 
  if (!nama.value.trim()) {
    alert('Nama barang harus di isi!')
    return;
  }

  if (harga.value <= 0 || jumlah.value <= 0) {
    alert('Harga dan jumlah harus lebih dari 0!')
    return;
  }

  daftarBarang.value.push({
    id: Date.now(),
    nama: nama.value,
    harga: Number(harga.value),
    jumlah: Number(jumlah.value)
  })

  console.log(daftarBarang.value)

  // reset form
  nama.value = ''
  harga.value = 10000
  jumlah.value = 1
  
}

// hapus barang
function hapusBarang(id) {
  daftarBarang.value = daftarBarang.value.filter(item => item.id !== id)

  console.log(daftarBarang.value)
}

// hitung total
const total = computed(() => {
  return daftarBarang.value.reduce(
    (sum, item) => sum + item.harga * item.jumlah, 0
  )
})

</script>

<template>

  <div class="container">
    <h1>Inventaris Barang</h1>
    
    <form @submit.prevent="simpanBarang" class="formInput">
      <input type="text" v-model="nama" placeholder="Nama barang">
      <input type="text" v-model.number="harga" placeholder="Harga">
      <input type="text" v-model.number="jumlah" placeholder="Jumlah">

      <button type="submit">Simpan Barang</button>
    </form>

    <h2 class="daftar">Daftar Barang</h2>

    <div v-for="item in daftarBarang" :key="item.id" class="item">
      <div class="item-header">
        <p class="nama">{{ item.nama }}</p>
        <p class="harga">Rp {{ item.harga * item.jumlah }}</p>
      </div>

      <button @click="hapusBarang(item.id)">
        Hapus
      </button>
    </div>

    <h2>Total : Rp {{ total.toLocaleString('ID') }}</h2>

  </div>

</template>

<style scoped>

.daftar {
  margin: 1em 0 0.5em;
  text-align: center;
}

.container {
  background-color: rgba(255, 255, 255, 0.2);
  padding: 1em;
  border-radius: 0.3em;
  width: 100%;
  max-width: 500px;
}

.formInput {
  display: flex;
  flex-direction: column;
  gap: 0.8em;
}
.formInput input {
  font-size: 1rem;
  padding: 0.8em;
  border: none;
  border: 1px solid black;
  outline: none;
  border-radius: 0.3em;
}
.formInput input:focus {
  border: 1px solid blue;
}

.formInput button {
  padding: 0.8em;
  border-radius: 0.3em;
  border: none;
  background-color: blue;
  color: white;
  font-size: 1rem;
  font-weight: bold;
}

.item {
  border: 1px solid rgba(255, 255, 255, 0.5);
  border-radius: 0.3em;
  padding: 0.5em;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.8em;
}

.item-header .nama {
  color: white;
  font-size: 1.3rem;
  font-weight: bold;
}

.item-header .harga {
  color: green;
  font-weight: bold;
}

.item button {
  padding: 0.5em;
  border: none;
  color: white;
  border-radius: 0.3em;
  background-color: red;
  transition-duration: 300ms;
  transition-timing-function: ease-in;
}

.item button:active {
  transform: scale(0.95);
}
</style>
