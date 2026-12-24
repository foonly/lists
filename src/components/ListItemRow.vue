<script setup lang="ts">
import { ref, nextTick, watch, onMounted, onUnmounted } from "vue";
import type { ListItem } from "@/models/list";
import type { Suggestion } from "@/stores/local-memory";
import { useAutofill } from "@/composables/useAutofill";
import AutofillMenu from "./AutofillMenu.vue";

const props = defineProps<{
	item: ListItem;
	checksumMatch: boolean | null;
}>();

const emit = defineEmits<{
	"toggle-done": [];
	delete: [];
	edit: [];
	"update-text": [text: string];
	/** Editing ended on an item that never got any text: remove it. */
	discard: [];
	/** Text picked from autofill that belongs in another group: move it there. */
	"move-to-group": [text: string, group: string];
	"editing-change": [editing: boolean];
}>();

function isDone(): boolean {
	return props.checksumMatch === true;
}

function isStale(): boolean {
	return props.checksumMatch === false;
}

function isActive(): boolean {
	return props.checksumMatch === null;
}

const isEditingInline = ref(false);
const localText = ref(props.item.text.value);
const textInput = ref<HTMLInputElement | null>(null);

function startEdit() {
	// Clicks inside the input (moving the caret) bubble up to the wrapper:
	// don't restart the edit and throw away what was typed.
	if (isDone() || isEditingInline.value) return;
	localText.value = props.item.text.value;
	isEditingInline.value = true;
	nextTick(() => {
		setTimeout(() => {
			textInput.value?.focus();
			textInput.value?.select();
		}, 0);
	});
}

function saveEdit() {
	if (!isEditingInline.value) return;
	isEditingInline.value = false;
	const trimmed = localText.value.trim();
	if (trimmed && trimmed !== props.item.text.value) {
		emit("update-text", trimmed);
	} else if (!trimmed) {
		discardIfEmpty();
	}
}

function cancelEdit() {
	isEditingInline.value = false;
	discardIfEmpty();
}

/** An inline-added item left without text would linger as a blank row. */
function discardIfEmpty() {
	if (!props.item.text.value.trim()) {
		emit("discard");
	}
}

const autofill = useAutofill(
	localText,
	() => props.item.group.value,
	() => props.item.id,
);

function pickSuggestion(s: Suggestion) {
	autofill.close();
	localText.value = s.text;
	// Suggestions only come from other groups while entering ungrouped.
	if (s.group !== null && s.group !== props.item.group.value) {
		isEditingInline.value = false;
		emit("move-to-group", s.text, s.group);
	} else {
		saveEdit();
	}
}

function handleInlineBlur() {
	autofill.close();
	saveEdit();
}

function handleInlineKeydown(e: KeyboardEvent) {
	const handled = autofill.handleKeydown(e);
	if (typeof handled === "object") {
		pickSuggestion(handled);
	} else if (handled) {
		return;
	} else if (e.key === "Enter") {
		saveEdit();
	} else if (e.key === "Escape") {
		cancelEdit();
	}
}

function getAttribution(): string {
	const creator = props.item.createdBy;

	// Check content fields for the latest modification by someone other than the creator
	const contentFields = [
		props.item.text,
		props.item.quantity,
		props.item.unit,
	] as const;

	let latestModifier: { username: string; timestamp: number } | null = null;

	for (const f of contentFields) {
		if (f.username !== creator) {
			if (!latestModifier || f.timestamp > latestModifier.timestamp) {
				latestModifier = { username: f.username, timestamp: f.timestamp };
			}
		}
	}

	if (latestModifier) {
		return `${creator}, changed by ${latestModifier.username}`;
	}
	return creator;
}

watch(
	isEditingInline,
	(val) => {
		emit("editing-change", val);
	},
	{ flush: "sync" },
);

function handlePageHide() {
	if (!isEditingInline.value) return;
	if (localText.value.trim()) {
		saveEdit();
	}
}

function handleVisibilityChange() {
	if (document.visibilityState === "hidden") {
		handlePageHide();
	}
}

onMounted(() => {
	document.addEventListener("visibilitychange", handleVisibilityChange, true);
	window.addEventListener("pagehide", handlePageHide, true);
});

onUnmounted(() => {
	document.removeEventListener("visibilitychange", handleVisibilityChange, true);
	window.removeEventListener("pagehide", handlePageHide, true);
	if (isEditingInline.value) {
		emit("editing-change", false);
	}
});
</script>

<template>
	<div
		class="list-item-row"
		:class="{
			'is-done': isDone(),
			'is-stale': isStale(),
		}"
	>
		<button
			class="checkbox-btn"
			:class="{
				checked: isDone(),
				stale: isStale(),
			}"
			:aria-label="
				isDone()
					? 'Mark as not done'
					: isStale()
						? 'Item changed since checked off'
						: 'Mark as done'
			"
			@click="emit('toggle-done')"
		>
			<svg
				v-if="isDone()"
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
					fill="var(--color-primary)"
					stroke="var(--color-primary)"
					stroke-width="1.5"
				/>
				<path
					d="M5 9.5L7.5 12L13 6"
					stroke="#fff"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
				/>
			</svg>
			<svg
				v-else-if="isStale()"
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
					fill="var(--color-warning)"
					stroke="var(--color-warning)"
					stroke-width="1.5"
				/>
				<path
					d="M9 5.5V9.5"
					stroke="#fff"
					stroke-width="2"
					stroke-linecap="round"
				/>
				<circle cx="9" cy="12" r="1" fill="#fff" />
			</svg>
			<svg
				v-else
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
		</button>

		<div class="item-content">
			<div class="text-wrapper" @click="startEdit">
				<template v-if="isEditingInline">
					<input
						ref="textInput"
						v-model="localText"
						class="inline-edit-input"
						placeholder="Item text..."
						autocomplete="off"
						@input="autofill.onInput"
						@blur="handleInlineBlur"
						@keydown="handleInlineKeydown"
					/>
					<!-- .stop: a pick must not bubble to the wrapper's startEdit -->
					<AutofillMenu
						:suggestions="autofill.suggestions.value"
						:active-index="autofill.activeIndex.value"
						:show-groups="item.group.value === null"
						@pick="pickSuggestion"
						@click.stop
					/>
				</template>
				<template v-else>
					<span class="item-text">
						<span v-if="item.quantity.value !== null" class="item-qty-tag">
							{{
								item.unit.value
									? `${item.quantity.value} ${item.unit.value}`
									: `${item.quantity.value}×`
							}}
						</span>
						{{ item.text.value }}
					</span>
				</template>
			</div>
			<span v-if="isStale()" class="stale-hint">Changed since checked off</span>
			<span class="item-meta">{{ getAttribution() }}</span>
		</div>

		<button
			class="edit-btn"
			aria-label="Advanced edit"
			@mousedown.prevent
			@click="emit('edit')"
		>
			<svg
				width="16"
				height="16"
				viewBox="0 0 16 16"
				fill="none"
				aria-hidden="true"
			>
				<path
					d="M11 2L14 5L5 14H2V11L11 2Z"
					stroke="currentColor"
					stroke-width="1.5"
					stroke-linecap="round"
					stroke-linejoin="round"
				/>
			</svg>
		</button>

		<button
			class="delete-btn"
			aria-label="Delete item"
			@mousedown.prevent
			@click="emit('delete')"
		>
			<svg
				width="16"
				height="16"
				viewBox="0 0 16 16"
				fill="none"
				aria-hidden="true"
			>
				<path
					d="M4 4L12 12M12 4L4 12"
					stroke="currentColor"
					stroke-width="1.5"
					stroke-linecap="round"
				/>
			</svg>
		</button>
	</div>
</template>

<style scoped>
.list-item-row {
	display: flex;
	align-items: center;
	gap: 0.65rem;
	padding: 0.65rem 0;
	border-bottom: 1px solid var(--color-border);
	transition: background-color 0.15s ease;
}

.list-item-row:last-child {
	border-bottom: none;
}

.list-item-row.is-done .item-text {
	text-decoration: line-through;
	color: var(--color-text-secondary);
}

.list-item-row.is-stale {
	background: color-mix(in srgb, var(--color-warning) 8%, transparent);
	margin: 0 -1rem;
	padding-left: 1rem;
	padding-right: 1rem;
	border-radius: 6px;
	border-bottom-color: transparent;
}

.checkbox-btn {
	flex-shrink: 0;
	display: inline-flex;
	align-items: center;
	justify-content: center;
	width: 2rem;
	height: 2rem;
	padding: 0;
	border: none;
	border-radius: 6px;
	background: transparent;
	cursor: pointer;
	-webkit-tap-highlight-color: transparent;
	transition: background-color 0.15s;
}

.checkbox-btn:hover {
	background: var(--color-hover);
}

.checkbox-btn:active {
	background: var(--color-border);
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
	cursor: pointer;
}

.item-text {
	font-size: 0.95rem;
	line-height: 1.4;
	word-break: break-word;
	color: var(--color-text);
}

.item-qty-tag {
	color: var(--color-text-secondary);
	font-weight: 500;
	margin-right: 0.25rem;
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

.stale-hint {
	font-size: 0.7rem;
	color: var(--color-warning);
	font-weight: 500;
	line-height: 1.2;
}

.item-meta {
	font-size: 0.7rem;
	color: var(--color-text-secondary);
	line-height: 1.2;
}

.edit-btn,
.delete-btn {
	flex-shrink: 0;
	display: inline-flex;
	align-items: center;
	justify-content: center;
	width: 2rem;
	height: 2rem;
	padding: 0;
	border: none;
	border-radius: 6px;
	background: transparent;
	color: var(--color-text-secondary);
	cursor: pointer;
	-webkit-tap-highlight-color: transparent;
	transition:
		color 0.15s,
		background-color 0.15s;
	opacity: 0;
}

.list-item-row:hover .edit-btn,
.list-item-row:focus-within .edit-btn,
.list-item-row:hover .delete-btn,
.list-item-row:focus-within .delete-btn {
	opacity: 1;
}

/* always visible on touch devices */
@media (hover: none) {
	.edit-btn,
	.delete-btn {
		opacity: 1;
	}
}

.edit-btn:hover {
	color: var(--color-primary);
	background: var(--color-hover);
}

.delete-btn:hover {
	color: var(--color-danger);
	background: var(--color-hover);
}

.delete-btn:active {
	background: var(--color-border);
}
</style>
