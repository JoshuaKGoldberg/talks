<script setup lang="ts">
import { useSlideContext } from "@slidev/client";

const props = defineProps<{
	/** Names of steps to highlight, if not all of them. */
	current?: string[];
	/** Whether to show steps one click at a time. */
	stepped?: boolean;
}>();

const { $clicks } = useSlideContext();

const steps = [
	{ description: "Make it happen on purpose", name: "Reproduce" },
	{ description: "Find where it goes wrong", name: "Narrow" },
	{ description: "Know why it goes wrong", name: "Understand" },
	{ description: "Change one thing", name: "Fix" },
	{ description: "Reproduce again: is it gone?", name: "Verify" },
];

function isHighlighted(name: string) {
	return !props.current || props.current.includes(name);
}
</script>

<template>
	<ol class="loop">
		<li
			v-for="(step, index) in steps"
			:key="step.name"
			:class="{
				highlighted: isHighlighted(step.name),
				upcoming: stepped && $clicks <= index,
			}"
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
	border: 1px solid var(--jg-card-border);
	border-radius: var(--jg-card-radius);
	color: var(--jg-fg-muted);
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
	font-size: var(--jg-size-large);
	font-weight: var(--jg-weight-bold);
	line-height: 1.2;
}

.slidev-layout .loop strong {
	color: inherit;
	font-size: 1.4rem;
	line-height: 1.2;
}

.loop-description {
	font-size: var(--jg-size-small);
	line-height: 1.3;
}

.loop li.highlighted {
	border-color: var(--jg-squiggle);
	color: var(--jg-fg);
}

.highlighted .loop-number,
.slidev-layout .loop .highlighted strong {
	color: var(--jg-squiggle);
}
</style>
