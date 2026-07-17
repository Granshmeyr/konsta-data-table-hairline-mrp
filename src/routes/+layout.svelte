<script lang="ts">
	import './layout.css';
	import '../app.css';
	import { App, KonstaProvider } from 'konsta/svelte';
    import type { Snippet } from 'svelte';

	type Props = {
		children?: Snippet
	}

	let { children }: Props = $props();
</script>

<KonstaProvider theme="ios">
	<App theme="ios" class="k-ios">
		{@render children?.()}
	</App>
</KonstaProvider>
