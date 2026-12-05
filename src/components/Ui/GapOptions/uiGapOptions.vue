<script setup lang="ts">
import styles from './uiGapOptions.module.scss';
import { getOptionLabel } from '@/composables/parseGaps';

const props = defineProps<{
  options: string[], // в порядке показа
}>();

const emit = defineEmits<{
  choose: [ option: string ],
}>();

</script>

<template>
  <div :class="styles.uiGapOptions">
    <button
        v-for="option in props.options"
        :key="option"
        :class="styles.uiGapOptions__option"
        type="button"
        @click="emit( 'choose', option )"
    >{{ getOptionLabel( option, props.options ) }}</button>
  </div>
</template>
