<script setup lang="ts">
import { computed } from 'vue'
import { type CardSide, getDoubleSidedPages, injectArmyList } from '../../../composables/useArmyList'
import { chunk } from '../../../lib/utils'
import PrintCardPages from '../Components/PrintCardPages.vue'

const {
    printCardFronts,
    printCardBacks,
    printCardsInColor,
    printDoubleSided,
    printDoubleSidedSide,
} = defineProps<{
    printCardFronts: boolean
    printCardBacks: boolean
    printCardsInColor: boolean
    printDoubleSided: boolean
    printDoubleSidedSide: CardSide
}>()
const { unitCards } = injectArmyList()

const cardsPerPage = 4
const columnsPerPage = 2
const pages = computed(() => {
    if (printDoubleSided) {
        return getDoubleSidedPages(
            unitCards.value,
            cardsPerPage,
            columnsPerPage,
            printDoubleSidedSide,
        )
    }

    const cards = unitCards.value.filter((c) => {
        return (printCardFronts && c.side === 'Front') || (printCardBacks && c.side === 'Back')
    })

    return chunk(cards, cardsPerPage)
})
</script>

<template>
    <PrintCardPages :pages="pages" :print-cards-in-color="printCardsInColor" />
</template>
