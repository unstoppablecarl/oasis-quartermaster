<script setup lang="ts">
import { BFormCheckbox, BFormRadio } from 'bootstrap-vue-next'
import type { CardSide } from '../../../composables/useArmyList'

const printDoubleSided = defineModel<boolean>('printDoubleSided', {
    required: true,
})
const printDoubleSidedSide = defineModel<CardSide>('printDoubleSidedSide', {
    required: true,
})
</script>
<template>
    <div>
        <BFormCheckbox
            v-model="printDoubleSided"
            id="print_double_sided"
            :unchecked-value="false"
        >
            Setup for Double-Sided Printing
        </BFormCheckbox>
        <div v-if="printDoubleSided" class="ms-4">
            <BFormRadio
                v-model="printDoubleSidedSide"
                id="print_double_sided_fronts"
                name="print_double_sided_side"
                value="Front"
            >
                Print Fronts
            </BFormRadio>
            <BFormRadio
                v-model="printDoubleSidedSide"
                id="print_double_sided_backs"
                name="print_double_sided_side"
                value="Back"
            >
                Print Backs (reinsert printed fronts stack, flipped horizontally)
            </BFormRadio>
        </div>
    </div>
</template>
