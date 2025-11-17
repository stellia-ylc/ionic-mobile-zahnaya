<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Tab 1</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Tab 1</ion-title>
        </ion-toolbar>
      </ion-header>
<ion-list>
    <ion-item @click="() => router.push('/tabs/detail/121')">
    <ion-label> Digimon</ion-label> 
    </ion-item>

    <ion-item @click="() => router.push('/tabs/detail/122')">
        <ion-label> Mega Men</ion-label>
    </ion-item>

     <ion-item @click="() => router.push('/tabs/detail/123')">
        <ion-label> PacMen</ion-label>
    </ion-item>

     <ion-item @click="() => router.push('/tabs/detail/124')">
        <ion-label> Zelda</ion-label>
    </ion-item>

     <ion-item @click="() => router.push('/tabs/detail/125')">
        <ion-label> Super Mario</ion-label>
    </ion-item>

   
</ion-list>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonActionSheet } from '@ionic/vue';
import ExploreContainer from '@/components/ExploreContainer.vue';
import { useRouter } from 'vue-router';

const router = useRouter()

</script>
