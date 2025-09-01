<script setup>
import { ref, onMounted } from "vue";
import { useRoute, useRouter } from "vue-router";
import { fetchAPI } from "~/utils/api";

const route = useRoute();
const router = useRouter();
const orgDetail = ref(null);

onMounted(async () => {
  const res = await fetchAPI(`/dashboard/organization/${route.params.id}`);
  orgDetail.value = res.data;
});

definePageMeta({
  layout: "dashboard",
});
</script>

<template>
  <div class="p-6 space-y-6">
    <!-- Breadcrumb -->
    <div class="text-sm text-gray-500 mb-2">
      <NuxtLink to="/dashboard/organization" class="hover:underline">Home</NuxtLink>
      <span class="mx-2">/</span>
      <span>Organizations</span>
      <span class="mx-2">/</span>
      <span class="text-gray-800 font-medium">{{ route.params.id }}</span>
    </div>

    <!-- Header -->
    <div class="bg-white rounded-xl shadow p-6 flex justify-between items-center">
      <div>
        <h1 class="text-2xl font-bold">
          {{ orgDetail?.name || "xx_Masjid" }}
        </h1>
        <p class="text-sm text-gray-500 mt-1">Mosque</p>
      </div>
      <div>
        <button
          class="bg-gray-200 text-gray-700 px-4 py-2 rounded-lg hover:bg-gray-300"
          @click="router.push('/dashboard/organization')"
        >
          ← Kembali
        </button>
      </div>
    </div>

    <!-- Info Cards -->
    <div class="grid gap-6">
      <!-- IDs -->
      <div class="bg-white rounded-xl shadow p-6 grid grid-cols-2 gap-6">
        <div>
          <h2 class="text-sm text-gray-500">Mosque ID:</h2>
          <p class="font-mono text-sm text-gray-800">{{ orgDetail?.masjidId }}</p>
        </div>
        <div>
          <h2 class="text-sm text-gray-500">Organization ID:</h2>
          <p class="font-mono text-sm text-gray-800">{{ orgDetail?.organizationId || '-' }}</p>
        </div>
      </div>

      <!-- Overview -->
      <div class="bg-white rounded-xl shadow p-6">
        <h2 class="text-lg font-semibold mb-4">Overview</h2>

        <div class="space-y-6">
          <!-- Location Information -->
          <div>
            <h3 class="font-medium text-gray-700 mb-2">Location Information</h3>
            <div class="grid grid-cols-2 gap-6">
              <div>
                <h4 class="text-sm text-gray-500">Location</h4>
                <p>{{ orgDetail?.location || '-' }}</p>
              </div>
              <div>
                <h4 class="text-sm text-gray-500">Address</h4>
                <p>{{ orgDetail?.address || '-' }}</p>
              </div>
            </div>
          </div>

          <!-- Coordinates -->
          <div>
            <h3 class="font-medium text-gray-700 mb-2">Coordinates</h3>
            <div class="grid grid-cols-2 gap-6">
              <div>
                <p class="text-sm text-gray-500">Lat:</p>
                <p>{{ orgDetail?.latitude || '-' }}</p>
              </div>
              <div>
                <p class="text-sm text-gray-500">Lng:</p>
                <p>{{ orgDetail?.longitude || '-' }}</p>
              </div>
            </div>
            <div class="mt-3">
              <a
                v-if="orgDetail?.latitude && orgDetail?.longitude"
                :href="`https://maps.google.com/?q=${orgDetail.latitude},${orgDetail.longitude}`"
                target="_blank"
                class="text-blue-600 text-sm hover:underline"
              >
                View on Maps
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Loading -->
    <div v-if="!orgDetail" class="text-gray-500">⏳ Memuat detail...</div>
  </div>
</template>
