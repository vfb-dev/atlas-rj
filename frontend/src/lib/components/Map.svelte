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

		let activeFeature: {
			source: string;
			id: string | number;
		} | undefined;

		// Adiciona as camadas do estado do RJ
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
			if (!activeFeature) return;

			map.removeFeatureState(activeFeature, 'hover');

			popup.remove();
			activeFeature = undefined;
		}
		
		// Adiciona controles de zoom e rotação
		map.addControl(new NavigationControl(), 'top-right');
		
		// Inicializa as camadas quando o mapa carregar
		map.once('load', () => {
			addStateLayers();
			addNeighborhoodLayers();
		});

		
		const interactiveLayers = ['area-bairros', 'area-estado'];
		map.on('mousemove', interactiveLayers, (event) => {
			const features = event.features ?? [];

			const feature =
				features.find(f => f.source === 'bairros') ??
				features.find(f => f.source === 'estado-rj');

			if (!feature || feature.id === undefined) return;

			const { id, source, properties } = feature;

			if (activeFeature?.source === source && activeFeature.id === id)
				return;

			clearHighlight();

			activeFeature = { source, id };

			if (source === 'bairros') {
				map.setFeatureState(activeFeature, { hover: true });
			}

			const name = properties.nome ?? properties.NM_UF;

			popup
				.setText(name)
				.setLngLat(event.lngLat)
				.addTo(map)
				.trackPointer();
		});

		// Remove o destaque ao sair dos bairros
		map.on('mouseleave', interactiveLayers, clearHighlight);

		// Limpa os recursos quando o componente for destruído
		return () => {
			popup.remove();
			map.remove();
		};
	});
</script>

<div bind:this={container} class="h-dvh w-full"></div>
