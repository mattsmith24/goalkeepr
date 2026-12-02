<script lang="ts">
    import { tick } from 'svelte';
    import type { Snippet } from 'svelte';
    import DeleteButton from './DeleteButton.svelte';

    interface Props {
        description: string;
        onUpdateDescription: (description: string) => void;
        onDelete: () => void;
        children?: Snippet;
        actions?: Snippet;
        titleSuffix?: Snippet;
    }

    const {
        description,
        onUpdateDescription,
        onDelete,
        children,
        actions,
        titleSuffix,
    }: Props = $props();

    let editing = $state(false);
    let draft = $state('');
    let inputElement: HTMLInputElement | undefined = $state();
    let editRow: HTMLDivElement | undefined = $state();
    // Set when the user explicitly cancels (Escape or the X button) so the
    // ensuing blur doesn't turn around and save the draft.
    let cancelling = false;

    async function startEdit() {
        draft = description;
        cancelling = false;
        editing = true;
        await tick();
        inputElement?.focus();
        inputElement?.select();
    }

    function cancelEdit() {
        cancelling = true;
        editing = false;
        draft = '';
    }

    function saveEdit() {
        if (!editing) return;
        // Read the live DOM value rather than the bound draft: on iOS the
        // keyboard's dismiss ("tick") key blurs the field, and any pending
        // text change may land in the DOM before it reaches the binding.
        const trimmed = (inputElement?.value ?? draft).trim();
        editing = false;
        draft = '';
        if (!trimmed || trimmed === description) return;
        onUpdateDescription(trimmed);
    }

    function handleBlur(event: FocusEvent) {
        // Focus moving to the X button is still "editing"; only blur that
        // leaves the field entirely counts as done.
        const next = event.relatedTarget as Node | null;
        if (cancelling || (next && editRow?.contains(next))) {
            cancelling = false;
            return;
        }
        // Blur happens when the iOS keyboard is dismissed, not just when the
        // user clicks away, so treat it as "done editing" rather than cancel.
        saveEdit();
    }

    function handleCancelPress(event: PointerEvent) {
        // Cancel before the input's blur has a chance to commit the draft.
        event.preventDefault();
        cancelEdit();
    }

    function handleKeydown(event: KeyboardEvent) {
        if (event.key === 'Enter') {
            event.preventDefault();
            saveEdit();
        } else if (event.key === 'Escape') {
            event.preventDefault();
            cancelEdit();
        }
    }
</script>

<li
    class="rounded-xl border border-gray-200 bg-white p-5 shadow-sm transition-shadow hover:shadow-md"
>
    {#if editing}
        <div bind:this={editRow} class="flex items-start gap-2">
            <input
                bind:this={inputElement}
                bind:value={draft}
                onkeydown={handleKeydown}
                onblur={handleBlur}
                class="input min-w-0 flex-1 text-3xl"
            />
            <button
                type="button"
                class="btn-cancel shrink-0 px-2 py-1 text-2xl"
                aria-label="Cancel editing"
                onpointerdown={handleCancelPress}
                onclick={cancelEdit}
            >
                ✕
            </button>
        </div>
    {:else}
        <button
            type="button"
            class="btn-edit inline-flex items-baseline gap-2 px-2 py-1 text-3xl"
            onclick={startEdit}
        >
            <span>{description}</span>
            {#if titleSuffix}{@render titleSuffix()}{/if}
        </button>
    {/if}
    {#if children}
        {@render children()}
    {/if}
    <div class="actions flex flex-wrap">
        {#if actions}
            {@render actions()}
        {/if}
        <DeleteButton {onDelete} />
    </div>
</li>
