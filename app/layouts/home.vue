<script setup lang="ts">
import { useTheme } from "vuetify";
import ShutdownSubmitDialog from "~/components/ShutdownSubmitDialog.vue";

const theme = useTheme();
const route = useRoute();

const isDark = ref(theme.global.name.value === "dark");
const showShutdownDialog = ref(false);
const showShutdownSubmitDialog = ref(false);
const shutdownSubmitDialogType = ref('');

function toggleTheme() {
  theme.global.name.value =
    theme.global.name.value === "light" ? "dark" : "light";
  if (import.meta.client) {
    localStorage.setItem("theme", theme.global.name.value);
  }
}

function callShutdownSubmitDialog(type: string) {
  shutdownSubmitDialogType.value = type;
  showShutdownSubmitDialog.value = true;
}

function submitShutdown(type: string) {
  switch (type) {
    case "shutdown":
      callShutdown();
      break;
    case "reboot":
      callReboot();
      break;
  }
}

async function callShutdown() {
  await fetch("http://localhost:5005/shutdown", { method: "POST" });
}

async function callReboot() {
  await fetch("http://localhost:5005/reboot", { method: "POST" });
}

onMounted(() => {
  if (import.meta.client) {
    const saved = localStorage.getItem("theme");
    if (saved) {
      isDark.value = saved === "dark";
      theme.global.name.value = saved;
    }
  }
});
</script>

<template>
  <v-app>
    <v-app-bar>
      <v-app-bar-title>Spielstand</v-app-bar-title>

      <v-spacer />

      <v-btn icon @click="toggleTheme">
        <v-icon>
          {{
            theme.global.name.value === "dark"
              ? "mdi-weather-sunny"
              : "mdi-weather-night"
          }}
        </v-icon>
      </v-btn>

      <v-icon-btn
        v-if="route.query.platform == 'raspberry'"
        icon="mdi-power"
        @click="showShutdownDialog = !showShutdownDialog"
      />

      <shutdown-dialog
        v-model="showShutdownDialog"
        @shutdown="callShutdownSubmitDialog('shutdown')"
        @reboot="callShutdownSubmitDialog('reboot')"
        @update:model-value="showShutdownDialog = false"
      />

      <shutdown-submit-dialog
        v-model="showShutdownSubmitDialog"
        :type="shutdownSubmitDialogType"
        @submit="submitShutdown"
        @update:model-value="showShutdownDialog = false"
      />

    </v-app-bar>

    <v-main>
      <slot />
      <global-snackbar />
    </v-main>
  </v-app>
</template>
