<template>
  <div class="flex min-h-screen bg-gray-50">
    <!-- Sidebar -->
    <Sidebar />
    <!-- Main -->
    <div class="flex-1 flex flex-col">
      <!-- Topbar -->
      <Topbar />
      <!-- Page Content -->
      <main class="flex-1 p-6">
        <slot />
      </main>
    </div>
  </div>
</template>

<script setup>
import Sidebar from "~/components/Sidebar.vue";
import Topbar from "~/components/Topbar.vue";
</script>
