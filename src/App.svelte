<script lang="ts">
	import './app.css';
	import { localStore } from './lib/localStore.svelte';
	import { subjectsByYear, plansByYear, withSavedStatuses, type Requirement, type Subject } from './lib/subjects';
	import * as htmlToImage from 'html-to-image';
	import { tick } from 'svelte';

	const subjects = localStore('subjects', subjectsByYear);
	subjects.value = withSavedStatuses(subjects.value);
	const plans = localStore('plans', plansByYear);

	let modalVisible = $state(false);

	const reset = () => {
		subjects.value = withSavedStatuses();
		plans.value = { 1: 2025, 2: 2025, 3: 2025, 4: 2025 };
	};

	function toggleStatus(year: number, id: number) {
		const list = subjects.value?.[year] ?? [];
		const subject = list.find((s) => s.id === id);
		if (!subject) return;

		subject.status =
			subject.status === 'normal'
				? 'regular'
				: subject.status === 'regular'
					? 'approved'
					: 'normal';

		subjects.value = { ...subjects.value };
	}

	function hasRequiredStatus(subjects: Subject[], requirement: Requirement): boolean {
		const target = subjects.find((s) => s.id === requirement.subjectId);
		if (!target) return false;

		// If required is "regular", either "regular" or "approved" are acceptable.
		if (requirement.requiredStatus === 'regular') {
			return target.status === 'regular' || target.status === 'approved';
		}
		// If required is "approved", must be approved.
		return target.status === 'approved';
	}

	function countRegularized(subject: Subject, allSubjects: Subject[]): number {
		return allSubjects.filter(
			(s) => s.id !== subject.id && (s.status === 'regular' || s.status === 'approved')
		).length;
	}

	function meetsMinRegularized(subject: Subject, allSubjects: Subject[]): boolean {
		return !subject.minRegularized || countRegularized(subject, allSubjects) >= subject.minRegularized;
	}

	function canEnroll(subject: Subject, allSubjects: Subject[]): boolean {
		return subject.requiredToEnroll.every((req) => hasRequiredStatus(allSubjects, req));
	}

	function canApprove(subject: Subject, allSubjects: Subject[]): boolean {
		return subject.requiredToApprove.every((req) => hasRequiredStatus(allSubjects, req));
	}

	type DisabledResult = {
		disabled: boolean;
		reason?: string;
	};

	function isDisabled(subject: Subject, allSubjects: Subject[]): DisabledResult {
		if (subject.status !== 'approved' && !meetsMinRegularized(subject, allSubjects)) {
			return {
				disabled: true,
				reason: `Requiere ${subject.minRegularized} materias regularizadas (tenés ${countRegularized(subject, allSubjects)})`
			};
		}

		if (subject.status === 'normal' && !canEnroll(subject, allSubjects)) {
			return { disabled: true, reason: 'Faltan correlativas para cursar' };
		}

		if (subject.status === 'regular' && !canApprove(subject, allSubjects)) {
			return { disabled: true, reason: 'Faltan correlativas para aprobar' };
		}

		return { disabled: false };
	}

	function togglePlan(year: number) {
		const newPlan = plans.value?.[year] === 2025 ? 1989 : 2025;
		plans.value = { ...plans.value, [year]: newPlan };
	}

	async function exportAsImage() {
		const node = document.getElementById('print-area');
		if (!node) return;

		document.body.classList.add('export-mode');

		await tick();

		try {
			const dataUrl = await htmlToImage.toPng(node, {
				cacheBust: true,
				backgroundColor: '#ffffff',
				width: 1920,
				quality: 1,
				pixelRatio: 2
			});

			const link = document.createElement('a');
			link.download = 'Correlativas-Diseño-Industrial-FAUD.png';
			link.href = dataUrl;
			link.click();
		} catch (err) {
			console.error('Error exporting image:', err);
		} finally {
			document.body.classList.remove('export-mode');
			document.documentElement.scrollLeft = 0;
		}
	}

	function approveYear(year: number) {
		for (let y = 1; y < year; y++) {
			const prevList = subjects.value?.[y] ?? [];
			prevList.forEach((subject) => {
				subject.status = 'approved';
			});
		}
		const list = subjects.value?.[year] ?? [];
		list.forEach((subject) => {
			subject.status = 'approved';
		});
		subjects.value = { ...subjects.value };
	}
</script>

<main id="print-area" class="bg-white w-full flex flex-col items-center min-h-dvh pb-8">
	<div class="w-full flex items-center justify-center h-fit bg-[#224567] mb-4 p-4">
		<img src="logo-simulador-correlativas.png" alt="Logo FAUD" class="w-auto max-h-10 md:h-10" />
	</div>

	<div class="flex flex-col items-center mb-4 md:mb-8 mt-4 text-gray-700">
		<h1 class="text-xl md:text-3xl font-bold mb-2">
			Simulador de Correlatividades para Diseño Industrial - FAUD
		</h1>
		<p class="text-sm md:text-base text-gray-700">
			Simulá tu situación académica y despejá todas las dudas!<br />
			Cambiá el estado de las materias <b>haciendo click</b> en ellas. Alterná el plan de estudios
			con el <b>botón correspondiente</b>.<br />
			Podés completar cada año automáticamente con el botón <b>"Aprobar Año"</b>.
		</p>
	</div>
	<div
		class="flex flex-col items-center justify-center md:justify-between gap-4 mb-2 md:mb-4"
	>
		<div class="flex items-center justify-center gap-2 md:gap-4">
			<button
				onclick={() => {
					window.open(
						'https://faud.unc.edu.ar/wp-content/blogs.dir/3/files/sites/3/IF-2025-00740914-UNC-SAFAUD-1.pdf',
						'_blank'
					);
				}}
				class="print-hide whitespace-nowrap text-sm px-4 py-2 text-white bg-[#224567] rounded hover:opacity-75"
			>
				⚖️ <span class="hidden lg:inline">Equivalencias</span>
			</button>
			<button
				onclick={() => {
					window.open(
						'https://faud.unc.edu.ar/coordinacion-de-proyeccion-curricular/diseno-industrial-plan-de-estudios1/',
						'_blank'
					);
				}}
				class="print-hide whitespace-nowrap text-sm px-4 py-2 text-white bg-[#224567] rounded hover:opacity-75"
			>
				🔎 <span class="hidden lg:inline">Más info</span>
			</button>

			<button
				onclick={() => {
					modalVisible = true;
				}}
				class="print-hide whitespace-nowrap text-sm px-4 py-2 text-white bg-[#224567] rounded hover:opacity-75"
			>
				ℹ️ <span class="hidden lg:inline">Normas</span>
			</button>

			<!-- Modal -->
			{#if modalVisible}
				<div
					class="fixed inset-0 z-50 bg-black/50 flex items-center justify-center"
					role="dialog"
					aria-modal="true"
					aria-labelledby="modal-title"
					onclick={() => (modalVisible = false)}
					onkeydown={(e: KeyboardEvent) => {
						if (e.key === 'Escape' || e.key === ' ') {
							e.preventDefault();
							modalVisible = false;
						}
					}}
					tabindex="0"
				>
					<div
						role="button"
						tabindex="0"
						class="bg-white p-6 rounded-lg shadow-lg max-w-md w-[90%] text-gray-600 text-start"
						onclick={(e) => e.stopPropagation()}
						onkeydown={(e: KeyboardEvent) => e.stopPropagation()}
					>
						<h2 id="modal-title" class="font-bold text-center text-lg mb-2">
							Régimen de Correlatividades
						</h2>
						<p class="text-sm mb-2">
							La comunidad estudiantil de la Licenciatura en Diseño Industrial podrá cursar hasta
							<strong>6 asignaturas en simultáneo</strong> del plan 2025. Para acceder al cursado:
						</p>
						<ul class="list-disc pl-5 space-y-1 text-start text-sm">
							<li>
								<strong>Nivel I / Ciclo inicial:</strong> haber cumplido con las condiciones de ingreso
								a la carrera.
							</li>
							<li>
								<strong>Niveles II a IV / Ciclos medio y superior:</strong> no hay condiciones de acceso
								por nivel, sólo académicas. Se puede cursar toda materia que permita el régimen de
								correlatividades (Regular o Aprobada).
							</li>
							<li>
								<strong>Electivas, Idioma y Práctica Profesional:</strong> requieren 10 asignaturas
								regularizadas (la Práctica, además, Diseño de Producto Sistémico aprobada).
							</li>
							<li>
								<strong>Proyecto Integrador:</strong> para cursarlo basta con sus correlativas; para
								aprobarlo hay que tener aprobadas todas las materias de la carrera, excepto la Práctica
								Profesional.
							</li>
						</ul>
						<p class="text-xs mt-3 text-gray-500">
							Cláusula transitoria: quienes cursen el Proyecto Integrador en 2026 y 2027 cuentan con 6
							mesas de examen posteriores a la regularidad para aprobarlo.
						</p>
						<div class="mt-4 flex justify-end">
							<button
								onclick={() => (modalVisible = false)}
								class="px-4 py-2 bg-[#224567] text-white rounded hover:opacity-75"
							>
								Cerrar
							</button>
						</div>
					</div>
				</div>
			{/if}
			<button
				onclick={reset}
				class="print-hide whitespace-nowrap text-sm px-4 py-2 text-white bg-[#224567] rounded hover:opacity-75"
			>
				🔄 <span class="hidden lg:inline">Reiniciar</span>
			</button>
			<button
				onclick={exportAsImage}
				class="print-hide whitespace-nowrap text-sm px-4 py-2 text-white bg-[#224567] rounded hover:opacity-75"
			>
				🖨️ <span class="hidden lg:inline">Exportar</span>
			</button>
			<button
				onclick={() => {
					window.open('https://forms.gle/ZECrjGEngpm9F2yN6', '_blank');
				}}
				class="print-hide whitespace-nowrap text-sm px-4 py-2 text-white bg-[#224567] rounded hover:opacity-75"
			>
				💬 <span class="hidden lg:inline">Feedback!</span>
			</button>
		</div>
		<div
			class="flex gap-2 md:gap-4 items-end md:items-center text-xs font-semibold"
		>
			<div class="flex items-center gap-2">
				<div class="square w-3 h-3 md:w-5 md:h-5 bg-blue-200 border-2 border-blue-500"></div>
				<span class="text-gray-700">Habilitada</span>
			</div>
			<div class="flex items-center gap-2">
				<div class="square w-3 h-3 md:w-5 md:h-5 bg-red-200 border-2 border-red-500"></div>
				<span class="text-gray-700">Inhabilitada</span>
			</div>
			<div class="flex items-center gap-2">
				<div class="square w-3 h-3 md:w-5 md:h-5 bg-yellow-200 border-2 border-yellow-500"></div>
				<span class="text-gray-700">Regular</span>
			</div>
			<div class="flex items-center gap-2">
				<div class="square w-3 h-3 md:w-5 md:h-5 bg-green-200 border-2 border-green-500"></div>
				<span class="text-gray-700">Aprobada</span>
			</div>
		</div>
	</div>
	<div class="grid grid-cols-1 md:grid-cols-4 gap-6 w-full max-w-full overflow-x-hidden">
		{#each Object.entries(subjects.value ?? {}) as [year, list]}
			{@const numericYear = +year}
			{@const allSubjects = Object.values(subjects.value ?? {}).flat()}
			{@const yearPlan = plans.value?.[numericYear]}
			<div class="space-y-4 bg-gray-400/20">
				<h2
					class="font-bold py-2 border-t-2 border-b-2 text-white bg-[#224567] text-center text-lg"
				>
					{year}º Año
				</h2>
				<div class="flex items-center justify-between px-4">
					<button
						onclick={() => togglePlan(numericYear)}
						class="px-3 py-1 rounded text-sm border-2 hover:opacity-75 font-bold shadow-lg shadow-black/20"
						class:text-purple-700={yearPlan === 1989}
						class:bg-purple-50={yearPlan === 1989}
						class:border-purple-500={yearPlan === 1989}
						class:bg-blue-50={yearPlan === 2025}
						class:border-blue-500={yearPlan === 2025}
						class:text-blue-700={yearPlan === 2025}
					>
						Plan {yearPlan}
					</button>
					<button
						class="border-2 border-green-600 rounded text-emerald-800 p-1 text-sm font-semibold hover:bg-green-50 shadow-lg shadow-black/20"
						onclick={() => approveYear(numericYear)}
						>✅ <span class="sm:inline md:hidden lg:inline">Aprobar Año</span></button
					>
				</div>
				<div class="flex flex-col items-center px-4 pb-4 space-y-4">
					{#each list as subject}
						{@const { disabled, reason } = isDisabled(subject, allSubjects)}
						<button
							onclick={() => toggleStatus(+year, subject.id)}
							{disabled}
							class="w-full font-bold p-2 rounded text-gray-700 text-sm border-2 text-left hover:opacity-75 shadow-lg shadow-black/20"
							class:bg-red-200={disabled}
							class:border-red-500={disabled}
							class:bg-green-200={subject.status === 'approved'}
							class:border-green-500={subject.status === 'approved'}
							class:bg-yellow-200={subject.status === 'regular'}
							class:border-yellow-500={subject.status === 'regular'}
							class:bg-blue-200={subject.status === 'normal'}
							class:border-blue-500={subject.status === 'normal'}
						>
							{yearPlan === 1989 && subject.oldName ? subject.oldName : subject.name}
							<span class="block text-xs text-red-900">
								{#if disabled && reason}
									<span class="block text-xs text-red-900">❗️ {reason}</span>
								{/if}
							</span>
						</button>
					{/each}
				</div>
			</div>
		{/each}
	</div>
	<a
		href="https://www.eco-sistema.net"
		target="_blank"
		class="mt-4 text-sm text-gray-600 hover:text-green-700 hover:underline transition-all"
		>Eco Sistema 🌱</a
	>
</main>

<style>
	@media print {
		#print-area {
			min-width: 0;
			width: 100%;
			box-sizing: border-box;
			grid-template-columns: repeat(4, minmax(0, 1fr));
		}
	}
</style>
