<script lang="ts">
	import { onMount } from 'svelte';
	import { Map as MapLibreMap, NavigationControl, setWorkerUrl, Popup } from 'maplibre-gl';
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
			bounds: [
				[-44.88932, -23.36893], // Southwest
				[-40.95794, -20.76321]  // Northeast
			],
			fitBoundsOptions: {
				padding: 40
			},
			style: 'https://tiles.openfreemap.org/styles/positron'
		});

		// Cria o popup que será usado para mostrar o nome do bairro
		const popup = new Popup({
			closeButton: false,
			closeOnClick: false,
			offset: 12
		});

		let activeNeighborhoodId: string | number | undefined;

		// Adiciona as camadas do estado do RJ
		function addStateLayers() {
			map.addSource('estado-rj', {
				type: 'geojson',
				data: '/estado-rj.geojson',
				attribution: 'IBGE 2025'
			});

			map.addLayer({
				id: 'limites-estado',
				type: 'line',
				source: 'estado-rj',
				paint: {
					'line-color': '#dc2626',
					'line-width': 3
				}
			});
		}

		// Adiciona as camadas de bairros ao mapa
		function addNeighborhoodLayers() {
			// Carrega os dados dos bairros
			map.addSource('bairros', {
			type: 'geojson',
			data: '/bairros-rj.geojson',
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
		}

		// Remove o destaque do bairro ativo e esconde o popup
		function clearHighlight() {
			if (activeNeighborhoodId === undefined) return;

			map.removeFeatureState(
				{ source: 'bairros', id: activeNeighborhoodId },
				'hover'
			);

			popup.remove();
			activeNeighborhoodId = undefined;
		}

		// Destaca o bairro sob o cursor e mostra o popup com o nome
		function highlightNeighborhood(
			id: string | number, 
			name: string, 
			lngLat: [number,number]
		) {
			clearHighlight();

			activeNeighborhoodId = id;

			map.setFeatureState(
				{ source: 'bairros', id: activeNeighborhoodId },
				{ hover: true }
			);

			// Mostra o nome e acompanha o cursor
			popup
				.setText(name)
				.setLngLat(lngLat)
				.addTo(map)
				.trackPointer();
		}
		
		// Adiciona controles de zoom e rotação
		map.addControl(new NavigationControl(), 'top-right');
		
		// Inicializa as camadas quando o mapa carregar
		map.once('load', () => {
			addStateLayers();
			addNeighborhoodLayers();
		});

		// Destaca o bairro sob o mouse
		map.on('mousemove', 'area-bairros', (event) => {
			const feature = event.features?.[0];
			const id = feature?.id;
			const name = feature?.properties?.nome;

			// Evita destacar o mesmo bairro novamente
			if (id === undefined || id === activeNeighborhoodId) return;

			// Destaca o bairro e mostra o popup com o nome
			highlightNeighborhood(id, name ?? 'Bairro', [
				event.lngLat.lng,
				event.lngLat.lat
			]);
		});

		// Remove o destaque ao sair dos bairros
		map.on('mouseleave', 'area-bairros', clearHighlight);

		// Limpa os recursos quando o componente for destruído
		return () => {
			popup.remove();
			map.remove();
		};
	});
</script>

<div bind:this={container} class="h-dvh w-full"></div>
