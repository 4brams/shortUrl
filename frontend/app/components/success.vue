<template>
	<div id="bg">
		<div :class="{ formMobile: isMobile, form: !isMobile }">
			<h1>Short URL</h1>
			<a :href="`${shortUrl}`">{{ shortUrl }}</a>
			<canvas ref="qrCanvas"></canvas>
		</div>
	</div>
</template>

<script setup>
import QRCode from "qrcode";

const isMobile = ref(false);
const shortUrl = ref("");
const qrCanvas = ref(null);
const props = defineProps({
	name: String,
});

async function generateQR() {
	await QRCode.toCanvas(qrCanvas.value, shortUrl.value, {
		width: 256,
		margin: 2,
		errorCorrectionLevel: "H",
		color: {
			dark: "#202020", // QR Code 顏色
			light: "#f9faf9", // 背景顏色
		},
	});
}

onMounted(() => {
	const domainName = window.location.origin;
	if (domainName[domainName.length - 1] == "/") {
		shortUrl.value = `${window.location.origin}${props.name}`;
	} else {
		shortUrl.value = `${window.location.origin}/${props.name}`;
	}

	generateQR();

	if (window.innerWidth <= window.innerHeight) {
		isMobile.value = true;
	} else {
		isMobile.value = false;
	}
});
</script>

<style scoped>
canvas {
	width: 100%;
	aspect-ratio: 1/1;
	border-radius: 0;
}

#bg {
	width: 100vw;
	height: 100vh;
	background-color: var(--sblack);
	display: flex;
	align-items: center;
	justify-content: center;
	position: fixed;
	top: 0;
	left: 0;
}
.form {
	width: auto;
	height: auto;
	background-color: var(--sblue);
	border-radius: 1rem;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: space-between;
	padding: 3rem;
	gap: 1rem;
}
.formMobile {
	width: auto;
	height: auto;
	margin-bottom: 20vh;
	background-color: var(--sblue);
	border-radius: 1rem;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: space-between;
	padding: 3rem;
	gap: 1rem;
}
h1 {
	color: var(--sblack);
}
a {
	color: var(--sblack);
	font-size: 1.5rem;
	text-decoration: underline;
}
</style>
