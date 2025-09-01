<template>
  <aside class="w-64 bg-[#0052CC] text-white min-h-screen flex flex-col">
    <!-- Logo -->
    <div class="flex items-center space-x-3 px-6 py-6 border-b border-blue-700">
      <div
        class="w-10 h-10 flex items-center justify-center rounded-lg bg-white text-blue-700 font-bold"
      >
        M
      </div>
      <div>
        <h1 class="text-lg font-bold">Maslam Cash</h1>
        <p class="text-xs text-blue-100">Payment Gateway</p>
      </div>
    </div>

    <!-- Environment -->
    <div
      class="flex flex-col px-1 py-2 mx-2 rounded-lg bg-blue-700 text-white"
    >
      <p class="uppercase text-[13px] font-semibold text-blue-200 mb-2">
        Environment
      </p>
      <select
        v-model="environment"
        class="w-full bg-blue-800 text-white text-sm rounded-md px-3 py-2 focus:outline-none"
      >
        <option value="production">Production</option>
        <option value="staging">Staging</option>
        <option value="development">Development</option>
      </select>
    </div>



    <!-- Menu -->
    <nav class="flex-1 px-3 py-6 space-y-1">
      <NuxtLink
        v-for="item in menus"
        :key="item.to"
        :to="item.to"
        class="flex items-center px-4 py-2 rounded-lg transition-colors"
        :class="[
          isActive(item.to)
            ? 'bg-blue-800 text-white font-semibold'
            : 'text-blue-100 hover:bg-blue-700'
        ]"
      >
        <component :is="item.icon" class="w-5 h-5 mr-3" />
        {{ item.label }}
      </NuxtLink>
    </nav>

    <!-- Footer -->
    <div class="px-6 py-4 border-t border-blue-800 text-blue-200 text-xs">
      © 2025 Maslam Cash
    </div>
  </aside>
</template>

<script setup>
import { ref } from "vue";
import { useRoute } from "vue-router";
import { LayoutDashboard, Building2, Users } from "lucide-vue-next";

const route = useRoute();
const environment = ref("production");

const menus = [
  { to: "/", label: "Dashboard", icon: LayoutDashboard },
  { to: "/dashboard/organization", label: "Organizations", icon: Building2 },
  { to: "/dashboard/dkm", label: "DKM", icon: Users },
  { to: "/dashboard/jamaah", label: "Jamaah", icon: Users },
];

const isActive = (path) => {
  if (path === "/") {
    return route.path === "/";
  }
  return route.path.startsWith(path);
};
</script>

