 <script lang="ts">
    import { Block, BlockTitle, Card, Table, TableBody, TableCell, TableHead, TableRow } from "konsta/svelte"
    import TableRowHairlineHack from "../components/TableRowHairlineHack.svelte";

    const ROW_COUNT = 5

    let header = $state<TableHead | null>(null)
    let headerRow = $state<TableRow | null>(null)
    let bodyRows = $state<TableRow[]>([])
</script>

<Block>
    {#each { length: 3 }}
        {const DIV_CLASS = "py-0.5 px-4 w-full h-full hairline-b relative text-sm"}
        <div class={DIV_CLASS}>{"<div> hairline-b for reference"}</div>
    {/each}
</Block>

<hr class="border-green-200 border-t-4" />

<BlockTitle>Default usage:</BlockTitle>
<Block>
    <Table class="bg-red-500/20">
        <TableHead>
            <TableRow header>
                <TableCell header>header</TableCell>
                <TableCell header>header</TableCell>
                <TableCell header>header</TableCell>
            </TableRow>
        </TableHead>
        <TableBody>
            {#each { length: ROW_COUNT }}
                <TableRow>
                    <TableCell>test</TableCell>
                    <TableCell>test</TableCell>
                    <TableCell>test</TableCell>
                </TableRow>
            {/each}
        </TableBody>
    </Table>
    <Card>{"Notice how the hairlines are positioned at the bottom of this <Block> container on iOS 👇."}</Card>
</Block>

<hr class="border-green-200 border-t-4" />

<BlockTitle>hack:</BlockTitle>
<Block>
    <Table class="bg-blue-500/20">
        <TableHead bind:this={header}>
            <TableRow bind:this={headerRow} header>
                <TableCell header>header</TableCell>
                <TableCell header>header</TableCell>
                <TableCell header>header</TableCell>
                <TableRowHairlineHack tableRow={headerRow} tableHead={header} />
            </TableRow>
        </TableHead>
        <TableBody>
            {#each { length: ROW_COUNT }, i}
                <TableRow bind:this={bodyRows[i]}>
                    <TableCell>test</TableCell>
                    <TableCell>test</TableCell>
                    <TableCell>test</TableCell>
                    <TableRowHairlineHack tableRow={bodyRows[i]} />
                </TableRow>
            {/each}
        </TableBody>
    </Table>
</Block>
