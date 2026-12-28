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

		// Espera o mapa carregar
		map.once('load', () => {
			// Carrega os dados dos bairros
			map.addSource('bairros', {
				type: 'geojson',
				data: '/bairros.geojson',
				attribution: 'Bairros © Prefeitura do Rio / IPP'
			});

			// Desenha o contorno dos bairros
			map.addLayer({
				id: 'limites-bairros',
				type: 'line',
				source: 'bairros',
				paint: {
					'line-color': '#0369a1',
					'line-width': 1.25
				}
			});
		});

		// Remove o mapa quando o componente é destruído
		return () => map.remove();
	});
</script>

<div bind:this={container} class="h-dvh w-full"></div>
