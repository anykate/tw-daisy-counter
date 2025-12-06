<script setup lang="ts">
import Heading from "@/components/Heading.vue";
</script>

<template>
	<Heading />

	<div class="card p-4 w-xl bg-accent-content flex flex-col gap-10 mt-4">
		<div class="h-40 justify-center flex items-center">
			<p class="text-7xl text-center">0</p>
		</div>
		<div class="w-full">
			<button class="btn btn-block btn-warning mb-4 text-lg font-bold">
				RESET
			</button>
			<div class="flex gap-4">
				<button class="btn btn-accent btn-xl w-full shrink">-</button>
				<button class="btn btn-accent btn-xl w-full shrink">+</button>
			</div>
		</div>
	</div>
</template>

<style>
body {
	display: grid;
	place-items: center;
	min-height: 100dvh;
}
</style>
