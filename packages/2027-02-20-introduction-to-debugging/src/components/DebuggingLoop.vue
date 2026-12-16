<script setup lang="ts">
import { useSlideContext } from "@slidev/client";

const { $clicks } = useSlideContext();

const steps = [
	{ description: "Make it happen on purpose", name: "Reproduce" },
	{ description: "Find where it goes wrong", name: "Narrow" },
	{ description: "Know why it goes wrong", name: "Understand" },
	{ description: "Change one thing", name: "Fix" },
	{ description: "Reproduce again: is it gone?", name: "Verify" },
];
</script>

<template>
	<ol class="loop">
		<li
			v-for="(step, index) in steps"
			:key="step.name"
			:class="{ upcoming: $clicks <= index }"
		>
			<span class="loop-number">{{ index + 1 }}</span>
			<strong>{{ step.name }}</strong>
			<span class="loop-description">{{ step.description }}</span>
		</li>
	</ol>
</template>

<style scoped>
.slidev-layout .loop {
	display: grid;
	gap: 1rem;
	grid-template-columns: repeat(5, 1fr);
	list-style: none;
	margin-top: 2.5rem;
	padding: 0;
}

.loop li {
	background: var(--jg-card-bg);
	border: 1px solid var(--jg-squiggle);
	border-radius: var(--jg-card-radius);
	display: flex;
	flex-direction: column;
	gap: 0.4rem;
	min-height: 11.5rem;
	padding: 1rem 0.75rem;
	text-align: center;
	transition: opacity var(--jg-duration-medium) ease;
}

.loop li.upcoming {
	opacity: 0;
}

.loop-number {
	color: var(--jg-squiggle);
	font-size: var(--jg-size-large);
	font-weight: var(--jg-weight-bold);
	line-height: 1.2;
}

.slidev-layout .loop strong {
	color: var(--jg-squiggle);
	font-size: 1.4rem;
	line-height: 1.2;
}

.loop-description {
	font-size: var(--jg-size-small);
	line-height: 1.3;
}
</style>
