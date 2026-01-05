<script lang="ts">
	import { onMount } from 'svelte';
	import {
		AdditiveBlending,
		BufferGeometry,
		CanvasTexture,
		Float32BufferAttribute,
		Mesh,
		MeshBasicMaterial,
		PerspectiveCamera,
		PlaneGeometry,
		Points,
		PointsMaterial,
		Scene,
		SRGBColorSpace,
		WebGLRenderer
	} from 'three';

	let scene: Scene;
	let camera: PerspectiveCamera;
	let renderer: WebGLRenderer;
	let animationId: number;

	const comets: Mesh[] = [];
	let cometTexture: CanvasTexture;

	let meteorGeometry: PlaneGeometry;
	let meteorMaterial: MeshBasicMaterial;

	function createStarDust() {
		const count = 3000;
		const positions: number[] = [];

		const fovRad = (camera.fov * Math.PI) / 180;
		const depth = 40;
		const height = 2 * Math.tan(fovRad / 2) * (camera.position.z + depth);
		const width = height * camera.aspect;

		for (let i = 0; i < count; i++) {
			const z = -Math.random() * depth;
			const spread = 1 + Math.abs(z) * 0.03;

			positions.push(
				(Math.random() - 0.5) * width * spread,
				(Math.random() - 0.5) * height * spread,
				z
			);
		}

		const geometry = new BufferGeometry();
		geometry.setAttribute('position', new Float32BufferAttribute(positions, 3));

		const material = new PointsMaterial({
			color: 0xbfd9ff,
			size: 0.06,
			transparent: true,
			opacity: 0.6,
			sizeAttenuation: true,
			depthWrite: false,
			depthTest: false
		});

		const stars = new Points(geometry, material);
		stars.renderOrder = 0;

		scene.add(stars);
		return stars;
	}

	function createMeteorTexture(): CanvasTexture {
		const width = 256;
		const height = 16;

		const canvas = document.createElement('canvas');
		canvas.width = width;
		canvas.height = height;

		const ctx = canvas.getContext('2d')!;
		ctx.clearRect(0, 0, width, height);

		const centerY = height / 2;
		const headRadius = height * 0.8;

		// Meteor head
		const headGradient = ctx.createRadialGradient(
			headRadius,
			centerY,
			0,
			headRadius,
			centerY,
			headRadius
		);

		headGradient.addColorStop(0, 'rgba(200,220,255,1)');
		headGradient.addColorStop(0.6, 'rgba(160,190,255,0.9)');
		headGradient.addColorStop(1, 'rgba(120,160,255,0)');

		ctx.fillStyle = headGradient;
		ctx.beginPath();
		ctx.arc(headRadius, centerY, headRadius, 0, Math.PI * 2);
		ctx.fill();

		const tailGradient = ctx.createLinearGradient(headRadius, centerY, width, centerY);
		tailGradient.addColorStop(0, 'rgba(160,190,255,0.85)');
		tailGradient.addColorStop(0.15, 'rgba(120,160,255,0.6)');
		tailGradient.addColorStop(0.4, 'rgba(80,120,255,0.25)');
		tailGradient.addColorStop(1, 'rgba(40,80,255,0)');

		ctx.fillStyle = tailGradient;
		ctx.fillRect(headRadius, 0, width - headRadius, height);

		const texture = new CanvasTexture(canvas);
		texture.needsUpdate = true;

		return texture;
	}

	function createMeteor() {
		const meteor = new Mesh(meteorGeometry, meteorMaterial);
		meteor.renderOrder = 1;

		const angle = -Math.PI * 0.75 + (Math.random() - 0.5) * 0.15;
		meteor.rotation.z = angle + Math.PI;

		meteor.position.set(Math.random() * 30 - 10, Math.random() * 20 + 10, -Math.random() * 10);

		const speed = Math.random() * 0.18 + 0.18;

		meteor.userData = {
			vx: Math.cos(angle) * speed,
			vy: Math.sin(angle) * speed
		};

		scene.add(meteor);
		comets.push(meteor);
	}

	function animate() {
		animationId = requestAnimationFrame(animate);

		for (const meteor of comets) {
			meteor.position.x += meteor.userData.vx;
			meteor.position.y += meteor.userData.vy;

			if (meteor.position.x < -20 || meteor.position.y < -15) {
				meteor.position.x = Math.random() * 30 + 10;
				meteor.position.y = Math.random() * 20 + 10;
			}
		}

		renderer.render(scene, camera);
	}

	onMount(() => {
		scene = new Scene();

		camera = new PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 100);
		camera.position.z = 8;

		createStarDust();

		renderer = new WebGLRenderer({
			antialias: true,
			alpha: true
		});
		renderer.setPixelRatio(window.devicePixelRatio);
		renderer.setSize(window.innerWidth, window.innerHeight);
		renderer.setClearColor(0x000000, 0);
		renderer.outputColorSpace = SRGBColorSpace;

		const container = document.getElementById('comet-bg')!;
		container.appendChild(renderer.domElement);

		cometTexture = createMeteorTexture();

		meteorGeometry = new PlaneGeometry(6, 0.14);
		meteorMaterial = new MeshBasicMaterial({
			map: cometTexture,
			transparent: true,
			blending: AdditiveBlending,
			depthWrite: false,
			color: 0x8fb5ff,
			opacity: 0.9
		});

		for (let i = 0; i < 8; i++) {
			createMeteor();
		}

		animate();

		const resize = () => {
			camera.aspect = window.innerWidth / window.innerHeight;
			camera.updateProjectionMatrix();
			renderer.setSize(window.innerWidth, window.innerHeight);
		};

		window.addEventListener('resize', resize);

		return () => {
			cancelAnimationFrame(animationId);
			window.removeEventListener('resize', resize);
			renderer.dispose();
			meteorGeometry.dispose();
			meteorMaterial.dispose();
			cometTexture.dispose();
			container.removeChild(renderer.domElement);
		};
	});
</script>

<div id="comet-bg"></div>

<style>
	#comet-bg {
		position: fixed;
		inset: 0;
		z-index: 0;
		pointer-events: none;
		z-index: 5;
	}
</style>
