<script setup lang="ts">
import { ref, onMounted, onUnmounted } from "vue";
import type { Suggestion } from "@/stores/local-memory";
import { useAutofill } from "@/composables/useAutofill";
import AutofillMenu from "./AutofillMenu.vue";

const props = defineProps<{
	/** Target group name, or null when adding an ungrouped item. */
	group: string | null;
}>();

const emit = defineEmits<{
	/** Commit a non-empty draft to the store (optionally in a picked suggestion's group). */
	commit: [text: string, group: string | null];
	/** Dismiss the draft without creating an item. */
	cancel: [];
}>();

const localText = ref("");
const textInput = ref<HTMLInputElement | null>(null);
let settled = false;

const autofill = useAutofill(localText, () => props.group);

function submit(targetGroup: string | null = props.group) {
	if (settled) return;
	settled = true;
	autofill.close();
	const trimmed = localText.value.trim();
	if (trimmed) {
		emit("commit", trimmed, targetGroup);
	} else {
		emit("cancel");
	}
}

function cancel() {
	if (settled) return;
	settled = true;
	autofill.close();
	emit("cancel");
}

function pickSuggestion(s: Suggestion) {
	localText.value = s.text;
	const targetGroup =
		s.group !== null && s.group !== props.group ? s.group : props.group;
	submit(targetGroup);
}

function handleBlur() {
	submit();
}

function handleKeydown(e: KeyboardEvent) {
	const handled = autofill.handleKeydown(e);
	if (typeof handled === "object") {
		pickSuggestion(handled);
	} else if (handled) {
		return;
	} else if (e.key === "Enter") {
		e.preventDefault();
		submit();
	} else if (e.key === "Escape") {
		e.preventDefault();
		cancel();
	}
}

/** Commit any typed text if the user locks their phone or switches apps mid-edit. */
function handlePageHide() {
	if (settled) return;
	const trimmed = localText.value.trim();
	if (trimmed) {
		submit();
	}
}

function handleVisibilityChange() {
	if (document.visibilityState === "hidden") {
		handlePageHide();
	}
}

onMounted(() => {
	textInput.value?.focus();
	// Capture phase ensures the draft is added to the store before the store's
	// bubble-phase visibilitychange/pagehide listener flushes the sync.
	document.addEventListener("visibilitychange", handleVisibilityChange, true);
	window.addEventListener("pagehide", handlePageHide, true);
});

onUnmounted(() => {
	document.removeEventListener("visibilitychange", handleVisibilityChange, true);
	window.removeEventListener("pagehide", handlePageHide, true);
});
</script>

<template>
	<div class="draft-item-wrapper">
		<div class="drag-handle-spacer" aria-hidden="true" />
		<div class="list-item-row draft-item-row">
			<span class="checkbox-placeholder" aria-hidden="true">
				<svg
					width="18"
					height="18"
					viewBox="0 0 18 18"
					fill="none"
					aria-hidden="true"
				>
					<rect
						x="1"
						y="1"
						width="16"
						height="16"
						rx="4"
						stroke="var(--color-border)"
						stroke-width="1.5"
					/>
				</svg>
			</span>

			<div class="item-content">
				<div class="text-wrapper">
					<input
						ref="textInput"
						v-model="localText"
						class="inline-edit-input"
						placeholder="Item text..."
						autocomplete="off"
						@input="autofill.onInput"
						@blur="handleBlur"
						@keydown="handleKeydown"
					/>
					<AutofillMenu
						:suggestions="autofill.suggestions.value"
						:active-index="autofill.activeIndex.value"
						:show-groups="group === null"
						@pick="pickSuggestion"
						@click.stop
					/>
				</div>
			</div>
		</div>
	</div>
</template>

<style scoped>
.draft-item-wrapper {
	display: flex;
	align-items: center;
}

.drag-handle-spacer {
	width: 1.5rem;
	flex-shrink: 0;
}

.list-item-row {
	flex: 1;
	min-width: 0;
	display: flex;
	align-items: center;
	gap: 0.65rem;
	padding: 0.65rem 0;
	border-bottom: 1px solid var(--color-border);
}

.checkbox-placeholder {
	flex-shrink: 0;
	display: inline-flex;
	align-items: center;
	justify-content: center;
	width: 2rem;
	height: 2rem;
	opacity: 0.5;
}

.item-content {
	flex: 1;
	min-width: 0;
	display: flex;
	flex-direction: column;
	gap: 0.1rem;
}

.text-wrapper {
	position: relative;
}

.inline-edit-input {
	width: 100%;
	border: none;
	background: transparent;
	font: inherit;
	font-size: 0.95rem;
	padding: 0;
	margin: 0;
	color: var(--color-text);
	outline: none;
	border-bottom: 1px solid var(--color-primary);
}
</style>
