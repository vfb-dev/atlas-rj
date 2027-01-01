<script lang="ts">
	import { onMount } from 'svelte';

	import { 
		Map as MapLibreMap, 
		NavigationControl, 
		setWorkerUrl, 
		Popup,
		type MapLayerMouseEvent } from 'maplibre-gl';

	import workerUrl from 'maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url';
	import 'maplibre-gl/dist/maplibre-gl.css';

	let container: HTMLDivElement;

	// Configuração do mapa
	const MAP_STYLE = 'https://tiles.openfreemap.org/styles/positron';

	const INTERACTIVE_LAYERS = ['area-bairros', 'area-estado'];

	const INITIAL_BOUNDS: [[number, number], [number, number]] = [
		[-44.88932, -23.36893],
		[-40.95794, -20.76321]
	];

	type ActiveFeature = {
		source: string;
		id: string | number;
	};

	// Inicializa o mapa quando o componente é montado
	onMount(() => {
		// Configura o worker do mapa
		setWorkerUrl(workerUrl);
		
		// Cria o mapa centralizado no Rio de Janeiro
		const map = new MapLibreMap({
			container,
			bounds: INITIAL_BOUNDS,
			fitBoundsOptions: {
				padding: 40
			},
			style: MAP_STYLE
		});

		// Cria o popup que será usado para mostrar o nome do bairro
		const popup = new Popup({
			closeButton: false,
			closeOnClick: false,
			offset: 12
		});

		let activeFeature: ActiveFeature | undefined;

		// Adiciona as camadas do estado ao mapa
		function addStateLayers() {
			map.addSource('estado-rj', {
				type: 'geojson',
				data: '/estado-rj.geojson',
				promoteId: 'CD_UF',
				attribution: 'IBGE 2025'
			});

			map.addLayer({
				id: 'area-estado',
				type: 'fill',
				source: 'estado-rj',
				paint: {
					'fill-opacity': 0
				}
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
						['boolean', ['feature-state', 'hover'], false],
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

		// Remove o destaque da região ativo e esconde o popup
		function clearHighlight() {
			if (activeFeature) {
				map.removeFeatureState(activeFeature, 'hover');
				activeFeature = undefined;
			}

			popup.remove();
		}

		// Destaca a região sob o cursor e mostra o popup
		function handleMouseMove(event: MapLayerMouseEvent) {
			const features = event.features ?? [];

			// Prioriza bairros sobre o estado
			const feature =
				features.find(f => f.source === 'bairros') ??
				features.find(f => f.source === 'estado-rj');

			if (!feature || feature.id === undefined) return;

			const { source, id, properties } = feature;

			// Evita processar a mesma região novamente
			if (activeFeature?.source === source && activeFeature.id === id)
				return;

			clearHighlight();

			activeFeature = { source, id };

			// Destaca apenas os bairros
			if (source === 'bairros') {
				map.setFeatureState(activeFeature, { hover: true });
			}

			// Identifica o nome da região
			const name = source === 'bairros'
				? properties.nome
				: properties.NM_UF;

			popup
				.setText(name)
				.setLngLat(event.lngLat)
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

		// Destaca o região sob o cursor e mostra o popup
		map.on('mousemove', INTERACTIVE_LAYERS, handleMouseMove);

		// Remove o destaque quando o cursor sai da região
		map.on('mouseleave', INTERACTIVE_LAYERS, clearHighlight);

		// Limpa os recursos quando o componente for destruído
		return () => {
			popup.remove();
			map.remove();
		};
	});
</script>

<div bind:this={container} class="h-dvh w-full"></div>
