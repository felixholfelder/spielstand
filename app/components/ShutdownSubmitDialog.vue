<script setup lang="ts">
defineProps<{
  modelValue: boolean;
  type: string;
}>();

defineEmits(["submit", "update:model-value"]);
</script>

<template>
  <v-dialog
    :model-value="modelValue"
    max-width="500px"
    @update:model-value="$emit('update:model-value')"
  >
    <v-card title="Bestätigung" text="Nach dem Ausschalten, Knopf an der Unterseite drücken!">
      <v-row justify="center">
        <v-col class="text-center" @click="$emit('submit', type)">
          <v-row justify="center">
            <v-btn prepend-icon="mdi-check-bold" stacked variant="text" size="x-large">OK</v-btn>
          </v-row>
        </v-col>
      </v-row>
      <v-row />
    </v-card>
  </v-dialog>
</template>
