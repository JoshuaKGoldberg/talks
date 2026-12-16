<script setup lang="ts">
import { computed } from "vue";

const props = defineProps<{
	/** Each span's timing, in milliseconds, starting with the one around all the others. */
	spans: { duration: number; name: string; start: number }[];
}>();

const total = computed(() => props.spans[0].duration);

function toPercent(milliseconds: number) {
	return `${String((milliseconds / total.value) * 100)}%`;
}
</script>

<template>
	<div class="waterfall">
		<div v-for="span in spans" :key="span.name" class="waterfall-row">
			<code>{{ span.name }}</code>
			<div class="waterfall-track">
				<div
					class="waterfall-bar"
					:style="{
						marginLeft: toPercent(span.start),
						width: toPercent(span.duration),
					}"
				/>
			</div>
			<span class="waterfall-duration">{{ span.duration }}ms</span>
		</div>
	</div>
</template>

<style scoped>
.waterfall {
	display: grid;
	gap: 0.6rem;
}

.waterfall-row {
	align-items: center;
	display: grid;
	font-size: var(--jg-size-small);
	gap: 1rem;
	grid-template-columns: 11rem 1fr 5rem;
	line-height: 1.3;
}

.waterfall-track {
	background: var(--jg-card-bg);
}

.waterfall-bar {
	background: var(--jg-squiggle);
	border-radius: 3px;
	height: 1.3rem;
}

.waterfall-row:first-child .waterfall-bar {
	background: var(--jg-fg-muted);
}

.waterfall-duration {
	color: var(--jg-fg-muted);
	text-align: right;
}
</style>
