<script setup lang="ts">
import ButtonGroup from "@/components/ButtonGroup.vue";
import Counter from "@/components/Counter.vue";
import Heading from "@/components/Heading.vue";
import { computed, ref } from "vue";

const title = "Ultra Mega Premium Plus Counter";
const count = ref(0);

const increment = () => {
	count.value++;
};

const decrement = () => {
	count.value--;
};

const reset = () => {
	count.value = 0;
};

const isCountZero = computed(() => count.value < 1);
</script>

<template>
	<Heading :title />

	<div class="card p-4 w-xl bg-accent-content flex flex-col gap-10 mt-4">
		<Counter :count :isCountZero />
		<ButtonGroup
			:isCountZero
			@reset="reset"
			@increment="increment"
			@decrement="decrement"
		/>
	</div>
</template>

<style>
body {
	display: grid;
	place-items: center;
	min-height: 100dvh;
}
</style>
