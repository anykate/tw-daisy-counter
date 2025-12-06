<script setup lang="ts">
defineProps<{
	count: number;
	isCountZero: boolean;
}>();
</script>

<template>
	<div class="h-40 justify-center flex flex-col items-center">
		<p
			class="text-7xl text-center text-gray-300"
			:class="{ 'text-info': count >= 10 }"
		>
			{{ count }}
		</p>
		<p class="text-gray-300" v-show="isCountZero">
			Click below buttons to use!
		</p>
	</div>
</template>

<style lang="css" scoped></style>
