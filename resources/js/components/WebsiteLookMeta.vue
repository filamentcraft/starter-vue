<script setup lang="ts">
import type { WebsiteLook } from '@/types';

defineProps<{ look: WebsiteLook }>();
</script>

<template>
    <div class="flex items-center justify-between gap-3">
        <span class="flex -space-x-1" aria-hidden="true">
            <span
                v-for="color in [
                    look.colors.background,
                    look.colors.primary,
                    look.colors.accent,
                    look.colors.ink,
                ]"
                :key="color"
                class="size-4 rounded-full border border-background ring-1 ring-border"
                :style="{ background: color }"
            />
        </span>
        <span class="truncate text-xs text-muted-foreground">
            {{ look.headingFont }} · {{ look.bodyFont }}
        </span>
    </div>
</template>
