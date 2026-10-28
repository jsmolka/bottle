<template>
  <table :class="cn('font-feature-tnum w-full', props.class)">
    <slot />
  </table>
</template>

<script setup>
import { cn } from '@/utils/ui';

const props = defineProps({
  class: { required: false },
});
</script>
