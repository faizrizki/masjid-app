<script setup>
import { ref, onMounted, computed } from "vue";
import { fetchAPI } from "~/utils/api";
import { Search, Filter, FileDown, Eye, Users2 } from "lucide-vue-next";

const jamaah = ref([]);
const selectData = ref([]);
const selectedFilter = ref("all");
const searchQuery = ref("");
const showFilter = ref(false);

onMounted(async () => {
  jamaah.value = await fetchAPI("/dashboard/user/jamaah");

  const rawSelect = await fetchAPI("/dashboard/user/jamaah/select-data");
  selectData.value = (rawSelect.data || rawSelect).map((item) => ({
    value: item.id,
    label: item.fullName,
  }));
});

const filteredJamaah = computed(() => {
  let data = jamaah.value.data || [];

  if (selectedFilter.value !== "all") {
    data = data.filter((item) => item.id === selectedFilter.value);
  }

  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase();
    data = data.filter(
      (item) =>
        item.fullName.toLowerCase().includes(query) ||
        item.email.toLowerCase().includes(query) ||
        item.phone?.toLowerCase().includes(query)
    );
  }

  return data;
});

const resetFilters = () => {
  selectedFilter.value = "all";
  searchQuery.value = "";
};

definePageMeta({ layout: "dashboard" });
</script>

<template>
  <div class="p-6 space-y-6">
    <!-- Header -->
    <div>
      <div class="flex items-center space-x-2 mb-2">
        <Users2 class="w-6 h-6 text-blue-600" />
        <h1 class="text-2xl font-bold">Jamaah</h1>
      </div>
      <p class="text-gray-500">
        Menampilkan daftar jamaah aplikasi Maslam Apps.
      </p>
    </div>

    <!-- Search + Action -->
    <div
      class="bg-white border rounded-xl shadow-sm p-4 flex flex-col md:flex-row md:items-center md:justify-between gap-3"
    >
      <!-- Search -->
      <div class="relative w-full md:w-1/3">
        <input
          v-model="searchQuery"
          type="text"
          placeholder="Cari..."
          class="w-full border rounded-lg px-4 py-2 pl-10 focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <Search class="absolute left-3 top-2.5 w-4 h-4 text-gray-400" />
      </div>

      <!-- Actions -->
      <div class="flex space-x-2">
        <button
          @click="showFilter = true"
          class="flex items-center gap-2 bg-white border px-4 py-2 rounded-lg shadow-sm hover:bg-gray-50"
        >
          <Filter class="w-4 h-4" /> Filter
        </button>
        <button
          class="flex items-center gap-2 bg-white border px-4 py-2 rounded-lg shadow-sm hover:bg-gray-50"
        >
          <FileDown class="w-4 h-4" /> Export
        </button>
      </div>
    </div>

    <!-- Table -->
    <div class="bg-white border rounded-xl shadow-sm overflow-hidden">
      <div class="px-6 py-4 border-b">
        <h2 class="font-semibold text-gray-700">
          Daftar Jamaah ({{ filteredJamaah.length }})
        </h2>
      </div>
      <table class="min-w-full text-sm">
        <thead class="bg-gray-50 text-gray-700">
          <tr>
            <th class="px-6 py-3 text-left font-medium">Nama</th>
            <th class="px-6 py-3 text-left font-medium">Email</th>
            <th class="px-6 py-3 text-left font-medium">Telepon</th>
            <th class="px-6 py-3 text-left font-medium">Aksi</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="j in filteredJamaah"
            :key="j.id"
            class="border-t hover:bg-gray-50"
          >
            <td class="px-6 py-3">{{ j.fullName }}</td>
            <td class="px-6 py-3">{{ j.email }}</td>
            <td class="px-6 py-3">{{ j.phone }}</td>
            <td class="px-6 py-3">
              <NuxtLink
                :to="`/dashboard/jamaah/${j.id}`"
                class="flex items-center justify-center w-8 h-8 rounded-lg border bg-white shadow-sm hover:bg-gray-50 text-blue-600"
              >
                <Eye class="w-4 h-4" />
              </NuxtLink>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Filter Modal -->
    <div
      v-if="showFilter"
      class="fixed inset-0 bg-black bg-opacity-50 flex justify-center items-center z-50"
    >
      <div class="bg-white rounded-xl shadow-lg p-6 w-96">
        <h2 class="text-lg font-semibold mb-4">Filter</h2>
        <select
          v-model="selectedFilter"
          class="w-full border rounded-lg px-3 py-2 mb-4 focus:ring-2 focus:ring-blue-500"
        >
          <option value="all">Semua</option>
          <option
            v-for="item in selectData"
            :key="item.value"
            :value="item.value"
          >
            {{ item.label }}
          </option>
        </select>
        <div class="flex justify-end">
          <button
            @click="showFilter = false"
            class="bg-gray-100 border px-4 py-2 rounded-lg hover:bg-gray-200"
          >
            Tutup
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
