<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Tab 3</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="ion-padding">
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
            equired>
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

const submitted = ref(false);

const form = ref({
  namaLengkap: '',
  namaPanggilan: '',
  agama: '',
  jenisKelamin: '',
  alamat: '',
  hobi: '',
  makananFavorit: [] as string[],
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
  // Scroll ke hasil form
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