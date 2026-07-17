<script lang="ts">
    import { useTheme, type TableHead, type TableRow } from "konsta/svelte";

    type Rect = {
        x: number,
        y: number,
        width: number,
        height: number,
    }

    type Props = {
        tableRow: TableRow
        tableHead?: TableHead
    }

    let { tableRow, tableHead }: Props = $props()
    let rect = $state<Rect>({ x: 0, y: 0, width: 0, height: 0 })
    let element = $state<HTMLElement | null>(null)

    $effect(() => {
        if (useTheme() === "material") {
            return
        }

        if (element == null || tableRow == null) {
            return
        }

        const rowElement: HTMLElement = tableRow.el
        const siblings: Element[] = Array.from(rowElement.children)
        const siblingIdx: number = siblings.indexOf(element)

        if (siblingIdx !== siblings.length - 1) {
            throw new Error("<TableRowHairlineHack> must be the final child in the sibling list.")
        }

        let removeTagElement: HTMLElement = tableHead != null ? tableHead.el : rowElement

        removeTagElement.classList.remove("hairline-b")
        removeTagElement.classList.remove("last:hairline-transparent")

        const observer = new ResizeObserver((entries) => {
            for (const e of entries) {
                const clientRect = e.target.getBoundingClientRect()

                rect = {
                    x: clientRect.x,
                    y: clientRect.y,
                    width: clientRect.width,
                    height:clientRect.height,
                }
            }
        })

        observer.observe(rowElement)

        return () => {
            observer.disconnect()
        }
    })
</script>

{#if useTheme() === "ios"}
    <td
        bind:this={element}
        class="hairline-b pointer-events-none absolute left-1/2 -translate-x-1/2"
        style="width: {rect.width}px; height: {rect.height}px;"
    ></td>
{/if}