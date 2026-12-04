<script setup lang="ts">
import type { WebsiteLook } from '@/types';

defineProps<{ look: WebsiteLook }>();
</script>

<template>
    <img
        v-if="look.screenshot"
        :src="look.screenshot"
        :alt="`Preview of the ${look.label} look`"
        width="800"
        height="500"
        loading="lazy"
        class="aspect-[16/10] w-full rounded-lg border object-cover object-top"
    />
    <div
        v-else
        class="flex aspect-[16/10] w-full items-end rounded-lg border p-4"
        :style="{ background: look.colors.background, color: look.colors.ink }"
    >
        <span
            class="rounded-md px-3 py-1.5 text-xs font-medium"
            :style="{
                background: look.colors.primary,
                color: look.colors.onPrimary,
            }"
        >
            {{ look.label }}
        </span>
    </div>
</template>
