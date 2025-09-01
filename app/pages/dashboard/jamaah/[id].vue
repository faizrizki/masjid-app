<script setup>
import { ref, onMounted } from "vue";
import { useRoute, useRouter } from "vue-router";
import { fetchAPI } from "~/utils/api";

const route = useRoute();
const router = useRouter();
const jamaahDetail = ref(null);

onMounted(async () => {
  const res = await fetchAPI(`/dashboard/user/jamaah/${route.params.id}`);
  jamaahDetail.value = res.data;
});

definePageMeta({
  layout: "dashboard",
});
</script>

<template>
  <div class="p-6 space-y-6">
    <!-- Breadcrumb -->
    <div class="text-sm text-gray-500">
      <NuxtLink to="/dashboard/jamaah" class="hover:underline">Home</NuxtLink>
      <span class="mx-2">/</span>
      <span>Jamaah</span>
      <span class="mx-2">/</span>
      <span class="text-gray-800 font-medium">{{ route.params.id }}</span>
    </div>

    <!-- Header -->
    <div class="bg-white rounded-xl shadow p-6 flex justify-between items-center">
      <div class="flex items-center gap-4">
        <img
          v-if="jamaahDetail?.avatar?.imageBig"
          :src="jamaahDetail.avatar.imageBig"
          alt="avatar"
          class="w-16 h-16 rounded-full border"
        />
        <div>
          <h1 class="text-2xl font-bold">{{ jamaahDetail?.fullName }}</h1>
          <p class="text-sm text-gray-500">{{ jamaahDetail?.email }}</p>
        </div>
      </div>
      <button
        class="bg-gray-200 text-gray-700 px-4 py-2 rounded-lg hover:bg-gray-300"
        @click="router.push('/dashboard/jamaah')"
      >
        ← Kembali
      </button>
    </div>

    <!-- Detail Card -->
    <div
      v-if="jamaahDetail"
      class="bg-white rounded-xl shadow p-6 space-y-6"
    >
      <h2 class="text-lg font-semibold">Overview</h2>

      <div class="grid grid-cols-2 gap-6">
        <div>
          <h3 class="text-sm text-gray-500">No. HP</h3>
          <p>{{ jamaahDetail.phone || '-' }}</p>
        </div>
        <div>
          <h3 class="text-sm text-gray-500">Status</h3>
          <p>{{ jamaahDetail.status || '-' }}</p>
        </div>
      </div>

      <div>
        <h3 class="text-sm text-gray-500">Roles</h3>
        <div class="mt-2 space-x-2">
          <span
            v-for="r in jamaahDetail.roles"
            :key="r.id"
            class="inline-block bg-blue-100 text-blue-600 px-2 py-1 rounded text-sm"
          >
            {{ r.roleName }}
          </span>
        </div>
      </div>

      <div>
        <h3 class="text-sm text-gray-500">Organizations</h3>
        <div class="mt-2 space-x-2">
          <span
            v-for="o in jamaahDetail.organizations"
            :key="o.id"
            class="inline-block bg-green-100 text-green-600 px-2 py-1 rounded text-sm"
          >
            {{ o.name }}
          </span>
        </div>
      </div>

      <div class="grid grid-cols-2 gap-6">
        <div>
          <h3 class="text-sm text-gray-500">Verified</h3>
          <p>{{ jamaahDetail.isVerified ? "✔ Yes" : "✖ No" }}</p>
        </div>
        <div>
          <h3 class="text-sm text-gray-500">Created</h3>
          <p>{{ jamaahDetail.created }}</p>
        </div>
        <div>
          <h3 class="text-sm text-gray-500">Updated</h3>
          <p>{{ jamaahDetail.updated }}</p>
        </div>
      </div>
    </div>

    <div v-else class="text-gray-500">⏳ Memuat detail...</div>
  </div>
</template>
