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
			promoteId: 'codbairro',
			attribution: 'Bairros © Prefeitura do Rio / IPP'
			});

			// Mostra a cor só no bairro sob o cursor
			map.addLayer({
				id: 'area-bairros',
				type: 'fill',
				source: 'bairros',
				paint: {
					'fill-color': '#0284c7',
					'fill-opacity': [
						'case',
						['==', ['feature-state', 'hover'], true],
						0.35,
						0
					]
				}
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

		let bairroAtual: string | number | undefined;

		// Remove o destaque anterior
		function limparDestaque() {
			if (bairroAtual === undefined) return;

			map.removeFeatureState(
				{ source: 'bairros', id: bairroAtual },
				'hover'
			);

			bairroAtual = undefined;
		}

		// Destaca o bairro sob o mouse
		map.on('mousemove', 'area-bairros', (evento) => {
			const id = evento.features?.[0]?.id;

			// Evita atualizar o mesmo bairro
			if (id === undefined || id === bairroAtual) return;

			limparDestaque();

			map.setFeatureState(
				{ source: 'bairros', id },
				{ hover: true }
			);

			bairroAtual = id;
		});

		// Remove o destaque ao sair dos bairros
		map.on('mouseleave', 'area-bairros', limparDestaque);
	});
</script>

<div bind:this={container} class="h-dvh w-full"></div>
