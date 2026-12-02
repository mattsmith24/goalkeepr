<script module>
    import { defineMeta } from '@storybook/addon-svelte-csf';
    import {
        expect,
        fireEvent,
        fn,
        userEvent,
        waitFor,
        within,
    } from 'storybook/test';

    import EditableItem from './EditableItem.svelte';

    const { Story } = defineMeta({
        component: EditableItem,
        title: 'EditableItem',
        tags: ['autodocs'],
    });
</script>

<Story
    name="Default"
    args={{
        description: 'Stretch for 10 minutes each morning',
        onUpdateDescription: (description) =>
            console.log('update', description),
        onDelete: () => console.log('delete'),
    }}
/>

<Story
    name="WithChildren"
    args={{
        description: 'Stretch for 10 minutes each morning',
        onUpdateDescription: (description) =>
            console.log('update', description),
        onDelete: () => console.log('delete'),
    }}
>
    {#snippet template(args)}
        <EditableItem
            description={args.description}
            onUpdateDescription={args.onUpdateDescription}
            onDelete={args.onDelete}
        >
            <p class="px-2 py-1 text-gray-600">3 day streak</p>
            <p class="px-2 py-1 text-gray-600">
                Auxiliary detail shown beneath the description.
            </p>
        </EditableItem>
    {/snippet}
</Story>

<Story
    name="WithActions"
    args={{
        description: 'Stretch for 10 minutes each morning',
        onUpdateDescription: (description) =>
            console.log('update', description),
        onDelete: () => console.log('delete'),
    }}
>
    {#snippet template(args)}
        <EditableItem
            description={args.description}
            onUpdateDescription={args.onUpdateDescription}
            onDelete={args.onDelete}
        >
            {#snippet actions()}
                <button
                    type="button"
                    class="btn-link actions block px-2 py-1 text-sm"
                    onclick={() => console.log('mark done')}
                >
                    Mark done
                </button>
                <button
                    type="button"
                    class="btn-link actions block px-2 py-1 text-sm"
                    onclick={() => console.log('history')}
                >
                    History
                </button>
            {/snippet}
        </EditableItem>
    {/snippet}
</Story>

<Story
    name="Blur commits the edit"
    args={{
        description: 'Stretch for 10 minutes each morning',
        onUpdateDescription: fn(),
        onDelete: fn(),
    }}
    play={async ({ canvasElement, args }) => {
        const canvas = within(canvasElement);

        await canvas.getByRole('button', { name: /stretch for 10/i }).click();

        const input = canvas.getByRole('textbox');
        await userEvent.clear(input);
        await userEvent.type(input, 'Stretch for 20 minutes');
        // Dismissing the iOS keyboard (the "tick" key) blurs the input, so
        // blur must commit rather than discard the draft.
        await fireEvent.blur(input);

        await waitFor(() =>
            expect(args.onUpdateDescription).toHaveBeenCalledWith(
                'Stretch for 20 minutes',
            ),
        );
        await expect(canvas.queryByRole('textbox')).not.toBeInTheDocument();
    }}
/>

<Story
    name="Escape discards the edit"
    args={{
        description: 'Stretch for 10 minutes each morning',
        onUpdateDescription: fn(),
        onDelete: fn(),
    }}
    play={async ({ canvasElement, args }) => {
        const canvas = within(canvasElement);

        await canvas.getByRole('button', { name: /stretch for 10/i }).click();

        const input = canvas.getByRole('textbox');
        await userEvent.clear(input);
        await userEvent.type(input, 'Stretch for 20 minutes{Escape}');

        await expect(canvas.queryByRole('textbox')).not.toBeInTheDocument();
        await expect(args.onUpdateDescription).not.toHaveBeenCalled();
    }}
/>

<Story
    name="X button discards the edit"
    args={{
        description: 'Stretch for 10 minutes each morning',
        onUpdateDescription: fn(),
        onDelete: fn(),
    }}
    play={async ({ canvasElement, args }) => {
        const canvas = within(canvasElement);

        await canvas.getByRole('button', { name: /stretch for 10/i }).click();

        const input = canvas.getByRole('textbox');
        await userEvent.clear(input);
        await userEvent.type(input, 'Stretch for 20 minutes');

        const cancelButton = canvas.getByRole('button', {
            name: /cancel editing/i,
        });
        await expect(cancelButton).toBeInTheDocument();
        await userEvent.click(cancelButton);

        await expect(canvas.queryByRole('textbox')).not.toBeInTheDocument();
        await expect(args.onUpdateDescription).not.toHaveBeenCalled();
    }}
/>

<Story
    name="Narrow container keeps the cancel button visible"
    args={{
        description: 'Stretch for 10 minutes each morning',
        onUpdateDescription: fn(),
        onDelete: fn(),
    }}
    play={async ({ canvasElement }) => {
        const canvas = within(canvasElement);
        // Simulate a narrow phone viewport.
        canvasElement.style.width = '240px';

        await canvas.getByRole('button', { name: /stretch for 10/i }).click();

        // The input must shrink with its container (min-width: 0) instead of
        // holding its intrinsic width and pushing the X button out of view.
        const row = canvas.getByRole('textbox').parentElement;
        if (!row) throw new Error('expected an edit row');
        const cancelButton = canvas.getByRole('button', {
            name: /cancel editing/i,
        });

        await expect(row.scrollWidth).toBeLessThanOrEqual(row.clientWidth);
        const rowRight = row.getBoundingClientRect().right;
        const buttonRight = cancelButton.getBoundingClientRect().right;
        await expect(buttonRight).toBeLessThanOrEqual(rowRight + 1);
    }}
/>
