<script lang="ts">
	import { onMount } from 'svelte';
	
	type MenuItem = {
		id: number;
		name: string;
		price: number;
		prepTime: number;
		profit: number;
	};

	type Customer = {
		id: number;
		name: string;
		order: MenuItem | null;
		waitTime: number;
		status: 'waiting' | 'eating' | 'done';
	};

	type GameStats = {
		money: number;
		reputation: number;
		customersServed: number;
		day: number;
	};

	// Menu makanan Indonesia
	const menuItems: MenuItem[] = [
		{ id: 1, name: 'Nasi Goreng', price: 25000, prepTime: 5, profit: 15000 },
		{ id: 2, name: 'Rendang', price: 45000, prepTime: 8, profit: 25000 },
		{ id: 3, name: 'Soto Ayam', price: 20000, prepTime: 4, profit: 12000 },
		{ id: 4, name: 'Gado-Gado', price: 18000, prepTime: 3, profit: 10000 },
		{ id: 5, name: 'Sate Ayam', price: 30000, prepTime: 6, profit: 18000 },
		{ id: 6, name: 'Nasi Uduk', price: 15000, prepTime: 3, profit: 8000 },
		{ id: 7, name: 'Bakso', price: 20000, prepTime: 4, profit: 11000 },
		{ id: 8, name: 'Mie Goreng', price: 22000, prepTime: 5, profit: 13000 }
	];

	const customerNames = [
		'Budi', 'Siti', 'Ahmad', 'Dewi', 'Andi', 'Rina', 'Joko', 'Maya',
		'Hendra', 'Fitri', 'Agus', 'Lina', 'Bambang', 'Nur', 'Doni', 'Sri'
	];

	let stats = $state<GameStats>({
		money: 100000,
		reputation: 50,
		customersServed: 0,
		day: 1
	});

	let customers = $state<Customer[]>([]);
	let nextCustomerId = $state(1);
	let nextCustomerTime = $state(5);
	let managerMessage = $state('Selamat datang di restoran kita! Ayo layani pelanggan dengan baik!');
	let selectedCustomer = $state<number | null>(null);
	let gameRunning = $state(false);
	let gameInterval: number | null = null;

	function startGame() {
		gameRunning = true;
		managerMessage = 'Alif: Bagus! Ayo mulai hari baru di restoran kita!';
		gameInterval = window.setInterval(gameLoop, 1000);
	}

	function pauseGame() {
		gameRunning = false;
		if (gameInterval) clearInterval(gameInterval);
		managerMessage = 'Alif: Istirahat sebentar, kita lanjut lagi nanti!';
	}

	function gameLoop() {
		// Spawn customer
		nextCustomerTime--;
		if (nextCustomerTime <= 0 && customers.length < 6) {
			spawnCustomer();
			nextCustomerTime = Math.floor(Math.random() * 5) + 3;
		}

		// Update customers
		customers = customers.map(customer => {
			if (customer.status === 'waiting') {
				customer.waitTime++;
				if (customer.waitTime > 15) {
					// Customer leaves unhappy
					stats.reputation = Math.max(0, stats.reputation - 5);
					managerMessage = 'Alif: Oh tidak! Pelanggan pergi karena terlalu lama menunggu!';
					return null;
				}
			} else if (customer.status === 'eating' && customer.order) {
				customer.waitTime--;
				if (customer.waitTime <= 0) {
					customer.status = 'done';
					stats.money += customer.order.price;
					stats.customersServed++;
					stats.reputation = Math.min(100, stats.reputation + 2);
					managerMessage = `Alif: Bagus! ${customer.name} puas dengan ${customer.order.name}!`;
					setTimeout(() => {
						customers = customers.filter(c => c.id !== customer.id);
					}, 2000);
				}
			}
			return customer;
		}).filter((c): c is Customer => c !== null);
	}

	function spawnCustomer() {
		const newCustomer: Customer = {
			id: nextCustomerId++,
			name: customerNames[Math.floor(Math.random() * customerNames.length)],
			order: null,
			waitTime: 0,
			status: 'waiting'
		};
		customers = [...customers, newCustomer];
		managerMessage = `Alif: ${newCustomer.name} baru datang! Ayo ambil pesanannya!`;
	}

	function takeOrder(customerId: number, menuItem: MenuItem) {
		const customerIndex = customers.findIndex(c => c.id === customerId);
		if (customerIndex !== -1 && stats.money >= menuItem.profit) {
			customers[customerIndex].order = menuItem;
			customers[customerIndex].status = 'eating';
			customers[customerIndex].waitTime = menuItem.prepTime;
			stats.money -= menuItem.profit; // Cost to prepare
			selectedCustomer = null;
			managerMessage = `Alif: Sempurna! Kita siapkan ${menuItem.name} untuk ${customers[customerIndex].name}!`;
		}
	}

	function nextDay() {
		if (stats.money >= 50000) {
			stats.day++;
			stats.money -= 30000; // Operational cost
			customers = [];
			nextCustomerId = 1;
			nextCustomerTime = 5;
			managerMessage = `Alif: Hari ke-${stats.day} dimulai! Biaya operasional Rp 30.000 sudah dibayar.`;
		} else {
			managerMessage = 'Alif: Kita perlu minimal Rp 50.000 untuk operasional hari berikutnya!';
		}
	}

	onMount(() => {
		return () => {
			if (gameInterval) clearInterval(gameInterval);
		};
	});
</script>

<div class="game-container">
	<header>
		<h1>🍽️ Restoran Nusantara Simulator</h1>
		<div class="manager-card">
			<div class="manager-avatar">👨‍💼</div>
			<div class="manager-info">
				<h2>Alif - Manager</h2>
				<p class="manager-message">{managerMessage}</p>
			</div>
		</div>
	</header>

	<div class="stats-panel">
		<div class="stat">
			<span class="stat-label">💰 Uang</span>
			<span class="stat-value">Rp {stats.money.toLocaleString('id-ID')}</span>
		</div>
		<div class="stat">
			<span class="stat-label">⭐ Reputasi</span>
			<span class="stat-value">{stats.reputation}/100</span>
		</div>
		<div class="stat">
			<span class="stat-label">👥 Dilayani</span>
			<span class="stat-value">{stats.customersServed}</span>
		</div>
		<div class="stat">
			<span class="stat-label">📅 Hari</span>
			<span class="stat-value">{stats.day}</span>
		</div>
	</div>

	<div class="game-controls">
		{#if !gameRunning}
			<button onclick={startGame} class="btn btn-primary">▶️ Mulai/Lanjutkan</button>
		{:else}
			<button onclick={pauseGame} class="btn btn-warning">⏸️ Pause</button>
		{/if}
		<button onclick={nextDay} class="btn btn-secondary">🌙 Hari Berikutnya (-Rp 30.000)</button>
	</div>

	<div class="main-content">
		<div class="restaurant-area">
			<h3>🏪 Area Restoran</h3>
			{#if customers.length === 0}
				<p class="empty-message">Belum ada pelanggan...</p>
			{:else}
				<div class="customers-grid">
					{#each customers as customer (customer.id)}
						<div 
							class="customer-card {customer.status}"
							class:selected={selectedCustomer === customer.id}
							onclick={() => selectedCustomer = customer.id}
						>
							<div class="customer-avatar">
								{#if customer.status === 'waiting'}
									🙋
								{:else if customer.status === 'eating'}
									🍴
								{:else}
									😊
								{/if}
							</div>
							<div class="customer-info">
								<strong>{customer.name}</strong>
								{#if customer.order}
									<p>Makan: {customer.order.name}</p>
									<p class="timer">⏱️ {customer.waitTime}s</p>
								{:else}
									<p>Menunggu pesanan...</p>
									<p class="timer">⏱️ {customer.waitTime}s</p>
								{/if}
							</div>
						</div>
					{/each}
				</div>
			{/if}
		</div>

		<div class="menu-area">
			<h3>📋 Menu Makanan Indonesia</h3>
			{#if selectedCustomer}
				<p class="menu-hint">Pilih menu untuk pelanggan yang dipilih:</p>
				<div class="menu-grid">
					{#each menuItems as item (item.id)}
						<button 
							class="menu-item"
							onclick={() => takeOrder(selectedCustomer!, item)}
							disabled={stats.money < item.profit}
						>
							<div class="menu-name">{item.name}</div>
							<div class="menu-price">Rp {item.price.toLocaleString('id-ID')}</div>
							<div class="menu-details">
								<span>⏱️ {item.prepTime}s</span>
								<span>💵 Modal: Rp {item.profit.toLocaleString('id-ID')}</span>
							</div>
						</button>
					{/each}
				</div>
			{:else}
				<p class="menu-hint">Klik pelanggan yang sedang menunggu untuk mengambil pesanan</p>
			{/if}
		</div>
	</div>
</div>

<style>
	:global(body) {
		margin: 0;
		padding: 0;
		font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		min-height: 100vh;
	}

	.game-container {
		max-width: 1400px;
		margin: 0 auto;
		padding: 20px;
	}

	header {
		background: white;
		border-radius: 15px;
		padding: 20px;
		margin-bottom: 20px;
		box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
	}

	h1 {
		margin: 0 0 15px 0;
		color: #333;
		text-align: center;
	}

	.manager-card {
		display: flex;
		align-items: center;
		gap: 15px;
		background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
		padding: 15px;
		border-radius: 10px;
		color: white;
	}

	.manager-avatar {
		font-size: 3rem;
		background: white;
		border-radius: 50%;
		width: 70px;
		height: 70px;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.manager-info h2 {
		margin: 0 0 5px 0;
		font-size: 1.3rem;
	}

	.manager-message {
		margin: 0;
		font-size: 0.95rem;
		opacity: 0.95;
	}

	.stats-panel {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
		gap: 15px;
		margin-bottom: 20px;
	}

	.stat {
		background: white;
		padding: 20px;
		border-radius: 10px;
		box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
		display: flex;
		flex-direction: column;
		gap: 5px;
	}

	.stat-label {
		font-size: 0.9rem;
		color: #666;
	}

	.stat-value {
		font-size: 1.5rem;
		font-weight: bold;
		color: #333;
	}

	.game-controls {
		display: flex;
		gap: 10px;
		margin-bottom: 20px;
		flex-wrap: wrap;
	}

	.btn {
		padding: 12px 24px;
		border: none;
		border-radius: 8px;
		font-size: 1rem;
		font-weight: bold;
		cursor: pointer;
		transition: transform 0.2s, box-shadow 0.2s;
	}

	.btn:hover {
		transform: translateY(-2px);
		box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
	}

	.btn-primary {
		background: #4CAF50;
		color: white;
	}

	.btn-warning {
		background: #FF9800;
		color: white;
	}

	.btn-secondary {
		background: #2196F3;
		color: white;
	}

	.main-content {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 20px;
	}

	@media (max-width: 968px) {
		.main-content {
			grid-template-columns: 1fr;
		}
	}

	.restaurant-area,
	.menu-area {
		background: white;
		border-radius: 15px;
		padding: 20px;
		box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
	}

	h3 {
		margin-top: 0;
		color: #333;
	}

	.empty-message,
	.menu-hint {
		text-align: center;
		color: #666;
		padding: 20px;
	}

	.customers-grid {
		display: grid;
		gap: 10px;
	}

	.customer-card {
		display: flex;
		align-items: center;
		gap: 15px;
		padding: 15px;
		border-radius: 10px;
		border: 2px solid transparent;
		cursor: pointer;
		transition: all 0.2s;
	}

	.customer-card.waiting {
		background: #FFF3E0;
		border-color: #FFB74D;
	}

	.customer-card.eating {
		background: #E8F5E9;
		border-color: #81C784;
	}

	.customer-card.done {
		background: #E3F2FD;
		border-color: #64B5F6;
	}

	.customer-card.selected {
		border-color: #f5576c;
		box-shadow: 0 0 0 3px rgba(245, 87, 108, 0.2);
	}

	.customer-avatar {
		font-size: 2.5rem;
	}

	.customer-info {
		flex: 1;
	}

	.customer-info strong {
		display: block;
		margin-bottom: 5px;
		color: #333;
	}

	.customer-info p {
		margin: 3px 0;
		font-size: 0.9rem;
		color: #666;
	}

	.timer {
		color: #f5576c !important;
		font-weight: bold;
	}

	.menu-grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
		gap: 10px;
	}

	.menu-item {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		border: none;
		border-radius: 10px;
		padding: 15px;
		cursor: pointer;
		transition: transform 0.2s, box-shadow 0.2s;
	}

	.menu-item:hover:not(:disabled) {
		transform: translateY(-3px);
		box-shadow: 0 6px 12px rgba(0, 0, 0, 0.2);
	}

	.menu-item:disabled {
		opacity: 0.5;
		cursor: not-allowed;
	}

	.menu-name {
		font-size: 1.1rem;
		font-weight: bold;
		margin-bottom: 8px;
	}

	.menu-price {
		font-size: 1rem;
		margin-bottom: 8px;
	}

	.menu-details {
		display: flex;
		justify-content: space-between;
		font-size: 0.85rem;
		opacity: 0.9;
	}
</style>
