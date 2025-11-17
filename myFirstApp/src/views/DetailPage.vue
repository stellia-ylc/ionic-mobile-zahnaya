<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Detail page</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Detail page </ion-title>
        </ion-toolbar>
      </ion-header>

<div v-if="id === '121'">
    
        <img src="../components/gambar/digimon.jpg" alt=""width="200"/>


        <p>Digimon (デジモン) yang merupakan singkatan dari Digital Monster (デジタルモンスター) adalah waralaba media dari Jepang
           untuk anak-anak yang dibuat dalam bentuk peliharaan virtual, anime, manga, permainan video, permainan kartu, mainan, 
           aksesoris barang, dan media lainnya. Waralaba berfokus pada makhluk eponim, yang menghuni "Dunia Digital", 
           sebuah alam semesta paralel yang berasal dari berbagai jaringan komunikasi Bumi. Diciptakan oleh tokoh misterius yang tidak pernah 
           dikenal publik termasuk perannya dalam penciptaan Digimon yang bernama Akiyoshi Hongo.</p>

        <p>Waralaba ini dibuat pada tahun 1997 sebagai seri hewan peliharaan virtual, yang dimaksudkan sebagai mitra maskulin untuk Tamagotchi. 
           Makhluk-makhluk itu pertama kali dirancang agar terlihat lucu dan ikonik bahkan di layar kecil perangkat; perkembangan selanjutnya
           membuat mereka dibuat dengan gaya yang lebih keras yang dipengaruhi oleh komik Amerika. Waralaba mendapatkan momentum dengan 
           video game awal, Digimon World, hanya dirilis di Jepang pada Januari 1999. Beberapa serial anime dan film termasuk inkarnasi anime
           pertamanya, Digimon Adventure, yang berdasarkan pada video game dan digital pet telah dirilis, dan seri video game telah berkembang
           menjadi genre seperti role-playing, balap, pertarungan, dan MMORPG.</p>

        <p>Digimon adalah makhluk hidup semacam program kecerdasan buatan yang tersusun atas kumpulan data digital.
           Mereka memiliki berbagai macam jenis dengan bentuk yang bermacam-macam dan memiliki jurus-jurus serangan serta kemampuan evolusi
           ke tingkat yang lebih tinggi (digimon yang berevolusi dapat kembali ke bentuknya semula). Mereka hidup di dunia digital, 
           suatu dunia paralel yang tercipta dari sistem jaring teknologi komunikasi dan informasi manusia.</p>
      </div>

     <div v-else-if="id === '122'">
        <img src="../components/gambar/MegaMen.jpg" alt=""width="200"/>

       <p>Mega Man, yang juga dikenal sebagai Rockman di Jepang, adalah sebuah permainan platform yang dikembangkan dan diterbitkan oleh Capcom
          pada tahun 1987 untuk Nintendo Entertainment System. Permainan ini disutradarai oleh Akira Kitamura, dengan Nobuyuki Matsushima sebagai
          pemrogram utama. Mega Man adalah permainan pertama dalam franchise Mega Man dan juga merupakan bagian dari seri video game yang asli.
          Permainan Mega Man diproduksi oleh tim kecil yang diarahkan untuk pasar konsol rumahan, yang merupakan langkah pertama bagi Capcom,
          yang sebelumnya lebih fokus pada pengembangan video game untuk arcade.</p>

       <p>Permainan ini mengikuti cerita perjuangan seorang robot humanoid yang dikenal sebagai Mega Man dalam pertarungannya melawan ilmuwan
          gila bernama Dr. Wily dan enam "Robot Masters" yang berada di bawah kendalinya. Dalam gameplay yang bersifat nonlinier dari Mega Man,
          pemain memiliki kebebasan untuk memilih urutan dalam menyelesaikan enam tahap awal dalam permainan. Setiap tahap ini mengarah ke
          pertarungan bos melawan salah satu Robot Master yang akan memberikan senjata unik kepada karakter Mega Man. Strategi penting dalam 
          permainan ini adalah pemain harus cerdik dalam memilih urutan penyelesaian tahap-tahap tersebut. Hal ini karena senjata yang diberikan
          oleh Robot Master yang dikalahkan akan menjadi kunci untuk mengatasi tahap-tahap selanjutnya dengan lebih efektif. Oleh karena itu,
          pemilihan urutan yang bijak sangat penting dalam menjalani permainan Mega Man.</p>
      </div>

     <div v-else-if="id === '123'">
        
     <img src="../components/gambar/PackMen.jpg" alt=""width="200"/>

       <p>Pac-Man adalah sebuah permainan arkade yang dikembangkan Namco (sekarang Bandai Namco) dan diterbitkan Midway; dirilis di Jepang pada
          22 Mei 1980. Awalnya dirilis di arkade saja, Pac-Man yang masih populer hingga kini telah dirilis pula dalam platform lainnya seperti
          Game Boy dan SNES. Perancang permainan ini adalah Toru Iwatani, yang merupakan karyawan Namco.</p>

       <p>Pemain harus mengontrol tokoh berwarna kuning bernama Pac-Man dan membawanya mengelilingi lorong berlika-liku sambil "memakan" 
          titik-titik kecil dan benda-benda khusus lainnya. Pada saat yang sama, terdapat empat "hantu" yang berkeliling di lorong tersebut yang
          bertugas menangkap Pac-Man. Sang pemain dapat menyelesaikan satu level (tingkat) jika berhasil memakan seluruh titik dan benda khusus.
          Secara teori, permainan dapat terus berlanjut tanpa batasan tingkat, tetapi tingkat ke-256 memiliki bug yang menyebabkan gambar di 
          layar tidak beraturan dan karena itu Pac-Man tidak dapat terus dimainkan melewati tingkat tersebut.</p>

       <p>Pac-Man kini dianggap sebagai salah satu permainan video klasik serta merupakan salah satu ikon tahun 1980-an. Salah satu alasan 
           kesuksesannya adalah bentuk permainannya yang dapat digemari baik pria maupun wanita dibandingkan dengan permainan arkade lainnya 
           sebelum Pac-Man seperti Space Invaders dan Defender yang merupakan permainan tembak-tembakan.</p>
    </div>

     <div v-else-if="id === '124'">
       
     <img src="../components/gambar/Zelda.jpg" alt=""width="200"/> 

       <p>The Legend of Zelda (Jepang: ゼルダの伝説) adalah sebuah serial permainan video fantasi tinggi yang dibuat oleh perancang permainan 
          Jepang Shigeru Miyamoto and Takashi Tezuka. Serial tersebut utamanya dikembangkan dan dipublikasikan oleh Nintendo, meskipun beberapa 
          instalmen portabel dikeluarkan oleh Capcom, Vanpool, dan Grezzo. Permainan pada serial tersebut meliputi unsur-unsur aksi, petualangan,
          dan permainan menyelesaikan teka-teki. The Legend of Zelda merupakan salah satu waralaba Nintendo paling berpengaruh.</p>
      </div>

<div v-else-if="id === '125'">
     
     <img src="../components/gambar/Super Mario.jpg" alt=""width="200"/>  

       <p>Super Mario[a] adalah sebuah serial permainan video platform yang dibuat oleh Nintendo yang menampilkan maskot mereka, Mario. 
          Disebut juga serial Super Mario Bros.[b] atau singkatnya serial Mario[c], serial tersebut adalah serial utama dalam waralaba Mario
          yang lebih besar. Setidaknya satu permainan Super Mario dirilis untuk setiap konsol permainan video dan konsol genggam Nintendo utama.
          Ada lebih dari 20 permainan di seri ini,</p>

       <p>Gim Super Mario berlatar pada Kerajaan Jamur fiksi, yang biasanya menggunakan Mario sebagai karakter pemain. Gim biasanya dimainkan 
        dengan saudaranya, Luigi, dan sering kali bersama anggota pemain dari Mario. Permainan ini melibatkan karakter untuk berlari dan melompat
         juga mengalahkan musuh di beberapa level. Gim ini memiliki plot sederhana, Mario dan Luigi harus menyelamatkan Putri Peach yang diculik
          oleh pemeran antagonis, Bowser. Gim pertama di seri ini, Super Mario Bros., rilis untuk Nintendo Entertainment System (NES) pada tahun 
          1985, menetapkan konsep dan elemen gameplay inti dalam seri. Termasuk pada banyaknya kekuatan tambahan dan item yang bisa memberikan 
          kekuatan spesial seperti melempar bola api dan mengubah ukuran.[1]</p>
      </div>

      <div v-else-if="id === '126'">
        <!-- First form -->
        <div class="ion-padding">
          <form @submit.prevent="submitForm">
            <!-- Nama Lengkap -->
            <ion-item>
              <ion-label position="floating">Nama Lengkap</ion-label>
              <ion-input v-model="form.namaLengkap" required></ion-input>
            </ion-item>

            <!-- Nama Panggilan -->
            <ion-item>
              <ion-label position="floating">Nama Panggilan</ion-label>
              <ion-input v-model="form.namaPanggilan" required></ion-input>
            </ion-item>

            <!-- Agama -->
            <ion-item>
              <ion-label>Agama</ion-label>
              <ion-select v-model="form.agama" interface="action-sheet" required>
                <ion-select-option value="">Pilih Agama</ion-select-option>
                <ion-select-option value="Islam">Islam</ion-select-option>
                <ion-select-option value="Kristen">Kristen</ion-select-option>
                <ion-select-option value="Katolik">Katolik</ion-select-option>
                <ion-select-option value="Hindu">Hindu</ion-select-option>
                <ion-select-option value="Budha">Budha</ion-select-option>
                <ion-select-option value="Konghucu">Konghucu</ion-select-option>
              </ion-select>
            </ion-item>

            <!-- Jenis Kelamin -->
            <ion-item>
              <ion-label>Jenis Kelamin</ion-label>
              <ion-select v-model="form.jenisKelamin" interface="action-sheet" required>
                <ion-select-option value="">Pilih Jenis Kelamin</ion-select-option>
                <ion-select-option value="Laki-laki">Laki-laki</ion-select-option>
                <ion-select-option value="Perempuan">Perempuan</ion-select-option>
              </ion-select>
            </ion-item>

            <!-- Alamat -->
            <ion-item>
              <ion-label position="stacked">Alamat</ion-label>
              <ion-textarea
                v-model="form.alamat"
                :rows="4"
                placeholder="Masukkan alamat lengkap"
                required>
              </ion-textarea>
            </ion-item>

            <!-- Hobi -->
            <ion-list-header>
              <ion-label>Hobi</ion-label>
            </ion-list-header>
            <ion-radio-group v-model="form.hobi" required>
              <ion-item>
                <ion-label>Membaca</ion-label>
                <ion-radio slot="start" value="Membaca"></ion-radio>
              </ion-item>
              <ion-item>
                <ion-label>Menulis</ion-label>
                <ion-radio slot="start" value="Menulis"></ion-radio>
              </ion-item>
              <ion-item>
                <ion-label>Bermain Musik</ion-label>
                <ion-radio slot="start" value="Bermain Musik"></ion-radio>
              </ion-item>
              <ion-item>
                <ion-label>Olahraga</ion-label>
                <ion-radio slot="start" value="Olahraga"></ion-radio>
              </ion-item>
            </ion-radio-group>

            <!-- Makanan Favorit -->
            <ion-list-header>
              <ion-label>Makanan Favorit (Pilih satu atau lebih)</ion-label>
            </ion-list-header>
            <ion-item v-for="makanan in makananList" :key="makanan.name">
              <ion-checkbox 
                :checked="form.makananFavorit.includes(makanan.name)"
                @ionChange="toggleMakananFavorit(makanan.name)" 
                slot="start"
              ></ion-checkbox>
              <ion-label>{{ makanan.name }}</ion-label>
            </ion-item>

            <!-- Submit Button -->
            <ion-button type="submit" expand="full" class="ion-margin-top">Submit</ion-button>
          </form>

          <!-- Hasil Form -->
          <div v-if="submitted" class="form-result">
            <h2>Hasil Form:</h2>
            <p><strong>Nama Lengkap:</strong> {{ form.namaLengkap || '-' }}</p>
            <p><strong>Nama Panggilan:</strong> {{ form.namaPanggilan || '-' }}</p>
            <p><strong>Agama:</strong> {{ form.agama || '-' }}</p>
            <p><strong>Jenis Kelamin:</strong> {{ form.jenisKelamin || '-' }}</p>
            <p><strong>Alamat:</strong> {{ form.alamat || '-' }}</p>
            <p><strong>Hobi:</strong> {{ form.hobi || '-' }}</p>
            <p><strong>Makanan Favorit:</strong> {{ form.makananFavorit.length > 0 ? form.makananFavorit.join(', ') : '-' }}</p>
          </div>
        </div>
      </div>

      <div v-else-if="id === '127'">
        <!-- Second form -->
        <div class="ion-padding">
          <form @submit.prevent="submitSecondForm">
            <!-- Nama Lengkap -->
            <ion-item>
              <ion-label position="floating">Nama Lengkap</ion-label>
              <ion-input v-model="secondForm.namaLengkap" required></ion-input>
            </ion-item>

            <!-- Nama Panggilan -->
            <ion-item>
              <ion-label position="floating">Nama Panggilan</ion-label>
              <ion-input v-model="secondForm.namaPanggilan" required></ion-input>
            </ion-item>

            <!-- Hari -->
            <ion-item>
              <ion-label>Hari</ion-label>
              <ion-select v-model="secondForm.hari" interface="action-sheet" required>
                <ion-select-option value="">Pilih Hari</ion-select-option>
                <ion-select-option value="Senin">Senin</ion-select-option>
                <ion-select-option value="Selasa">Selasa</ion-select-option>
                <ion-select-option value="Rabu">Rabu</ion-select-option>
                <ion-select-option value="Kamis">Kamis</ion-select-option>
                <ion-select-option value="Jumat">Jumat</ion-select-option>
                <ion-select-option value="Sabtu">Sabtu</ion-select-option>
              </ion-select>
            </ion-item>

            <!-- Perasaan -->
            <ion-list-header>
              <ion-label>Perasaan Hari ini</ion-label>
            </ion-list-header>
            <ion-radio-group v-model="secondForm.perasaan" required>
              <ion-item>
                <ion-label>Senang</ion-label>
                <ion-radio slot="start" value="Senang"></ion-radio>
              </ion-item>
              <ion-item>
                <ion-label>Sedih</ion-label>
                <ion-radio slot="start" value="Sedih"></ion-radio>
              </ion-item>
              <ion-item>
                <ion-label>Marah</ion-label>
                <ion-radio slot="start" value="Marah"></ion-radio>
              </ion-item>
              <ion-item>
                <ion-label>Biasa</ion-label>
                <ion-radio slot="start" value="Biasa"></ion-radio>
              </ion-item>
            </ion-radio-group>

            <!-- Alasan -->
            <ion-item>
              <ion-label position="stacked">Alasan</ion-label>
              <ion-textarea
                v-model="secondForm.alasan"
                :rows="4"
                placeholder="Beri Alasan"
                required>
              </ion-textarea>
            </ion-item>

            <!-- Submit Button -->
            <ion-button type="submit" expand="full" class="ion-margin-top">Submit</ion-button>
          </form>

          <!-- Hasil Form -->
          <div v-if="secondFormSubmitted" class="form-result">
            <h2>Hasil Form:</h2>
            <p><strong>Nama Lengkap:</strong> {{ secondForm.namaLengkap || '-' }}</p>
            <p><strong>Nama Panggilan:</strong> {{ secondForm.namaPanggilan || '-' }}</p>
            <p><strong>Hari:</strong> {{ secondForm.hari || '-' }}</p>
            <p><strong>Alasan:</strong> {{ secondForm.alasan || '-' }}</p>
            <p><strong>Perasaan:</strong> {{ secondForm.perasaan || '-' }}</p>
          </div>
        </div>
      </div>

      <div v-else>
        <p>Data tidak ditemukan</p>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { 
  IonPage, IonHeader, IonToolbar, IonTitle, IonContent,   
  IonItem, IonLabel, IonInput, IonSelect, IonSelectOption, 
  IonTextarea, IonRadioGroup, IonRadio, IonCheckbox, 
  IonButton, IonListHeader 
} from '@ionic/vue';
import { useRoute } from 'vue-router';

const route = useRoute();
const { id } = route.params;
console.log(id);

const submitted = ref(false);
const secondFormSubmitted = ref(false);

// First form data
const form = ref({
  namaLengkap: '',
  namaPanggilan: '',
  agama: '',
  jenisKelamin: '',
  alamat: '',
  hobi: '',
  makananFavorit: [] as string[],
});

// Second form data
const secondForm = ref({
  namaLengkap: '',
  namaPanggilan: '',
  hari: '',
  perasaan: '',
  alasan: '',
});

const makananList = ref([
  { name: 'Nasi Goreng', selected: false },
  { name: 'Sate', selected: false },
  { name: 'Bakso', selected: false },
  { name: 'Rendang', selected: false },
  { name: 'Gado-gado', selected: false },
  { name: 'Soto', selected: false },
]);

function toggleMakananFavorit(name: string) {
  const index = form.value.makananFavorit.indexOf(name);
  if (index === -1) {
    form.value.makananFavorit.push(name);
  } else {
    form.value.makananFavorit.splice(index, 1);
  }
}

function submitForm() {
  submitted.value = true;
  // Scroll to results
  setTimeout(() => {
    const resultElement = document.querySelector('.form-result');
    if (resultElement) {
      resultElement.scrollIntoView({ behavior: 'smooth' });
    }
  }, 100);
}

function submitSecondForm() {
  secondFormSubmitted.value = true;
  // Scroll to results
  setTimeout(() => {
    const resultElement = document.querySelector('.form-result');
    if (resultElement) {
      resultElement.scrollIntoView({ behavior: 'smooth' });
    }
  }, 100);
}
</script>

<style scoped>
.form-result {
  margin-top: 20px;
  padding: 15px;
  background: #f8f9fa;
  border-radius: 8px;
}

.form-result p {
  margin: 8px 0;
}
</style>