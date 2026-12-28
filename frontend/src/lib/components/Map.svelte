<script lang="ts">
	import { onMount } from 'svelte';
	import { Map as MapLibreMap, NavigationControl, setWorkerUrl } from 'maplibre-gl';
	import workerUrl from 'maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url';
	import 'maplibre-gl/dist/maplibre-gl.css';

	let container: HTMLDivElement;

	// Inicializa o mapa quando o componente é montado
	onMount(() => {
		// Configura o worker do mapa
		setWorkerUrl(workerUrl);
		
		// Cria o mapa centralizado no Rio de Janeiro
		const map = new MapLibreMap({
			container,
			center: [-43.2, -22.93], // [longitude, latitude]
			zoom: 11,
			style: 'https://tiles.openfreemap.org/styles/positron'
		});

		// Adiciona controles de zoom e rotação
		map.addControl(new NavigationControl(), 'top-right');

		// Remove o mapa quando o componente é destruído
		return () => map.remove();
	});
</script>

<div bind:this={container} class="h-dvh w-full"></div>
