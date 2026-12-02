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

    import GoalTitle from './GoalTitle.svelte';

    const { Story } = defineMeta({
        component: GoalTitle,
        title: 'GoalTitle',
        tags: ['autodocs'],
    });
</script>

<Story
    name="Default"
    args={{
        goal: {
            id: 1,
            title: 'I want to win an Olympic gold medal for break dancing',
            description: null,
            doneDate: null,
        },
        onUpdate: (id, title) => console.log('update', id, title),
    }}
/>

<Story
    name="ReadOnly"
    args={{
        goal: {
            id: 2,
            title: 'I want to win an Olympic gold medal for break dancing',
            description: null,
            doneDate: '2026-09-16',
        },
        onUpdate: (id, title) => console.log('update', id, title),
        readOnly: true,
    }}
/>

<Story
    name="Blur commits the edit"
    args={{
        goal: {
            id: 3,
            title: 'I want to win an Olympic gold medal for break dancing',
            description: null,
            doneDate: null,
        },
        onUpdate: fn(),
    }}
    play={async ({ canvasElement, args }) => {
        const canvas = within(canvasElement);

        await canvas
            .getByRole('button', { name: /olympic gold medal/i })
            .click();

        const input = canvas.getByRole('textbox');
        await userEvent.clear(input);
        await userEvent.type(input, 'Learn to tap dance');
        // Dismissing the iOS keyboard (the "tick" key) blurs the input, so
        // blur must commit rather than discard the draft.
        await fireEvent.blur(input);

        await waitFor(() =>
            expect(args.onUpdate).toHaveBeenCalledWith(3, 'Learn to tap dance'),
        );
        await expect(canvas.queryByRole('textbox')).not.toBeInTheDocument();
    }}
/>

<Story
    name="Enter commits the edit"
    args={{
        goal: {
            id: 4,
            title: 'I want to win an Olympic gold medal for break dancing',
            description: null,
            doneDate: null,
        },
        onUpdate: fn(),
    }}
    play={async ({ canvasElement, args }) => {
        const canvas = within(canvasElement);

        await canvas
            .getByRole('button', { name: /olympic gold medal/i })
            .click();

        const input = canvas.getByRole('textbox');
        await userEvent.clear(input);
        await userEvent.type(input, 'Learn to tap dance{Enter}');

        await waitFor(() => expect(args.onUpdate).toHaveBeenCalledTimes(1));
        await expect(args.onUpdate).toHaveBeenCalledWith(
            4,
            'Learn to tap dance',
        );
    }}
/>

<Story
    name="Escape discards the edit"
    args={{
        goal: {
            id: 5,
            title: 'I want to win an Olympic gold medal for break dancing',
            description: null,
            doneDate: null,
        },
        onUpdate: fn(),
    }}
    play={async ({ canvasElement, args }) => {
        const canvas = within(canvasElement);

        await canvas
            .getByRole('button', { name: /olympic gold medal/i })
            .click();

        const input = canvas.getByRole('textbox');
        await userEvent.clear(input);
        await userEvent.type(input, 'Learn to tap dance{Escape}');

        await expect(canvas.queryByRole('textbox')).not.toBeInTheDocument();
        await expect(args.onUpdate).not.toHaveBeenCalled();
    }}
/>

<Story
    name="X button discards the edit"
    args={{
        goal: {
            id: 6,
            title: 'I want to win an Olympic gold medal for break dancing',
            description: null,
            doneDate: null,
        },
        onUpdate: fn(),
    }}
    play={async ({ canvasElement, args }) => {
        const canvas = within(canvasElement);

        await canvas
            .getByRole('button', { name: /olympic gold medal/i })
            .click();

        const input = canvas.getByRole('textbox');
        await userEvent.clear(input);
        await userEvent.type(input, 'Learn to tap dance');

        const cancelButton = canvas.getByRole('button', {
            name: /cancel editing/i,
        });
        await expect(cancelButton).toBeInTheDocument();
        await userEvent.click(cancelButton);

        await expect(canvas.queryByRole('textbox')).not.toBeInTheDocument();
        await expect(args.onUpdate).not.toHaveBeenCalled();
    }}
/>

<Story
    name="X button is reachable from the keyboard"
    args={{
        goal: {
            id: 7,
            title: 'I want to win an Olympic gold medal for break dancing',
            description: null,
            doneDate: null,
        },
        onUpdate: fn(),
    }}
    play={async ({ canvasElement, args }) => {
        const canvas = within(canvasElement);

        await canvas
            .getByRole('button', { name: /olympic gold medal/i })
            .click();

        const input = canvas.getByRole('textbox');
        await userEvent.clear(input);
        await userEvent.type(input, 'Learn to tap dance');

        // Tabbing to the X must not commit the draft on the way.
        await userEvent.tab();
        const cancelButton = canvas.getByRole('button', {
            name: /cancel editing/i,
        });
        await expect(cancelButton).toHaveFocus();
        await expect(canvas.queryByRole('textbox')).toBeInTheDocument();
        await expect(args.onUpdate).not.toHaveBeenCalled();

        await userEvent.keyboard('{Enter}');
        await expect(canvas.queryByRole('textbox')).not.toBeInTheDocument();
        await expect(args.onUpdate).not.toHaveBeenCalled();
    }}
/>

<Story
    name="Narrow container keeps the cancel button visible"
    args={{
        goal: {
            id: 8,
            title: 'I want to win an Olympic gold medal for break dancing',
            description: null,
            doneDate: null,
        },
        onUpdate: fn(),
    }}
    play={async ({ canvasElement }) => {
        const canvas = within(canvasElement);
        // Simulate a narrow phone viewport.
        canvasElement.style.width = '240px';

        await canvas
            .getByRole('button', { name: /olympic gold medal/i })
            .click();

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
