<template>
  <header
    class="flex items-center justify-between bg-white border-b border-gray-200 px-6 py-4"
  >
    <!-- Left: Breadcrumb -->
    <div class="flex items-center space-x-2 text-sm text-gray-500">
      <NuxtLink to="/dashboard" class="hover:text-gray-700">Home</NuxtLink>
      <template v-for="(crumb, index) in breadcrumbs" :key="index">
        <span>/</span>
        <span
          v-if="index < breadcrumbs.length - 1"
          class="capitalize hover:text-gray-700"
        >
          {{ crumb }}
        </span>
        <span
          v-else
          class="text-gray-700 font-medium capitalize"
        >
          {{ crumb }}
        </span>
      </template>
    </div>

    <!-- Right: Balance + User -->
    <div class="flex items-center space-x-6">
      <!-- Balance -->
      <div
        class="flex items-center bg-gray-100 rounded-lg px-4 py-2 text-sm font-semibold"
      >
        <span class="mr-3 text-gray-600">AVAILABLE BALANCE</span>
        <span class="text-lg text-gray-900">Rp 12.309.499</span>
        <button
          class="ml-3 w-8 h-8 flex items-center justify-center rounded-md bg-blue-950 text-white"
        >
          →
        </button>
      </div>

      <!-- User Info -->
      <div class="flex items-center space-x-2">
        <div
          class="w-9 h-9 rounded-full bg-gray-600 text-white flex items-center justify-center font-semibold"
        >
          SA
        </div>
        <span class="text-gray-700 font-medium">Super Admin</span>
      </div>
    </div>
  </header>
</template>

<script setup>
import { computed } from "vue";
import { useRoute } from "vue-router";

const route = useRoute();

// Capitalize helper
const capitalize = (str) =>
  str.charAt(0).toUpperCase() + str.slice(1).toLowerCase();

// bikin breadcrumbs dari path
const breadcrumbs = computed(() => {
  return route.path
    .split("/")
    .filter((p) => p && p !== "dashboard")
    .map(capitalize);
});
</script>
