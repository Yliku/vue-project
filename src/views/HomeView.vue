<script setup>
import TheWelcome from '../components/TheWelcome.vue'
import FloatLabel from 'primevue/floatlabel';
import Button from 'primevue/button';

import { ref } from 'vue';
const value1 = ref(null);
const value2 = ref(null);
</script>

<template>
    <div class="flex flex-wrap justify-center items-end gap-4">
	    <Button>Verify</Button>

        <FloatLabel variant="in">
            <input id="in_label" v-model="value1" autocomplete="off" />
            <label for="in_label">In Label</label>
        </FloatLabel>
        <FloatLabel variant="on">
            <input id="on_label" v-model="value2" autocomplete="off" />
            <label for="on_label">On Label</label>
        </FloatLabel>
    </div>
</template>