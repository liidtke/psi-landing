<script lang="ts">
	import '../site.css';

	let menuOpen = $state(false);

	const whatsappUrl = 'https://wa.me/5519996899619';
	const phoneHref = 'tel:+5519996899619';
	const email = 'majulia.marques@gmail.com';
	const instagramUrl = 'https://instagram.com/psi.majumarques';
	const year = new Date().getFullYear();

	const benefits = [
		'Manejo da ansiedade elevada',
		'Manejo das emoções',
		'Superação de limitações',
		'Autoconhecimento',
		'Ressignificação de traumas do passado',
		'Desenvolvimento de habilidades sociais',
		'Reconhecimento do seu propósito de vida',
		'Identificação de pontos frágeis',
		'Atendimento para todas as idades. Presencial e/ou online.'
	];

	const faqs = [
		{
			question: 'Como funciona a terapia?',
			answer:
				'A terapia é sempre elaborada com base na queixa do(a) paciente. Não existe uma regra única, uma vez que as pessoas não são iguais. Suas dúvidas e aflições não são as mesmas, e por isso, é necessário um atendimento personalizado para cada tipo de demanda. O importante é que o(a) paciente se sinta seguro(a) e que tenha certeza que as suas aflições serão, de fato, resolvidas. A colaboração do(a) paciente é outro ponto que merece destaque. Você precisa estar disposto(a) a se abrir na terapia e a refletir sobre as questões propostas pela psicóloga para que o tratamento seja eficaz.'
		},
		{
			question: 'Em quanto tempo verei resultados?',
			answer:
				'Quando você não está se sentindo bem, a ânsia para melhorar pode ser grande. Entretanto, quando se trata de terapia, não há como definir um prazo com exatidão. Existem estimativas de duração de acompanhamento psicoterapêutico, mas como cada paciente tem a sua própria personalidade e desafios, é preciso analisar cada caso separadamente.'
		},
		{
			question: 'Aceita convênio?',
			answer: 'Forneço recibo para convênios que trabalham com a modalidade de reembolso.'
		},
		{
			question: 'Posso remarcar a minha consulta?',
			answer:
				'Qualquer consulta poderá ser remarcada através do WhatsApp, desde que a remarcação seja realizada até 24h antes do atual horário da consulta. Você poderá escolher um novo horário caso tenha disponibilidade de horários. Se houver cancelamento de última hora ou falta sem aviso prévio poderá ser cobrada uma taxa.'
		}
	];

	function closeMenu() {
		menuOpen = false;
	}

	function handleKeydown(event: KeyboardEvent) {
		if (event.key === 'Escape') {
			menuOpen = false;
		}
	}
</script>

<svelte:head>
	<title>Psicóloga Maria Júlia Marques</title>
</svelte:head>

<svelte:window onkeydown={handleKeydown} />

<a class="skip-link" href="#conteudo">Ir para o conteúdo</a>

<header class="site-header">
	<nav class="nav container" aria-label="Navegação principal">
		<a class="brand" href="#inicio" onclick={closeMenu}>
			<span class="brand-name">Maria Júlia Marques</span>
			<span class="brand-role">Psicologia Clínica</span>
		</a>

		<div class="nav-links">
			<a href="#beneficios">Benefícios</a>
			<a href="#abordagem">Abordagem</a>
			<a href="#duvidas">Dúvidas</a>
			<a
				class="btn btn-primary btn-small"
				href={whatsappUrl}
				target="_blank"
				rel="noopener noreferrer"
			>
				Contato
			</a>
		</div>

		<button
			class="menu-toggle"
			type="button"
			aria-controls="menu-mobile"
			aria-expanded={menuOpen}
			aria-label={menuOpen ? 'Fechar menu' : 'Abrir menu'}
			onclick={() => (menuOpen = !menuOpen)}
		>
			{#if menuOpen}
				<svg viewBox="0 0 24 24" width="24" height="24" aria-hidden="true">
					<path
						d="M6 6l12 12M18 6L6 18"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
					/>
				</svg>
			{:else}
				<svg viewBox="0 0 24 24" width="24" height="24" aria-hidden="true">
					<path
						d="M4 7h16M4 12h16M4 17h16"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
					/>
				</svg>
			{/if}
		</button>
	</nav>

	{#if menuOpen}
		<div class="mobile-menu" id="menu-mobile">
			<a href="#beneficios" onclick={closeMenu}>Benefícios</a>
			<a href="#abordagem" onclick={closeMenu}>Abordagem</a>
			<a href="#duvidas" onclick={closeMenu}>Dúvidas</a>
			<a
				class="btn btn-primary"
				href={whatsappUrl}
				target="_blank"
				rel="noopener noreferrer"
				onclick={closeMenu}
			>
				Entrar em contato
			</a>
		</div>
	{/if}
</header>

<main id="conteudo">
	<section class="hero" id="inicio">
		<div class="container hero-grid">
			<div class="hero-copy">
				<p class="eyebrow">Especialista em Psicologia Clínica</p>
				<h1>Psicóloga <em>Maria Júlia Marques</em></h1>

				<figure class="quote">
					<blockquote>
						“Quando a situação for boa, desfrute-a. Quando a situação for ruim, transforme-a. Quando
						a situação não puder ser transformada, transforme-se.”
					</blockquote>
					<figcaption>Viktor Frankl</figcaption>
				</figure>

				<div class="hero-actions">
					<a class="btn btn-primary" href={whatsappUrl} target="_blank" rel="noopener noreferrer">
						Entrar em contato
						<svg viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
							<path
								d="M5 12h14M13 6l6 6-6 6"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
							/>
						</svg>
					</a>
					<a class="btn btn-ghost" href="#abordagem">Conhecer a abordagem</a>
				</div>
			</div>

			<div class="hero-media">
				<div class="portrait-frame">
					<img
						src="/me.jpg"
						alt="Retrato da psicóloga Maria Júlia Marques"
						width="940"
						height="1341"
					/>
				</div>
				<p class="hero-badge">
					<span class="dot" aria-hidden="true"></span>
					Atendimento presencial e online
				</p>
			</div>
		</div>
	</section>

	<section class="section section-green" id="beneficios">
		<div class="container">
			<div class="section-head">
				<p class="eyebrow light">Terapia</p>
				<h2>Possíveis benefícios da terapia</h2>
				<p class="lead light">
					Alguns dos pontos que podem ser trabalhados ao longo do processo terapêutico.
				</p>
			</div>

			<ul class="benefit-list">
				{#each benefits as benefit (benefit)}
					<li>
						<span class="check" aria-hidden="true">
							<svg viewBox="0 0 24 24" width="14" height="14">
								<path
									d="M5 12.5l4.5 4.5L19 7.5"
									fill="none"
									stroke="currentColor"
									stroke-width="2.5"
									stroke-linecap="round"
									stroke-linejoin="round"
								/>
							</svg>
						</span>
						{benefit}
					</li>
				{/each}
			</ul>

			<div class="callout">
				<p>Forneço recibo para convênios que trabalham com a modalidade de reembolso.</p>
			</div>

			<a class="btn btn-light" href={whatsappUrl} target="_blank" rel="noopener noreferrer">
				Entrar em contato
			</a>
		</div>
	</section>

	<section class="section" id="abordagem">
		<div class="container">
			<div class="section-head">
				<p class="eyebrow">Abordagem</p>
				<h2>Logoterapia</h2>
				<p class="lead">Terapia realizada com base na abordagem da Logoterapia.</p>
			</div>

			<div class="info-grid">
				<article class="info-card">
					<h3>O que é Logoterapia?</h3>
					<p>
						A Logoterapia é uma abordagem dentro das humanistas. Ela estimula o(a) paciente a
						desenvolver sua autonomia e a responsabilidade pessoal diante dos dilemas do dia a dia.
						Associado a isso, também estimula o entendimento de quais os sentidos de sua vida e como
						isso se relaciona com a satisfação e felicidade pessoal.
					</p>
				</article>

				<article class="info-card">
					<h3>Quais problemas podem ser trabalhados em psicoterapia?</h3>
					<p>
						Ansiedade elevada, T.O.C. (Transtorno Obsessivo Compulsivo), Fobias/medos, Traumas,
						Depressão, Estresse, Problemas sociais, Dependência emocional, Insegurança, Baixa
						autoestima, Transtorno do Espectro Autista, Dificuldades sexuais, entre outros.
					</p>
				</article>
			</div>
		</div>
	</section>

	<section class="section section-dark" id="contato">
		<div class="container">
			<div class="section-head">
				<p class="eyebrow light">Contato</p>
				<h2>Vamos conversar?</h2>
				<p class="lead light">
					Escolha o canal que preferir para tirar dúvidas ou agendar uma consulta.
				</p>
			</div>

			<div class="contact-grid">
				<a class="contact-card" href={whatsappUrl} target="_blank" rel="noopener noreferrer">
					<span class="icon-tile" aria-hidden="true">
						<img src="/whats.svg" alt="" width="26" height="26" />
					</span>
					<span class="contact-info">
						<span class="contact-label">WhatsApp</span>
						<span class="contact-value">(19) 99689-9619</span>
					</span>
				</a>

				<a class="contact-card" href={phoneHref}>
					<span class="icon-tile" aria-hidden="true">
						<svg viewBox="0 0 24 24" width="22" height="22">
							<path
								d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"
								fill="none"
								stroke="currentColor"
								stroke-width="1.8"
								stroke-linecap="round"
								stroke-linejoin="round"
							/>
						</svg>
					</span>
					<span class="contact-info">
						<span class="contact-label">Telefone</span>
						<span class="contact-value">(19) 99689-9619</span>
					</span>
				</a>

				<a class="contact-card" href="mailto:{email}">
					<span class="icon-tile" aria-hidden="true">
						<svg viewBox="0 0 24 24" width="22" height="22">
							<rect
								x="3"
								y="5"
								width="18"
								height="14"
								rx="2"
								fill="none"
								stroke="currentColor"
								stroke-width="1.8"
							/>
							<path
								d="M3.5 7l8.5 6 8.5-6"
								fill="none"
								stroke="currentColor"
								stroke-width="1.8"
								stroke-linecap="round"
								stroke-linejoin="round"
							/>
						</svg>
					</span>
					<span class="contact-info">
						<span class="contact-label">E-mail</span>
						<span class="contact-value">{email}</span>
					</span>
				</a>

				<a class="contact-card" href={instagramUrl} target="_blank" rel="noopener noreferrer">
					<span class="icon-tile" aria-hidden="true">
						<svg viewBox="0 0 24 24" width="22" height="22">
							<rect
								x="3"
								y="3"
								width="18"
								height="18"
								rx="5"
								fill="none"
								stroke="currentColor"
								stroke-width="1.8"
							/>
							<circle cx="12" cy="12" r="4" fill="none" stroke="currentColor" stroke-width="1.8" />
							<circle cx="17.5" cy="6.5" r="1.2" fill="currentColor" />
						</svg>
					</span>
					<span class="contact-info">
						<span class="contact-label">Instagram</span>
						<span class="contact-value">@psi.majumarques</span>
					</span>
				</a>
			</div>
		</div>
	</section>

	<section class="section" id="duvidas">
		<div class="container narrow">
			<div class="section-head">
				<p class="eyebrow">Perguntas frequentes</p>
				<h2>Dúvidas frequentes</h2>
			</div>

			<div class="faq-list">
				{#each faqs as faq (faq.question)}
					<details class="faq-item">
						<summary>
							<span>{faq.question}</span>
							<svg class="chevron" viewBox="0 0 24 24" width="20" height="20" aria-hidden="true">
								<path
									d="M6 9l6 6 6-6"
									fill="none"
									stroke="currentColor"
									stroke-width="2"
									stroke-linecap="round"
									stroke-linejoin="round"
								/>
							</svg>
						</summary>
						<p>{faq.answer}</p>
					</details>
				{/each}
			</div>

			<div class="faq-cta">
				<a class="btn btn-primary" href={whatsappUrl} target="_blank" rel="noopener noreferrer">
					Entrar em contato
				</a>
			</div>
		</div>
	</section>

	<section class="notice">
		<div class="container">
			<p>
				<strong>Atenção:</strong> Este site não oferece atendimento imediato a pessoas em crise suicida.
				Em caso de crise ligue para o CVV 188. Em caso de emergência, procure o hospital mais próximo.
				Havendo risco de morte, ligue imediatamente para o SAMU (telefone 192).
			</p>
		</div>
	</section>
</main>

<footer class="footer">
	<div class="container footer-inner">
		<p>© {year} Maria Júlia Marques · Psicologia Clínica</p>
	</div>
</footer>

<style>
	.container {
		width: min(100% - 2.5rem, 1120px);
		margin-inline: auto;
	}

	.narrow {
		width: min(100% - 2.5rem, 800px);
	}

	.skip-link {
		position: absolute;
		left: 1rem;
		top: -4rem;
		z-index: 100;
		padding: 0.75rem 1rem;
		border-radius: var(--radius-sm);
		background: var(--green-900);
		color: #fff;
		text-decoration: none;
		font-weight: 600;
	}

	.skip-link:focus {
		top: 1rem;
	}

	/* Header / navigation */
	.site-header {
		position: sticky;
		top: 0;
		z-index: 50;
		background: rgba(247, 244, 238, 0.86);
		backdrop-filter: blur(14px);
		-webkit-backdrop-filter: blur(14px);
		border-bottom: 1px solid rgba(29, 43, 38, 0.08);
	}

	.nav {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1.5rem;
		min-height: 4.5rem;
	}

	.brand {
		display: flex;
		flex-direction: column;
		line-height: 1.15;
		text-decoration: none;
		color: var(--ink);
	}

	.brand-name {
		font-family: var(--font-display);
		font-size: 1.2rem;
		font-weight: 600;
		letter-spacing: -0.01em;
	}

	.brand-role {
		font-size: 0.7rem;
		font-weight: 600;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: var(--green-600);
	}

	.nav-links {
		display: none;
		align-items: center;
		gap: 1.75rem;
	}

	.nav-links > a:not(.btn) {
		font-size: 0.95rem;
		font-weight: 500;
		color: var(--muted);
		text-decoration: none;
		transition: color 0.2s ease;
	}

	.nav-links > a:not(.btn):hover {
		color: var(--green-700);
	}

	.menu-toggle {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 2.9rem;
		height: 2.9rem;
		border: 1px solid var(--line);
		border-radius: var(--radius-sm);
		background: var(--surface);
		color: var(--ink);
		cursor: pointer;
	}

	.mobile-menu {
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
		padding: 0.75rem 1.25rem 1.25rem;
		border-top: 1px solid rgba(29, 43, 38, 0.08);
		background: var(--bg);
	}

	.mobile-menu > a:not(.btn) {
		padding: 0.85rem 0.25rem;
		border-bottom: 1px solid var(--line);
		font-weight: 500;
		text-decoration: none;
		color: var(--ink);
	}

	.mobile-menu .btn {
		margin-top: 0.9rem;
		width: 100%;
	}

	/* Buttons */
	.btn {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		gap: 0.5rem;
		min-height: 3.1rem;
		padding: 0.8rem 1.5rem;
		border: 1px solid transparent;
		border-radius: var(--radius-pill);
		font-size: 0.95rem;
		font-weight: 600;
		line-height: 1.2;
		text-align: center;
		text-decoration: none;
		cursor: pointer;
		transition:
			background-color 0.2s ease,
			color 0.2s ease,
			border-color 0.2s ease,
			transform 0.2s ease;
	}

	.btn:hover {
		transform: translateY(-1px);
	}

	.btn-primary {
		background: var(--green-700);
		border-color: var(--green-700);
		color: #fff;
		box-shadow: 0 8px 20px rgba(31, 81, 71, 0.22);
	}

	.btn-primary:hover {
		background: var(--green-900);
		border-color: var(--green-900);
	}

	.btn-ghost {
		background: transparent;
		border-color: rgba(29, 43, 38, 0.18);
		color: var(--ink);
	}

	.btn-ghost:hover {
		background: var(--surface);
		border-color: rgba(29, 43, 38, 0.3);
	}

	.btn-light {
		background: #fff;
		border-color: #fff;
		color: var(--green-800);
	}

	.btn-light:hover {
		background: var(--gold-soft);
		border-color: var(--gold-soft);
	}

	.btn-small {
		min-height: 2.6rem;
		padding: 0.55rem 1.15rem;
		font-size: 0.9rem;
	}

	/* Hero */
	.hero {
		position: relative;
		overflow: hidden;
		padding: clamp(2.5rem, 6vw, 5rem) 0 clamp(3.5rem, 7vw, 6rem);
		background:
			radial-gradient(circle at 12% 8%, rgba(198, 165, 105, 0.16), transparent 32rem),
			linear-gradient(180deg, #f9f7f2 0%, var(--bg) 100%);
	}

	.hero-grid {
		display: grid;
		grid-template-columns: 1fr;
		gap: 3rem;
		align-items: center;
	}

	.eyebrow {
		display: inline-flex;
		align-items: center;
		gap: 0.55rem;
		margin-bottom: 1rem;
		font-size: 0.78rem;
		font-weight: 700;
		letter-spacing: 0.15em;
		text-transform: uppercase;
		color: var(--green-600);
	}

	.eyebrow::before {
		content: '';
		width: 1.6rem;
		height: 1px;
		background: currentColor;
	}

	.eyebrow.light {
		color: var(--gold);
	}

	.hero h1,
	.section-head h2 {
		font-family: var(--font-display);
		font-weight: 600;
		line-height: 1.08;
		letter-spacing: -0.02em;
		color: var(--ink);
	}

	.hero h1 {
		font-size: clamp(2.35rem, 7vw, 4.1rem);
		max-width: 14ch;
	}

	.hero h1 em {
		display: block;
		font-style: italic;
		font-weight: 500;
		color: var(--green-700);
	}

	.quote {
		margin: 1.75rem 0 0;
		max-width: 36rem;
		padding-left: 1.1rem;
		border-left: 3px solid var(--gold);
	}

	.quote blockquote {
		font-size: clamp(1rem, 2.2vw, 1.08rem);
		color: var(--muted);
	}

	.quote figcaption {
		margin-top: 0.6rem;
		font-size: 0.82rem;
		font-weight: 600;
		letter-spacing: 0.08em;
		text-transform: uppercase;
		color: var(--green-700);
	}

	.quote figcaption::before {
		content: '— ';
	}

	.hero-actions {
		display: flex;
		flex-wrap: wrap;
		gap: 0.85rem;
		margin-top: 2rem;
	}

	.hero-media {
		position: relative;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-self: center;
		width: 100%;
		max-width: 26rem;
	}

	.portrait-frame {
		position: relative;
		width: 100%;
		overflow: hidden;
		border-radius: 9rem 9rem var(--radius-lg) var(--radius-lg);
		border: 6px solid rgba(255, 255, 255, 0.75);
		box-shadow: var(--shadow-md);
		background: var(--surface-soft);
	}

	.portrait-frame img {
		width: 100%;
		height: auto;
		aspect-ratio: 4 / 5;
		object-fit: cover;
		object-position: center 18%;
	}

	.hero-media::before {
		content: '';
		position: absolute;
		inset: auto -1.5rem -1.5rem auto;
		width: 11rem;
		height: 11rem;
		border-radius: 50%;
		background: rgba(198, 165, 105, 0.22);
		z-index: -1;
	}

	.hero-badge {
		position: relative;
		display: inline-flex;
		align-items: center;
		gap: 0.55rem;
		margin-top: -1.4rem;
		padding: 0.7rem 1.1rem;
		border-radius: var(--radius-pill);
		background: var(--surface);
		box-shadow: var(--shadow-sm);
		font-size: 0.85rem;
		font-weight: 600;
		color: var(--green-800);
		z-index: 1;
	}

	.hero-badge .dot {
		width: 0.5rem;
		height: 0.5rem;
		border-radius: 50%;
		background: #58a77f;
		box-shadow: 0 0 0 4px rgba(88, 167, 127, 0.18);
	}

	/* Sections */
	.section {
		padding: clamp(3.75rem, 8vw, 6.5rem) 0;
	}

	.section-green {
		background: var(--green-800);
		color: #f4f1ea;
	}

	.section-dark {
		background: var(--green-950);
		color: #f4f1ea;
	}

	.section-head {
		max-width: 44rem;
		margin-bottom: 2.5rem;
	}

	.section-head h2 {
		font-size: clamp(1.9rem, 4.5vw, 2.8rem);
	}

	.section-green .section-head h2,
	.section-dark .section-head h2 {
		color: #fff;
	}

	.lead {
		margin-top: 0.9rem;
		font-size: 1.08rem;
		color: var(--muted);
	}

	.lead.light {
		color: rgba(244, 241, 234, 0.78);
	}

	/* Benefits */
	.benefit-list {
		display: grid;
		grid-template-columns: 1fr;
		gap: 0.75rem 1.25rem;
	}

	.benefit-list li {
		display: flex;
		align-items: flex-start;
		gap: 0.8rem;
		padding: 0.9rem 1rem;
		border-radius: var(--radius-sm);
		background: rgba(255, 255, 255, 0.07);
		border: 1px solid rgba(255, 255, 255, 0.08);
		font-size: 0.98rem;
	}

	.check {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		flex: 0 0 auto;
		width: 1.45rem;
		height: 1.45rem;
		margin-top: 0.1rem;
		border-radius: 50%;
		background: var(--gold);
		color: var(--green-950);
	}

	.callout {
		margin: 2rem 0 1.75rem;
		padding: 1.1rem 1.25rem;
		border-radius: var(--radius-md);
		border: 1px solid rgba(198, 165, 105, 0.45);
		background: rgba(198, 165, 105, 0.12);
		font-size: 0.98rem;
		color: #f6f2e9;
	}

	/* Approach */
	.info-grid {
		display: grid;
		grid-template-columns: 1fr;
		gap: 1.25rem;
	}

	.info-card {
		padding: clamp(1.4rem, 3vw, 2rem);
		border-radius: var(--radius-md);
		background: var(--surface);
		border: 1px solid var(--line);
		box-shadow: var(--shadow-sm);
	}

	.info-card h3 {
		margin-bottom: 0.8rem;
		font-family: var(--font-display);
		font-size: 1.3rem;
		font-weight: 600;
		line-height: 1.25;
		color: var(--green-800);
	}

	.info-card p {
		color: var(--muted);
		font-size: 0.98rem;
	}

	/* Contact */
	.contact-grid {
		display: grid;
		grid-template-columns: 1fr;
		gap: 0.9rem;
	}

	.contact-card {
		display: flex;
		align-items: center;
		gap: 1rem;
		min-height: 5rem;
		padding: 1.1rem 1.25rem;
		border-radius: var(--radius-md);
		border: 1px solid rgba(255, 255, 255, 0.12);
		background: rgba(255, 255, 255, 0.05);
		text-decoration: none;
		color: #fff;
		transition:
			background-color 0.2s ease,
			border-color 0.2s ease,
			transform 0.2s ease;
	}

	.contact-card:hover {
		background: rgba(255, 255, 255, 0.1);
		border-color: rgba(198, 165, 105, 0.55);
		transform: translateY(-2px);
	}

	.icon-tile {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		flex: 0 0 auto;
		width: 2.8rem;
		height: 2.8rem;
		border-radius: var(--radius-sm);
		background: rgba(255, 255, 255, 0.1);
		color: var(--gold);
	}

	.icon-tile img {
		width: 1.65rem;
		height: 1.65rem;
	}

	.contact-info {
		display: flex;
		flex-direction: column;
		line-height: 1.3;
		min-width: 0;
	}

	.contact-label {
		font-size: 0.75rem;
		font-weight: 600;
		letter-spacing: 0.1em;
		text-transform: uppercase;
		color: rgba(244, 241, 234, 0.62);
	}

	.contact-value {
		margin-top: 0.15rem;
		font-size: 0.98rem;
		font-weight: 600;
		overflow-wrap: anywhere;
	}

	/* FAQ */
	.faq-list {
		display: flex;
		flex-direction: column;
		gap: 0.8rem;
	}

	.faq-item {
		border-radius: var(--radius-md);
		border: 1px solid var(--line);
		background: var(--surface);
		box-shadow: var(--shadow-sm);
		overflow: hidden;
	}

	.faq-item summary {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		min-height: 3.5rem;
		padding: 1.1rem 1.25rem;
		font-weight: 600;
		color: var(--ink);
		cursor: pointer;
		list-style: none;
	}

	.faq-item summary::-webkit-details-marker {
		display: none;
	}

	.faq-item summary:hover {
		color: var(--green-700);
	}

	.faq-item summary .chevron {
		flex: 0 0 auto;
		color: var(--green-600);
		transition: transform 0.2s ease;
	}

	.faq-item[open] summary .chevron {
		transform: rotate(180deg);
	}

	.faq-item p {
		padding: 0 1.25rem 1.25rem;
		font-size: 0.97rem;
		color: var(--muted);
	}

	.faq-cta {
		display: flex;
		justify-content: center;
		margin-top: 2.25rem;
	}

	/* Notice */
	.notice {
		padding: 1.5rem 0;
		background: var(--surface-soft);
		border-top: 1px solid var(--line);
	}

	.notice p {
		max-width: 52rem;
		margin-inline: auto;
		font-size: 0.88rem;
		line-height: 1.6;
		color: var(--muted);
		text-align: center;
	}

	.notice strong {
		color: var(--ink);
	}

	.footer {
		padding: 1.5rem 0 2rem;
		background: var(--surface-soft);
	}

	.footer-inner p {
		font-size: 0.82rem;
		color: var(--muted);
		text-align: center;
	}

	/* Responsive */
	@media (min-width: 640px) {
		.benefit-list {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}

		.contact-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}

	@media (min-width: 640px) {
		.container,
		.narrow {
			width: min(100% - 3.5rem, 1120px);
		}

		.narrow {
			width: min(100% - 3.5rem, 800px);
		}
	}

	@media (min-width: 900px) {
		.nav-links {
			display: flex;
		}

		.menu-toggle,
		.mobile-menu {
			display: none;
		}

		.hero-grid {
			grid-template-columns: minmax(0, 1.05fr) minmax(0, 0.95fr);
			gap: clamp(2.5rem, 6vw, 5rem);
		}

		.hero-media {
			justify-self: end;
		}

		.info-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
			gap: 1.5rem;
		}

		.section-head {
			margin-bottom: 3rem;
		}
	}

	@media (max-width: 480px) {
		.hero-actions {
			flex-direction: column;
		}

		.hero-actions .btn {
			width: 100%;
		}

		.brand-name {
			font-size: 1.05rem;
		}
	}
</style>
