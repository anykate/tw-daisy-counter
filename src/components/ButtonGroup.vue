<script setup lang="ts">
defineProps<{
	isCountZero: boolean;
}>();

const emit = defineEmits<{
	reset: [void];
	increment: [void];
	decrement: [void];
}>();

const onReset = () => {
	emit("reset");
};

const onIncrement = () => {
	emit("increment");
};

const onDecrement = () => {
	emit("decrement");
};
</script>

<template>
	<div class="w-full">
		<button
			@click="onReset"
			class="btn btn-block btn-warning mb-4 text-lg font-bold"
		>
			RESET
		</button>
		<div class="flex gap-4">
			<button
				:disabled="isCountZero"
				@click="onDecrement"
				class="btn btn-accent btn-xl w-full shrink"
			>
				-
			</button>
			<button
				@click="onIncrement"
				class="btn btn-accent btn-xl w-full shrink"
			>
				+
			</button>
		</div>
	</div>
</template>

<style lang="css" scoped></style>
