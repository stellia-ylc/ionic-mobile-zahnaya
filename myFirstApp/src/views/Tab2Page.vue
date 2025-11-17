<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Tab 2</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Tab 2</ion-title>
        </ion-toolbar>
      </ion-header>

<ion-list>
  <ion-list>

    <ion-item>
      <ion-input label="Nama" placeholder="Zahnaya adinda saputri"></ion-input>
    </ion-item>

    <ion-item>
      <ion-input label="NISN" type="number" placeholder="0096157337"></ion-input>
    </ion-item>
 
    <ion-item>
      <ion-input label="No HP" type="number" placeholder="0815-2857-7002"></ion-input>
    </ion-item>

    <ion-item>
      <ion-input label="Hobi" placeholder="menggambar,melukis baca komik"></ion-input>
    </ion-item>

    <img src="../components/gambar/ber4.jpg" alt="">

  </ion-list>
</ion-list>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent } from '@ionic/vue';
import ExploreContainer from '@/components/ExploreContainer.vue';
</script>