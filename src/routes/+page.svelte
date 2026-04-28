<script lang="ts">
	import { onMount, getContext } from 'svelte';
	import { goto } from '$app/navigation';
	import { toast } from 'svelte-sonner';
	import { page } from '$app/stores';

	import { userSignIn, getSessionUser, updateUserTimezone } from '$lib/apis/auths';
	import { getBackendConfig } from '$lib/apis';
	import { config, user, socket } from '$lib/stores';
	import { getUserTimezone } from '$lib/utils';

	const i18n: any = getContext('i18n');

	let scrollY = 0;
	let mounted = false;

	let loginEmail = '';
	let loginPassword = '';
	let loggingIn = false;

	const handleStart = () => {
		if ($user) {
			goto('/chatting');
		} else {
			goto('/auth');
		}
	};

	const goToSignup = () => {
		goto('/auth?form=signup');
	};

	const handleLogin = async () => {
		if (!loginEmail || !loginPassword) {
			toast.error('Email dan password wajib diisi');
			return;
		}

		loggingIn = true;
		const sessionUser = await userSignIn(loginEmail, loginPassword).catch((error) => {
			toast.error(`${error}`);
			return null;
		});

		if (sessionUser) {
			toast.success("You're now logged in.");
			if (sessionUser.token) {
				localStorage.token = sessionUser.token;
			}
			$socket?.emit('user-join', { auth: { token: sessionUser.token } });
			await user.set(sessionUser);
			await config.set(await getBackendConfig());

			const timezone = getUserTimezone();
			if (sessionUser.token && timezone) {
				updateUserTimezone(sessionUser.token, timezone);
			}

			goto('/chatting');
		}
		loggingIn = false;
	};

	const scrollTo = (id: string) => {
		const el = document.getElementById(id);
		if (el) {
			el.scrollIntoView({ behavior: 'smooth', block: 'start' });
		}
	};

	onMount(() => {
		if ($user) {
			goto('/chatting');
			return;
		}

		const prevHtmlOverflow = document.documentElement.style.overflowY;
		const prevHtmlBehavior = document.documentElement.style.overscrollBehaviorY;
		const prevBodyOverflow = document.body.style.overflowY;
		document.documentElement.style.setProperty('overflow-y', 'auto', 'important');
		document.documentElement.style.setProperty('overscroll-behavior-y', 'auto', 'important');
		document.body.style.setProperty('overflow-y', 'auto', 'important');

		mounted = true;
		const handleScroll = () => {
			scrollY = window.scrollY;
		};
		window.addEventListener('scroll', handleScroll);
		return () => {
			window.removeEventListener('scroll', handleScroll);
			document.documentElement.style.overflowY = prevHtmlOverflow;
			document.documentElement.style.overscrollBehaviorY = prevHtmlBehavior;
			document.body.style.overflowY = prevBodyOverflow;
		};
	});
</script>

<svelte:head>
	<title>Ongky Hojanto - Indonesia #1 Public Speaking Coach</title>
	<meta
		name="description"
		content="Ongky Hojanto - Master Trainer and Motivational Speaker. Personal, Performance, Profit."
	/>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700;800;900&amp;family=Inter:wght@300;400;500;600;700&amp;display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<div class="oh-root">
	<!-- NAVIGATION -->
	<nav class="oh-nav" class:scrolled={scrollY > 50}>
		<div class="oh-nav-inner">
			<div class="oh-logo">
				<span class="oh-logo-mark">OH</span>
				<span class="oh-logo-text">Ongky Hojanto</span>
			</div>
			<ul class="oh-nav-links">
				<li><button on:click={() => scrollTo('home')}>Home</button></li>
				<li><button on:click={() => scrollTo('profile')}>Profile</button></li>
				<li><button on:click={() => scrollTo('training')}>Training</button></li>
				<li><button on:click={() => scrollTo('products')}>Products</button></li>
				<li><button on:click={() => scrollTo('clients')}>Clients</button></li>
				<li><button on:click={() => scrollTo('contact')}>Contact</button></li>
			</ul>
			<button class="oh-nav-cta" on:click={handleStart}>Get Started</button>
		</div>
	</nav>

	<!-- HERO -->
	<section id="home" class="oh-hero">
		<div class="oh-hero-bg"></div>
		<div class="oh-hero-inner">
			<div class="oh-hero-grid">
				<div class="oh-hero-content" class:visible={mounted}>
					<span class="oh-eyebrow">Indonesia's #1 Public Speaking Coach</span>
					<h1 class="oh-hero-title">
						Master The Art of <span class="oh-gold">Public Speaking</span> &amp; Influence
					</h1>
					<p class="oh-hero-sub">
						Bersama Ongky Hojanto, kembangkan <strong>Personal, Performance, &amp; Profit</strong>
						Anda melalui pelatihan komunikasi, motivasi, dan public speaking kelas dunia.
					</p>
					<div class="oh-hero-actions">
						<button class="oh-btn oh-btn-ghost" on:click={() => scrollTo('profile')}>
							Pelajari Lebih Lanjut
						</button>
					</div>
					<div class="oh-hero-stats">
						<div class="oh-stat">
							<span class="oh-stat-num">15+</span>
							<span class="oh-stat-label">Tahun Pengalaman</span>
						</div>
						<div class="oh-stat">
							<span class="oh-stat-num">500+</span>
							<span class="oh-stat-label">Klien Korporat</span>
						</div>
						<div class="oh-stat">
							<span class="oh-stat-num">10K+</span>
							<span class="oh-stat-label">Peserta Training</span>
						</div>
					</div>
				</div>

				<div class="oh-hero-login" class:visible={mounted}>
					<form
						class="oh-login-card"
						on:submit|preventDefault={handleLogin}
					>
						<h3 class="oh-login-title">Masuk ke Akun Anda</h3>
						<p class="oh-login-sub">Akses materi training & dashboard</p>

						<label class="oh-field">
							<span>Email</span>
							<input
								type="email"
								bind:value={loginEmail}
								placeholder="nama@email.com"
								autocomplete="email"
								required
							/>
						</label>

						<label class="oh-field">
							<span>Password</span>
							<input
								type="password"
								bind:value={loginPassword}
								placeholder="Masukkan password"
								autocomplete="current-password"
								required
							/>
						</label>

						<button
							type="submit"
							class="oh-btn oh-btn-gold oh-btn-block"
							disabled={loggingIn}
						>
							{loggingIn ? 'Memproses...' : 'Masuk'}
						</button>

						<div class="oh-login-divider"><span>atau</span></div>

						<button type="button" class="oh-btn oh-btn-outline oh-btn-block" on:click={goToSignup}>
							Buat Akun Baru
						</button>

						<p class="oh-login-foot">
							Lupa password? <a href="/auth">Hubungi admin</a>
						</p>
					</form>
				</div>
			</div>
		</div>
		<div class="oh-hero-scroll">
			<span>Scroll</span>
			<div class="oh-scroll-line"></div>
		</div>
	</section>

	<!-- PROFILE -->
	<section id="profile" class="oh-section oh-profile">
		<div class="oh-container">
			<div class="oh-section-head">
				<span class="oh-eyebrow">About</span>
				<h2 class="oh-section-title">Tentang <span class="oh-gold">Ongky Hojanto</span></h2>
				<div class="oh-divider"></div>
			</div>
			<div class="oh-profile-grid">
				<div class="oh-profile-image">
					<div class="oh-profile-photo">
						<div class="oh-photo-frame">
							<span class="oh-photo-initials">OH</span>
						</div>
					</div>
					<div class="oh-profile-badge">
						<span>Master Trainer</span>
						<small>Certified Professional Coach</small>
					</div>
				</div>
				<div class="oh-profile-text">
					<h3>Motivator, Trainer, &amp; Public Speaking Coach</h3>
					<p>
						Ongky Hojanto adalah pakar komunikasi dan public speaking ternama di Indonesia.
						Dengan filosofi <strong>"Personal, Performance, &amp; Profit"</strong>, beliau
						telah memberdayakan ribuan profesional, eksekutif, dan organisasi untuk mencapai
						performa puncak melalui kekuatan komunikasi.
					</p>
					<p>
						Telah dipercaya oleh ratusan perusahaan besar, kementerian, dan lembaga keuangan
						terkemuka di Indonesia, beliau menghadirkan pengalaman transformatif yang
						menggabungkan teori, praktik, dan inspirasi.
					</p>
					<ul class="oh-profile-list">
						<li>
							<span class="oh-check">✓</span>
							<span>Certified NLP Practitioner &amp; Master Coach</span>
						</li>
						<li>
							<span class="oh-check">✓</span>
							<span>Pembicara di lebih dari 1.000 acara nasional</span>
						</li>
						<li>
							<span class="oh-check">✓</span>
							<span>Penulis buku best-seller motivasi &amp; komunikasi</span>
						</li>
						<li>
							<span class="oh-check">✓</span>
							<span>Trainer untuk Bank, BUMN, dan Kementerian</span>
						</li>
					</ul>
				</div>
			</div>
		</div>
	</section>

	<!-- TRAINING -->
	<section id="training" class="oh-section oh-training">
		<div class="oh-container">
			<div class="oh-section-head">
				<span class="oh-eyebrow">Programs</span>
				<h2 class="oh-section-title">Training <span class="oh-gold">Mastery</span></h2>
				<div class="oh-divider"></div>
				<p class="oh-section-sub">
					Program pelatihan komprehensif untuk mengembangkan diri, performa, dan keuntungan Anda
				</p>
			</div>
			<div class="oh-cards">
				<div class="oh-card">
					<div class="oh-card-icon">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
							<path d="M12 2v4M12 18v4M4.93 4.93l2.83 2.83M16.24 16.24l2.83 2.83M2 12h4M18 12h4M4.93 19.07l2.83-2.83M16.24 7.76l2.83-2.83" stroke-linecap="round" />
						</svg>
					</div>
					<h3>Motivation Mastery</h3>
					<p>Membangun motivasi internal yang konsisten untuk performa puncak setiap hari.</p>
				</div>
				<div class="oh-card">
					<div class="oh-card-icon">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
							<circle cx="12" cy="12" r="10" />
							<path d="M12 6v6l4 2" stroke-linecap="round" />
						</svg>
					</div>
					<h3>Mindset Mastery</h3>
					<p>Transformasi pola pikir untuk meraih hasil yang luar biasa dalam karir &amp; bisnis.</p>
				</div>
				<div class="oh-card">
					<div class="oh-card-icon">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
							<path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z" stroke-linejoin="round" />
						</svg>
					</div>
					<h3>Communication Mastery</h3>
					<p>Komunikasi efektif untuk membangun hubungan, tim, dan negosiasi yang sukses.</p>
				</div>
				<div class="oh-card oh-card-featured">
					<span class="oh-card-tag">Featured</span>
					<div class="oh-card-icon">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
							<path d="M12 1v22M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6" stroke-linecap="round" />
						</svg>
					</div>
					<h3>Public Speaking Mastery</h3>
					<p>Menguasai panggung, menyampaikan pesan dengan dampak yang kuat dan berkesan.</p>
				</div>
				<div class="oh-card">
					<div class="oh-card-icon">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
							<path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2M9 11a4 4 0 1 0 0-8 4 4 0 0 0 0 8zM23 21v-2a4 4 0 0 0-3-3.87M16 3.13a4 4 0 0 1 0 7.75" stroke-linejoin="round" />
						</svg>
					</div>
					<h3>Train The Trainer</h3>
					<p>Membentuk trainer profesional dengan teknik pengajaran kelas dunia.</p>
				</div>
				<div class="oh-card">
					<div class="oh-card-icon">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
							<path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5" stroke-linejoin="round" />
						</svg>
					</div>
					<h3>Public Speaking for Sales</h3>
					<p>Teknik presentasi yang mengkonversi prospek menjadi closing yang konsisten.</p>
				</div>
			</div>
		</div>
	</section>

	<!-- PRODUCTS -->
	<section id="products" class="oh-section oh-products">
		<div class="oh-container">
			<div class="oh-section-head">
				<span class="oh-eyebrow">Products</span>
				<h2 class="oh-section-title">Buku, Audio, &amp; <span class="oh-gold">Video</span></h2>
				<div class="oh-divider"></div>
			</div>
			<div class="oh-products-grid">
				<div class="oh-product">
					<div class="oh-product-cover oh-cover-1">
						<span>BOOK</span>
					</div>
					<h4>Public Speaking Mastery</h4>
					<p>Buku panduan lengkap untuk menguasai seni berbicara di depan umum.</p>
				</div>
				<div class="oh-product">
					<div class="oh-product-cover oh-cover-2">
						<span>AUDIO</span>
					</div>
					<h4>Motivation Audio Series</h4>
					<p>Koleksi audio motivasi harian untuk membangun mindset juara.</p>
				</div>
				<div class="oh-product">
					<div class="oh-product-cover oh-cover-3">
						<span>VIDEO</span>
					</div>
					<h4>Training Video Course</h4>
					<p>Kursus video lengkap dengan studi kasus nyata dari berbagai industri.</p>
				</div>
			</div>
		</div>
	</section>

	<!-- CLIENTS -->
	<section id="clients" class="oh-section oh-clients">
		<div class="oh-container">
			<div class="oh-section-head">
				<span class="oh-eyebrow">Trusted By</span>
				<h2 class="oh-section-title">Klien <span class="oh-gold">Terpercaya</span></h2>
				<div class="oh-divider"></div>
				<p class="oh-section-sub">
					Telah dipercaya oleh perusahaan, kementerian, dan lembaga keuangan terkemuka
				</p>
			</div>
			<div class="oh-clients-grid">
				<div class="oh-client-logo">BANK MANDIRI</div>
				<div class="oh-client-logo">BCA</div>
				<div class="oh-client-logo">BNI</div>
				<div class="oh-client-logo">BRI</div>
				<div class="oh-client-logo">PERTAMINA</div>
				<div class="oh-client-logo">TELKOM</div>
				<div class="oh-client-logo">PLN</div>
				<div class="oh-client-logo">KEMENTERIAN</div>
			</div>
			<div class="oh-testimonial">
				<svg class="oh-quote" viewBox="0 0 24 24" fill="currentColor">
					<path d="M3 21c3 0 7-1 7-8V5c0-1.25-.75-2-2-2H4c-1.25 0-2 .75-2 2v6c0 1.25.75 2 2 2h2.5c0 4-1.5 5.5-3.5 5.5V21zm14 0c3 0 7-1 7-8V5c0-1.25-.75-2-2-2h-4c-1.25 0-2 .75-2 2v6c0 1.25.75 2 2 2h2.5c0 4-1.5 5.5-3.5 5.5V21z" />
				</svg>
				<p>
					Pelatihan dari Pak Ongky Hojanto benar-benar mengubah cara tim kami berkomunikasi
					dan menyampaikan presentasi. Hasil penjualan meningkat signifikan setelah pelatihan.
				</p>
				<span class="oh-test-author">— Director, Top Indonesian Bank</span>
			</div>
		</div>
	</section>

	<!-- CTA -->
	<section id="contact" class="oh-section oh-cta">
		<div class="oh-container">
			<div class="oh-cta-box">
				<span class="oh-eyebrow oh-eyebrow-light">Get Started</span>
				<h2 class="oh-cta-title">
					Siap Tingkatkan <span class="oh-gold">Personal, Performance &amp; Profit</span> Anda?
				</h2>
				<p>
					Bergabunglah dengan ribuan profesional yang telah mengubah hidup dan karir mereka
					melalui program kami.
				</p>
				<div class="oh-cta-actions">
					<button class="oh-btn oh-btn-gold" on:click={handleStart}>
						Masuk &amp; Mulai
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
							<path d="M5 12h14M13 5l7 7-7 7" stroke-linecap="round" stroke-linejoin="round" />
						</svg>
					</button>
				</div>
			</div>
		</div>
	</section>

	<!-- FOOTER -->
	<footer class="oh-footer">
		<div class="oh-container">
			<div class="oh-footer-grid">
				<div>
					<div class="oh-logo">
						<span class="oh-logo-mark">OH</span>
						<span class="oh-logo-text">Ongky Hojanto</span>
					</div>
					<p class="oh-footer-tag">
						Personal. Performance. Profit.<br />Indonesia's #1 Public Speaking Coach.
					</p>
				</div>
				<div>
					<h5>Programs</h5>
					<ul>
						<li>Motivation Mastery</li>
						<li>Public Speaking Mastery</li>
						<li>Communication Mastery</li>
						<li>Train The Trainer</li>
					</ul>
				</div>
				<div>
					<h5>Resources</h5>
					<ul>
						<li>Books</li>
						<li>Audio Series</li>
						<li>Video Course</li>
						<li>Articles</li>
					</ul>
				</div>
				<div>
					<h5>Contact</h5>
					<ul>
						<li>Jakarta, Indonesia</li>
						<li>info@ongkyhojanto.com</li>
						<li>+62 21 0000 0000</li>
					</ul>
				</div>
			</div>
			<div class="oh-footer-bottom">
				<span>© {new Date().getFullYear()} Ongky Hojanto. All rights reserved.</span>
				<button class="oh-footer-link" on:click={handleStart}>Login / Register</button>
			</div>
		</div>
	</footer>
</div>

<style>
	:global(html) {
		overflow-y: auto !important;
		overscroll-behavior-y: auto !important;
	}

	.oh-root {
		--navy: #7f1d1d;
		--navy-deep: #4c0d0d;
		--navy-light: #991b1b;
		--gold: #dc2626;
		--gold-light: #f87171;
		--gold-deep: #b91c1c;
		--cream: #fef2f2;
		--white: #ffffff;
		--gray: #6b7280;
		--gray-light: #e5e7eb;
		--text: #1f1212;

		font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
		color: var(--text);
		background: var(--white);
		line-height: 1.6;
		min-height: 100vh;
		box-sizing: border-box;
	}

	.oh-root *,
	.oh-root *::before,
	.oh-root *::after {
		box-sizing: border-box;
	}

	.oh-container {
		max-width: 1200px;
		margin: 0 auto;
		padding: 0 24px;
	}

	/* NAV */
	.oh-nav {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		z-index: 100;
		padding: 20px 0;
		transition: all 0.3s ease;
		background: transparent;
	}
	.oh-nav.scrolled {
		background: rgba(255, 255, 255, 0.97);
		backdrop-filter: blur(10px);
		box-shadow: 0 2px 20px rgba(10, 31, 61, 0.08);
		padding: 14px 0;
	}
	.oh-nav-inner {
		max-width: 1200px;
		margin: 0 auto;
		padding: 0 24px;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 24px;
	}
	.oh-logo {
		display: flex;
		align-items: center;
		gap: 12px;
	}
	.oh-logo-mark {
		width: 40px;
		height: 40px;
		background: linear-gradient(135deg, var(--navy) 0%, var(--navy-light) 100%);
		color: var(--gold);
		display: flex;
		align-items: center;
		justify-content: center;
		font-family: 'Playfair Display', serif;
		font-weight: 800;
		font-size: 16px;
		border-radius: 6px;
		letter-spacing: 0.5px;
	}
	.oh-logo-text {
		font-family: 'Playfair Display', serif;
		font-weight: 700;
		font-size: 18px;
		color: var(--navy);
		letter-spacing: 0.3px;
	}
	.oh-nav.scrolled .oh-logo-text {
		color: var(--navy);
	}
	.oh-nav-links {
		list-style: none;
		display: flex;
		gap: 8px;
		margin: 0;
		padding: 0;
	}
	.oh-nav-links button {
		background: none;
		border: none;
		font: inherit;
		color: var(--navy);
		font-size: 14px;
		font-weight: 500;
		padding: 8px 14px;
		cursor: pointer;
		border-radius: 6px;
		transition: all 0.2s;
	}
	.oh-nav-links button:hover {
		color: var(--gold-deep);
		background: rgba(201, 161, 74, 0.08);
	}
	.oh-nav-cta {
		background: var(--navy);
		color: var(--white);
		border: none;
		padding: 10px 22px;
		border-radius: 6px;
		font-size: 14px;
		font-weight: 600;
		cursor: pointer;
		transition: all 0.25s;
		font-family: inherit;
	}
	.oh-nav-cta:hover {
		background: var(--gold-deep);
		transform: translateY(-1px);
		box-shadow: 0 6px 16px rgba(168, 132, 47, 0.3);
	}

	@media (max-width: 900px) {
		.oh-nav-links {
			display: none;
		}
	}

	/* HERO */
	.oh-hero {
		position: relative;
		min-height: 100vh;
		display: flex;
		align-items: center;
		overflow: hidden;
		padding-top: 100px;
	}
	.oh-hero-bg {
		position: absolute;
		inset: 0;
		background:
			radial-gradient(ellipse at 70% 20%, rgba(201, 161, 74, 0.12) 0%, transparent 60%),
			radial-gradient(ellipse at 20% 80%, rgba(10, 31, 61, 0.04) 0%, transparent 60%),
			linear-gradient(180deg, #fefcf6 0%, #ffffff 100%);
		z-index: -1;
	}
	.oh-hero-bg::after {
		content: '';
		position: absolute;
		inset: 0;
		background-image:
			linear-gradient(rgba(10, 31, 61, 0.03) 1px, transparent 1px),
			linear-gradient(90deg, rgba(10, 31, 61, 0.03) 1px, transparent 1px);
		background-size: 60px 60px;
		mask-image: radial-gradient(circle at 50% 30%, black 0%, transparent 70%);
	}
	.oh-hero-inner {
		max-width: 1200px;
		margin: 0 auto;
		padding: 60px 24px;
		width: 100%;
	}
	.oh-hero-grid {
		display: grid;
		grid-template-columns: 1.2fr 0.9fr;
		gap: 64px;
		align-items: center;
	}
	@media (max-width: 980px) {
		.oh-hero-grid {
			grid-template-columns: 1fr;
			gap: 40px;
		}
	}

	.oh-hero-content {
		max-width: 780px;
		opacity: 0;
		transform: translateY(30px);
		transition: all 0.8s cubic-bezier(0.16, 1, 0.3, 1);
	}
	.oh-hero-content.visible {
		opacity: 1;
		transform: translateY(0);
	}

	.oh-hero-login {
		opacity: 0;
		transform: translateY(30px);
		transition: all 0.8s cubic-bezier(0.16, 1, 0.3, 1);
		transition-delay: 0.15s;
		justify-self: end;
		width: 100%;
		max-width: 420px;
	}
	.oh-hero-login.visible {
		opacity: 1;
		transform: translateY(0);
	}
	@media (max-width: 980px) {
		.oh-hero-login {
			justify-self: center;
		}
	}

	.oh-login-card {
		background: var(--white);
		border: 1px solid var(--gray-light);
		border-radius: 12px;
		padding: 32px 28px;
		box-shadow: 0 20px 50px rgba(124, 29, 29, 0.1);
		display: flex;
		flex-direction: column;
		gap: 14px;
	}
	.oh-login-title {
		font-family: 'Playfair Display', serif;
		font-size: 24px;
		font-weight: 700;
		color: var(--navy);
		margin: 0;
	}
	.oh-login-sub {
		font-size: 14px;
		color: var(--gray);
		margin: -8px 0 8px;
	}
	.oh-field {
		display: flex;
		flex-direction: column;
		gap: 6px;
		font-size: 13px;
		color: var(--text);
		font-weight: 500;
	}
	.oh-field input {
		font: inherit;
		font-size: 15px;
		font-weight: 400;
		padding: 11px 14px;
		border: 1.5px solid var(--gray-light);
		border-radius: 8px;
		background: var(--white);
		color: var(--text);
		transition: border-color 0.2s, box-shadow 0.2s;
	}
	.oh-field input:focus {
		outline: none;
		border-color: var(--gold);
		box-shadow: 0 0 0 3px rgba(220, 38, 38, 0.12);
	}
	.oh-btn-block {
		width: 100%;
		justify-content: center;
		padding: 13px 24px;
	}
	.oh-btn-outline {
		background: transparent;
		color: var(--navy);
		border: 1.5px solid var(--gray-light);
	}
	.oh-btn-outline:hover {
		border-color: var(--gold);
		color: var(--gold-deep);
		background: rgba(220, 38, 38, 0.04);
	}
	.oh-btn[disabled] {
		opacity: 0.6;
		cursor: not-allowed;
	}
	.oh-login-divider {
		display: flex;
		align-items: center;
		gap: 12px;
		margin: 6px 0;
		color: var(--gray);
		font-size: 12px;
		text-transform: uppercase;
		letter-spacing: 1px;
	}
	.oh-login-divider::before,
	.oh-login-divider::after {
		content: '';
		flex: 1;
		height: 1px;
		background: var(--gray-light);
	}
	.oh-login-foot {
		margin: 4px 0 0;
		text-align: center;
		font-size: 13px;
		color: var(--gray);
	}
	.oh-login-foot a {
		color: var(--gold-deep);
		text-decoration: none;
		font-weight: 600;
	}
	.oh-login-foot a:hover {
		text-decoration: underline;
	}

	.oh-eyebrow {
		display: inline-block;
		font-size: 12px;
		font-weight: 600;
		letter-spacing: 2px;
		text-transform: uppercase;
		color: var(--gold-deep);
		margin-bottom: 16px;
		padding: 6px 14px;
		border: 1px solid rgba(201, 161, 74, 0.3);
		border-radius: 4px;
		background: rgba(201, 161, 74, 0.06);
	}
	.oh-eyebrow-light {
		color: var(--gold-light);
		border-color: rgba(224, 193, 120, 0.4);
		background: rgba(224, 193, 120, 0.08);
	}

	.oh-hero-title {
		font-family: 'Playfair Display', serif;
		font-size: clamp(36px, 5.5vw, 64px);
		font-weight: 800;
		line-height: 1.1;
		color: var(--navy);
		margin: 16px 0 24px;
		letter-spacing: -1px;
	}
	.oh-gold {
		color: var(--gold-deep);
		font-style: italic;
	}
	.oh-hero-sub {
		font-size: clamp(16px, 1.6vw, 19px);
		color: var(--gray);
		max-width: 620px;
		margin-bottom: 36px;
		line-height: 1.7;
	}
	.oh-hero-sub strong {
		color: var(--navy);
		font-weight: 600;
	}

	.oh-hero-actions {
		display: flex;
		gap: 16px;
		flex-wrap: wrap;
		margin-bottom: 60px;
	}

	.oh-btn {
		display: inline-flex;
		align-items: center;
		gap: 10px;
		padding: 14px 28px;
		border-radius: 6px;
		font-size: 15px;
		font-weight: 600;
		font-family: inherit;
		cursor: pointer;
		border: none;
		transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
	}
	.oh-btn svg {
		width: 18px;
		height: 18px;
		transition: transform 0.25s;
	}
	.oh-btn:hover svg {
		transform: translateX(4px);
	}
	.oh-btn-primary {
		background: var(--navy);
		color: var(--white);
	}
	.oh-btn-primary:hover {
		background: var(--navy-light);
		transform: translateY(-2px);
		box-shadow: 0 12px 24px rgba(10, 31, 61, 0.25);
	}
	.oh-btn-ghost {
		background: transparent;
		color: var(--navy);
		border: 1.5px solid var(--navy);
	}
	.oh-btn-ghost:hover {
		background: var(--navy);
		color: var(--white);
	}
	.oh-btn-gold {
		background: linear-gradient(135deg, var(--gold) 0%, var(--gold-deep) 100%);
		color: var(--navy-deep);
		font-weight: 700;
	}
	.oh-btn-gold:hover {
		transform: translateY(-2px);
		box-shadow: 0 12px 24px rgba(201, 161, 74, 0.4);
	}

	.oh-hero-stats {
		display: flex;
		gap: 48px;
		flex-wrap: wrap;
	}
	.oh-stat {
		display: flex;
		flex-direction: column;
	}
	.oh-stat-num {
		font-family: 'Playfair Display', serif;
		font-size: 40px;
		font-weight: 800;
		color: var(--navy);
		line-height: 1;
	}
	.oh-stat-label {
		font-size: 13px;
		color: var(--gray);
		text-transform: uppercase;
		letter-spacing: 1px;
		margin-top: 6px;
	}

	.oh-hero-scroll {
		position: absolute;
		bottom: 32px;
		left: 50%;
		transform: translateX(-50%);
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 8px;
		font-size: 11px;
		text-transform: uppercase;
		letter-spacing: 2px;
		color: var(--gray);
	}
	.oh-scroll-line {
		width: 1px;
		height: 40px;
		background: linear-gradient(to bottom, var(--gold) 50%, transparent 100%);
		animation: scrollLine 2s ease-in-out infinite;
	}
	@keyframes scrollLine {
		0%,
		100% {
			transform: scaleY(0.5);
			transform-origin: top;
		}
		50% {
			transform: scaleY(1);
		}
	}

	/* SECTIONS */
	.oh-section {
		padding: 100px 0;
		position: relative;
	}
	.oh-section-head {
		text-align: center;
		margin-bottom: 64px;
	}
	.oh-section-title {
		font-family: 'Playfair Display', serif;
		font-size: clamp(30px, 3.6vw, 48px);
		font-weight: 700;
		color: var(--navy);
		margin: 16px 0 20px;
		letter-spacing: -0.5px;
	}
	.oh-divider {
		width: 60px;
		height: 3px;
		background: linear-gradient(90deg, var(--gold) 0%, var(--gold-light) 100%);
		margin: 0 auto 20px;
		border-radius: 2px;
	}
	.oh-section-sub {
		max-width: 640px;
		margin: 0 auto;
		color: var(--gray);
		font-size: 16px;
	}

	/* PROFILE */
	.oh-profile {
		background: var(--cream);
		position: relative;
	}
	.oh-profile-grid {
		display: grid;
		grid-template-columns: 1fr 1.4fr;
		gap: 64px;
		align-items: center;
	}
	@media (max-width: 860px) {
		.oh-profile-grid {
			grid-template-columns: 1fr;
			gap: 40px;
		}
	}
	.oh-profile-image {
		position: relative;
	}
	.oh-profile-photo {
		aspect-ratio: 4/5;
		background: linear-gradient(135deg, var(--navy) 0%, var(--navy-light) 100%);
		border-radius: 12px;
		overflow: hidden;
		position: relative;
		display: flex;
		align-items: center;
		justify-content: center;
		box-shadow: 0 20px 50px rgba(10, 31, 61, 0.2);
	}
	.oh-photo-frame {
		width: 70%;
		height: 70%;
		border: 2px solid var(--gold);
		display: flex;
		align-items: center;
		justify-content: center;
		border-radius: 8px;
	}
	.oh-photo-initials {
		font-family: 'Playfair Display', serif;
		font-size: 120px;
		font-weight: 800;
		color: var(--gold);
		letter-spacing: -4px;
	}
	.oh-profile-badge {
		position: absolute;
		bottom: -20px;
		right: -20px;
		background: var(--white);
		padding: 18px 24px;
		border-radius: 8px;
		box-shadow: 0 12px 30px rgba(10, 31, 61, 0.15);
		border-left: 3px solid var(--gold);
	}
	.oh-profile-badge span {
		display: block;
		font-family: 'Playfair Display', serif;
		font-weight: 700;
		color: var(--navy);
		font-size: 17px;
	}
	.oh-profile-badge small {
		color: var(--gray);
		font-size: 12px;
		text-transform: uppercase;
		letter-spacing: 1px;
	}

	.oh-profile-text h3 {
		font-family: 'Playfair Display', serif;
		font-size: 28px;
		color: var(--navy);
		margin: 0 0 20px;
		font-weight: 700;
	}
	.oh-profile-text p {
		color: var(--gray);
		font-size: 16px;
		margin-bottom: 16px;
	}
	.oh-profile-text strong {
		color: var(--navy);
		font-weight: 600;
	}
	.oh-profile-list {
		list-style: none;
		padding: 0;
		margin: 24px 0 0;
	}
	.oh-profile-list li {
		display: flex;
		align-items: flex-start;
		gap: 12px;
		padding: 10px 0;
		color: var(--text);
		font-size: 15px;
	}
	.oh-check {
		flex-shrink: 0;
		width: 24px;
		height: 24px;
		background: rgba(201, 161, 74, 0.15);
		color: var(--gold-deep);
		display: inline-flex;
		align-items: center;
		justify-content: center;
		border-radius: 50%;
		font-weight: 700;
		font-size: 13px;
	}

	/* CARDS */
	.oh-cards {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
		gap: 24px;
	}
	.oh-card {
		background: var(--white);
		padding: 32px 28px;
		border-radius: 10px;
		border: 1px solid var(--gray-light);
		transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
		position: relative;
	}
	.oh-card:hover {
		transform: translateY(-6px);
		border-color: var(--gold);
		box-shadow: 0 20px 40px rgba(10, 31, 61, 0.08);
	}
	.oh-card-featured {
		background: linear-gradient(135deg, var(--navy) 0%, var(--navy-light) 100%);
		border-color: var(--gold);
		color: var(--white);
	}
	.oh-card-featured h3 {
		color: var(--white);
	}
	.oh-card-featured p {
		color: rgba(255, 255, 255, 0.75);
	}
	.oh-card-tag {
		position: absolute;
		top: 16px;
		right: 16px;
		background: var(--gold);
		color: var(--navy-deep);
		font-size: 10px;
		font-weight: 700;
		text-transform: uppercase;
		letter-spacing: 1px;
		padding: 4px 10px;
		border-radius: 4px;
	}
	.oh-card-icon {
		width: 56px;
		height: 56px;
		background: rgba(201, 161, 74, 0.1);
		color: var(--gold-deep);
		display: flex;
		align-items: center;
		justify-content: center;
		border-radius: 8px;
		margin-bottom: 20px;
	}
	.oh-card-featured .oh-card-icon {
		background: rgba(201, 161, 74, 0.15);
		color: var(--gold);
	}
	.oh-card-icon svg {
		width: 28px;
		height: 28px;
	}
	.oh-card h3 {
		font-family: 'Playfair Display', serif;
		font-size: 21px;
		color: var(--navy);
		margin: 0 0 10px;
		font-weight: 700;
	}
	.oh-card p {
		color: var(--gray);
		font-size: 14.5px;
		margin: 0;
		line-height: 1.6;
	}

	/* PRODUCTS */
	.oh-products {
		background: var(--cream);
	}
	.oh-products-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
		gap: 32px;
	}
	.oh-product {
		text-align: center;
	}
	.oh-product-cover {
		aspect-ratio: 3/4;
		border-radius: 8px;
		display: flex;
		align-items: center;
		justify-content: center;
		font-family: 'Playfair Display', serif;
		font-weight: 800;
		font-size: 22px;
		letter-spacing: 4px;
		margin-bottom: 20px;
		box-shadow: 0 16px 32px rgba(10, 31, 61, 0.15);
		transition: transform 0.35s;
	}
	.oh-product:hover .oh-product-cover {
		transform: translateY(-6px);
	}
	.oh-cover-1 {
		background: linear-gradient(135deg, var(--navy) 0%, var(--navy-light) 100%);
		color: var(--gold);
	}
	.oh-cover-2 {
		background: linear-gradient(135deg, var(--gold-deep) 0%, var(--gold) 100%);
		color: var(--navy-deep);
	}
	.oh-cover-3 {
		background: linear-gradient(135deg, var(--navy-deep) 0%, #1a3563 100%);
		color: var(--gold-light);
	}
	.oh-product h4 {
		font-family: 'Playfair Display', serif;
		font-size: 19px;
		color: var(--navy);
		margin: 0 0 8px;
		font-weight: 700;
	}
	.oh-product p {
		color: var(--gray);
		font-size: 14px;
		margin: 0;
	}

	/* CLIENTS */
	.oh-clients-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
		gap: 24px;
		margin-bottom: 60px;
	}
	.oh-client-logo {
		padding: 28px 16px;
		background: var(--white);
		border: 1px solid var(--gray-light);
		border-radius: 8px;
		text-align: center;
		font-family: 'Playfair Display', serif;
		font-weight: 700;
		font-size: 14px;
		letter-spacing: 1px;
		color: var(--navy);
		opacity: 0.65;
		transition: all 0.25s;
	}
	.oh-client-logo:hover {
		opacity: 1;
		border-color: var(--gold);
		transform: translateY(-3px);
	}
	.oh-testimonial {
		max-width: 760px;
		margin: 0 auto;
		text-align: center;
		padding: 40px;
		background: var(--cream);
		border-radius: 10px;
		border-left: 3px solid var(--gold);
		position: relative;
	}
	.oh-quote {
		width: 36px;
		height: 36px;
		color: var(--gold);
		opacity: 0.5;
		margin-bottom: 12px;
	}
	.oh-testimonial p {
		font-family: 'Playfair Display', serif;
		font-size: 19px;
		font-style: italic;
		color: var(--navy);
		line-height: 1.6;
		margin-bottom: 16px;
	}
	.oh-test-author {
		display: block;
		font-size: 13px;
		text-transform: uppercase;
		letter-spacing: 2px;
		color: var(--gold-deep);
		font-weight: 600;
	}

	/* CTA */
	.oh-cta {
		padding: 80px 0;
	}
	.oh-cta-box {
		background: linear-gradient(135deg, var(--navy-deep) 0%, var(--navy) 50%, var(--navy-light) 100%);
		padding: 80px 48px;
		border-radius: 16px;
		text-align: center;
		position: relative;
		overflow: hidden;
	}
	.oh-cta-box::before {
		content: '';
		position: absolute;
		top: -50%;
		right: -20%;
		width: 500px;
		height: 500px;
		background: radial-gradient(circle, rgba(201, 161, 74, 0.2) 0%, transparent 60%);
		pointer-events: none;
	}
	.oh-cta-title {
		font-family: 'Playfair Display', serif;
		font-size: clamp(28px, 3.6vw, 44px);
		color: var(--white);
		margin: 16px 0 18px;
		font-weight: 700;
		line-height: 1.2;
		position: relative;
	}
	.oh-cta-box p {
		color: rgba(255, 255, 255, 0.8);
		font-size: 17px;
		max-width: 600px;
		margin: 0 auto 32px;
		position: relative;
	}
	.oh-cta-actions {
		display: flex;
		justify-content: center;
		position: relative;
	}

	/* FOOTER */
	.oh-footer {
		background: var(--navy-deep);
		color: rgba(255, 255, 255, 0.7);
		padding: 64px 0 28px;
	}
	.oh-footer .oh-logo-text {
		color: var(--white);
	}
	.oh-footer-grid {
		display: grid;
		grid-template-columns: 1.5fr 1fr 1fr 1fr;
		gap: 48px;
		margin-bottom: 48px;
	}
	@media (max-width: 760px) {
		.oh-footer-grid {
			grid-template-columns: 1fr 1fr;
			gap: 32px;
		}
	}
	.oh-footer-tag {
		margin-top: 20px;
		font-size: 14px;
		max-width: 260px;
		line-height: 1.7;
	}
	.oh-footer h5 {
		font-family: 'Playfair Display', serif;
		color: var(--gold);
		font-size: 15px;
		font-weight: 700;
		margin: 0 0 16px;
		letter-spacing: 0.5px;
	}
	.oh-footer ul {
		list-style: none;
		padding: 0;
		margin: 0;
		font-size: 14px;
	}
	.oh-footer ul li {
		padding: 5px 0;
	}
	.oh-footer-bottom {
		padding-top: 24px;
		border-top: 1px solid rgba(255, 255, 255, 0.08);
		display: flex;
		justify-content: space-between;
		align-items: center;
		flex-wrap: wrap;
		gap: 12px;
		font-size: 13px;
	}
	.oh-footer-link {
		background: none;
		border: 1px solid rgba(201, 161, 74, 0.4);
		color: var(--gold);
		padding: 8px 18px;
		border-radius: 4px;
		font-size: 13px;
		font-weight: 500;
		font-family: inherit;
		cursor: pointer;
		transition: all 0.2s;
	}
	.oh-footer-link:hover {
		background: var(--gold);
		color: var(--navy-deep);
	}
</style>
