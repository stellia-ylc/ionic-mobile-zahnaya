<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Tab 4</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Tab 4</ion-title>
        </ion-toolbar>
      </ion-header>
      <ionlist>
        <ion-item @click="() => router.push('/tabs/detail/126')">
    <ion-label> Data Diri</ion-label> 
    </ion-item>
    
   
        <ion-item @click="() => router.push('/tabs/detail/127')">
    <ion-label> Laporan harian tentang perasaan</ion-label> 
    </ion-item>
      </ionlist>

      
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent } from '@ionic/vue';
import ExploreContainer from '@/components/ExploreContainer.vue';

import { useRouter } from 'vue-router';

const router = useRouter()

</script>
