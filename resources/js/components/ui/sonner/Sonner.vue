<script lang="ts" setup>
import type { ToasterProps } from "vue-sonner"
import { CircleCheckIcon, InfoIcon, Loader2Icon, OctagonXIcon, TriangleAlertIcon, XIcon } from "@lucide/vue"
import { Toaster as Sonner } from "vue-sonner"
import { cn } from "@/lib/utils"

import 'vue-sonner/style.css';

const props = defineProps<ToasterProps>()
</script>

<template>
  <Sonner
    rich-colors
    :class="cn('toaster group', props.class)"
    :style="{
      '--normal-bg': '#fdf2f6',
      '--normal-text': '#612D53',
      '--normal-border': '#853953',
      '--success-bg': '#fdf2f6',
      '--success-text': '#612D53',
      '--success-border': '#853953',
      '--info-bg': '#fdf2f6',
      '--info-text': '#612D53',
      '--info-border': '#853953',
      '--warning-bg': '#fffbeb',
      '--warning-text': '#92400e',
      '--warning-border': '#d97706',
      '--error-bg': '#fef2f2',
      '--error-text': '#991b1b',
      '--error-border': '#dc2626',
      '--border-radius': 'var(--radius)',
    }"
    v-bind="props"
  >
    <template #success-icon>
      <CircleCheckIcon class="size-4" />
    </template>
    <template #info-icon>
      <InfoIcon class="size-4" />
    </template>
    <template #warning-icon>
      <TriangleAlertIcon class="size-4" />
    </template>
    <template #error-icon>
      <OctagonXIcon class="size-4" />
    </template>
    <template #loading-icon>
      <div>
        <Loader2Icon class="size-4 animate-spin" />
      </div>
    </template>
    <template #close-icon>
      <XIcon class="size-4" />
    </template>
  </Sonner>
</template>
