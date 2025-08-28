<!DOCTYPE html>
<html lang="fr" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Apex Nexus Prime - La Station Gaming Ultime</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;900&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Cyberpunk Night -->
    <!-- Application Structure Plan: A single-page product showcase designed for an immersive user journey. The structure begins with a captivating hero section, followed by an interactive features grid where users can click to reveal more details. It then presents detailed technical specifications, a dynamic performance chart to visualize its power, and concludes with pricing. This thematic, top-down approach was chosen to build excitement and provide progressively deeper information, mimicking the discovery process of a new high-tech product, which is more engaging for the target audience than a static report. -->
    <!-- Visualization & Content Choices: Report Info: Key Features (Screen, Camera, etc.) -> Goal: Organize/Inform -> Viz: Interactive Cards -> Interaction: Click to expand details -> Justification: Keeps the UI clean while allowing deep dives into specific features. Report Info: Performance -> Goal: Compare/Inform -> Viz: Bar Chart (Chart.js) -> Interaction: Buttons to switch game data -> Justification: Dynamically demonstrates the machine's power in a familiar gaming metric (FPS). Report Info: Specs -> Goal: Inform -> Viz: Styled List -> Justification: Clear and direct presentation of technical data. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0f0f1a;
            color: #e0e0e0;
        }
        .text-glow {
            text-shadow: 0 0 8px rgba(0, 255, 255, 0.6), 0 0 16px rgba(255, 0, 255, 0.6);
        }
        .card-glow {
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }
        .card-glow:before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(120deg, transparent, rgba(255, 255, 255, 0.1), transparent);
            transition: all 0.5s;
        }
        .card-glow:hover:before {
            left: 100%;
        }
        .card-glow:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.4);
        }
        .section-title {
            font-weight: 900;
            font-size: 2.5rem;
            letter-spacing: -0.05em;
        }
        .feature-card.active {
            border-color: #00ffff;
        }
        .feature-details {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.7s ease-in-out;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
            height: 400px;
            max-height: 50vh;
        }
    </style>
</head>
<body class="antialiased">

    <header class="bg-black/30 backdrop-blur-lg sticky top-0 z-50">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <h1 class="text-2xl font-bold text-white text-glow">APEX NEXUS PRIME</h1>
            <div class="hidden md:flex space-x-8">
                <a href="#features" class="hover:text-[#00ffff] transition-colors">Fonctionnalités</a>
                <a href="#specs" class="hover:text-[#00ffff] transition-colors">Spécifications</a>
                <a href="#performance" class="hover:text-[#00ffff] transition-colors">Performance</a>
                <a href="#price" class="hover:text-[#00ffff] transition-colors">Prix</a>
            </div>
        </nav>
    </header>

    <main>
        <section id="hero" class="min-h-screen flex items-center justify-center text-center bg-cover bg-center" style="background-image: linear-gradient(rgba(15, 15, 26, 0.8), rgba(15, 15, 26, 1)), url('https://placehold.co/1920x1080/0f0f1a/e0e0e0?text=ANP');">
            <div class="container mx-auto px-6">
                <h2 class="text-5xl md:text-7xl font-black uppercase text-white tracking-wider text-glow">Apex Nexus Prime</h2>
                <p class="text-xl md:text-2xl mt-4 text-gray-300 max-w-3xl mx-auto">La station de jeu ultime. Une fusion sans compromis entre la puissance d'un PC et la polyvalence des consoles.</p>
                <a href="#features" class="mt-8 inline-block bg-gradient-to-r from-[#00ffff] to-[#ff00ff] text-white font-bold py-3 px-8 rounded-full text-lg hover:scale-105 transition-transform">Découvrir la Révolution</a>
            </div>
        </section>

        <section id="features" class="py-20">
            <div class="container mx-auto px-6">
                <h3 class="section-title text-center mb-4 text-white">Une Conception Révolutionnaire</h3>
                <p class="text-center max-w-2xl mx-auto text-gray-400 mb-12">Découvrez les innovations qui font de l'Apex Nexus Prime une machine unique. Chaque composant est intégré pour une expérience fluide et tout-en-un. Cliquez sur chaque élément pour en savoir plus.</p>
                
                <div id="features-grid" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                </div>

                <div id="feature-details-container" class="mt-12">
                </div>
            </div>
        </section>

        <section id="specs" class="py-20 bg-black/20">
            <div class="container mx-auto px-6">
                <h3 class="section-title text-center mb-12 text-white">Spécifications Techniques</h3>
                <p class="text-center max-w-2xl mx-auto text-gray-400 mb-12">Au cœur de l'Apex Nexus Prime se trouve une puissance brute, conçue pour dominer les jeux d'aujourd'hui et de demain. Nous avons sélectionné les composants les plus performants pour garantir une expérience sans aucun compromis.</p>
                <div class="max-w-4xl mx-auto bg-[#1a1a2e]/60 p-8 rounded-2xl shadow-2xl">
                    <ul id="specs-list" class="space-y-6">
                    </ul>
                </div>
            </div>
        </section>

        <section id="performance" class="py-20">
            <div class="container mx-auto px-6">
                <h3 class="section-title text-center mb-4 text-white">Performance en Jeu</h3>
                <p class="text-center max-w-2xl mx-auto text-gray-400 mb-12">Visualisez la puissance de l'Apex Nexus Prime. Le graphique ci-dessous montre les performances simulées (images par seconde) sur les jeux les plus populaires en résolution 4K avec les paramètres au maximum. Choisissez un jeu pour voir les données.</p>
                <div class="text-center mb-8">
                    <div id="game-selector" class="inline-flex rounded-lg bg-[#1a1a2e] p-1 space-x-1">
                    </div>
                </div>
                <div class="chart-container">
                    <canvas id="performanceChart"></canvas>
                </div>
            </div>
        </section>

        <section id="price" class="py-20 bg-cover bg-center" style="background-image: linear-gradient(rgba(15, 15, 26, 0.9), rgba(15, 15, 26, 1)), url('https://placehold.co/1920x1080/0f0f1a/e0e0e0?text=ANP');">
            <div class="container mx-auto px-6 text-center">
                <h3 class="section-title text-white">Acquérez la Puissance Ultime</h3>
                <p class="text-gray-300 max-w-2xl mx-auto mt-4 mb-8">L'Apex Nexus Prime est plus qu'un PC, c'est un chef-d'œuvre technologique. En raison de sa complexité et de ses composants sur mesure, il représente le summum de l'ingénierie gaming.</p>
                <div class="inline-block bg-black/50 backdrop-blur-md p-10 rounded-2xl shadow-lg border border-gray-700">
                    <p class="text-lg text-gray-400">Prix estimé</p>
                    <p class="text-5xl font-black text-white my-2 text-glow">15 000 € - 30 000 €</p>
                    <button class="mt-6 w-full bg-gradient-to-r from-[#00ffff] to-[#ff00ff] text-white font-bold py-3 px-8 rounded-full text-lg hover:scale-105 transition-transform">Manifester son intérêt</button>
                </div>
            </div>
        </section>

    </main>

    <footer class="bg-black/50 py-8">
        <div class="container mx-auto px-6 text-center text-gray-500">
            <p>&copy; 2025 Apex Nexus Prime. Un concept. Tous droits réservés.</p>
        </div>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const featuresData = [
                { id: 'screen', title: 'Écran 4K Intégré', description: 'Un grand écran OLED 4K dépliable offre une immersion totale sans moniteur externe. Profitez de couleurs vives et d\'un taux de rafraîchissement de 240Hz pour une fluidité absolue.', icon: '🖥️' },
                { id: 'camera', title: 'Caméra de Streaming Pro', description: 'Une caméra de qualité professionnelle est intégrée au sommet, prête pour des sessions de streaming en haute définition avec une clarté d\'image exceptionnelle.', icon: '📹' },
                { id: 'tablet', title: 'Tablette & Téléphone Intégrés', description: 'Une tablette latérale et un emplacement téléphone offrent un second écran interactif pour vos applications, le chat ou le monitoring de performance.', icon: '📱' },
                { id: 'keyboard', title: 'Clavier & Souris Rétractables', description: 'Un clavier mécanique et une souris gaming se déploient depuis la base, assurant un setup propre et toujours prêt à l\'emploi.', icon: '⌨️' },
                { id: 'desk', title: 'Bureau Dépliable', description: 'Une surface de bureau en fibre de carbone se déploie depuis la tour, transformant instantanément votre station en un espace de jeu ergonomique.', icon: '📐' },
                { id: 'design', title: 'Design Futuriste & RGB', description: 'Un châssis en aluminium avec des lignes agressives et un éclairage RGB entièrement personnalisable pour un look qui correspond à sa puissance.', icon: '✨' }
            ];

            const specsData = [
                { category: 'Processeur (CPU)', value: 'Intel Core i9 / AMD Ryzen 9 (dernière génération)', icon: '⚙️' },
                { category: 'Carte Graphique (GPU)', value: 'NVIDIA GeForce RTX 4090 (ou équivalent)', icon: '🎨' },
                { category: 'Mémoire (RAM)', value: '128 Go DDR5 Haute Fréquence', icon: '🧠' },
                { category: 'Stockage Principal', value: '8 To SSD NVMe Gen5 Ultra-Rapide', icon: '💾' },
                { category: 'Refroidissement', value: 'Système de refroidissement liquide personnalisé', icon: '❄️' },
                { category: 'Connectivité', value: 'Wi-Fi 7, 10 Gigabit Ethernet, Thunderbolt 5', icon: '📡' }
            ];

            const performanceData = {
                'GTA 6': {
                    labels: ['Performance Moyenne (FPS)'],
                    data: [110]
                },
                'Fortnite': {
                    labels: ['Performance Moyenne (FPS)'],
                    data: [220]
                },
                'Roblox': {
                    labels: ['Performance Moyenne (FPS)'],
                    data: [250]
                },
                'Cyberpunk 2077': {
                    labels: ['Performance Moyenne (FPS)'],
                    data: [125]
                }
            };

            const featuresGrid = document.getElementById('features-grid');
            const featureDetailsContainer = document.getElementById('feature-details-container');
            
            featuresData.forEach(feature => {
                const card = document.createElement('div');
                card.className = 'feature-card card-glow bg-[#1a1a2e]/60 p-6 rounded-xl border-2 border-transparent cursor-pointer';
                card.dataset.featureId = feature.id;
                card.innerHTML = `
                    <div class="text-4xl mb-4">${feature.icon}</div>
                    <h4 class="text-xl font-bold text-white">${feature.title}</h4>
                `;
                featuresGrid.appendChild(card);

                const details = document.createElement('div');
                details.id = `details-${feature.id}`;
                details.className = 'feature-details bg-black/20 p-6 rounded-lg';
                details.innerHTML = `<p class="text-gray-300">${feature.description}</p>`;
                featureDetailsContainer.appendChild(details);
            });

            featuresGrid.addEventListener('click', function(e) {
                const card = e.target.closest('.feature-card');
                if (!card) return;

                const featureId = card.dataset.featureId;
                const targetDetails = document.getElementById(`details-${featureId}`);

                document.querySelectorAll('.feature-card').forEach(c => c.classList.remove('active'));
                card.classList.add('active');

                document.querySelectorAll('.feature-details').forEach(detail => {
                    if (detail.id === `details-${featureId}`) {
                        if (detail.style.maxHeight) {
                            detail.style.maxHeight = null;
                            card.classList.remove('active');
                        } else {
                            detail.style.maxHeight = detail.scrollHeight + "px";
                        }
                    } else {
                        detail.style.maxHeight = null;
                    }
                });
            });

            const specsList = document.getElementById('specs-list');
            specsData.forEach(spec => {
                const item = document.createElement('li');
                item.className = 'flex items-center justify-between border-b border-gray-700 pb-4';
                item.innerHTML = `
                    <div class="flex items-center">
                        <span class="text-2xl mr-4">${spec.icon}</span>
                        <span class="font-semibold text-gray-300">${spec.category}</span>
                    </div>
                    <span class="text-right text-white font-bold">${spec.value}</span>
                `;
                specsList.appendChild(item);
            });

            const ctx = document.getElementById('performanceChart').getContext('2d');
            const performanceChart = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: [],
                    datasets: [{
                        label: 'FPS en 4K Ultra',
                        data: [],
                        backgroundColor: 'rgba(0, 255, 255, 0.6)',
                        borderColor: 'rgba(0, 255, 255, 1)',
                        borderWidth: 2,
                        borderRadius: 5,
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    indexAxis: 'y',
                    scales: {
                        x: {
                            beginAtZero: true,
                            max: 300,
                            grid: { color: 'rgba(255, 255, 255, 0.1)' },
                            ticks: { color: '#e0e0e0', font: { size: 14 } }
                        },
                        y: {
                            grid: { display: false },
                            ticks: { color: '#e0e0e0', font: { size: 14, weight: 'bold' } }
                        }
                    },
                    plugins: {
                        legend: {
                            display: false
                        },
                        tooltip: {
                            backgroundColor: '#0f0f1a',
                            titleFont: { size: 16 },
                            bodyFont: { size: 14 },
                            padding: 10,
                            cornerRadius: 5
                        }
                    }
                }
            });

            function updateChart(gameName) {
                const gameData = performanceData[gameName];
                performanceChart.data.labels = gameData.labels;
                performanceChart.data.datasets[0].data = gameData.data;
                performanceChart.update();
            }

            const gameSelector = document.getElementById('game-selector');
            Object.keys(performanceData).forEach((game, index) => {
                const button = document.createElement('button');
                button.textContent = game;
                button.className = 'px-4 py-2 text-sm font-medium rounded-md transition-colors';
                if (index === 0) {
                    button.classList.add('bg-[#00ffff]', 'text-black');
                } else {
                    button.classList.add('text-white', 'hover:bg-white/10');
                }
                button.addEventListener('click', () => {
                    updateChart(game);
                    gameSelector.querySelectorAll('button').forEach(btn => {
                        btn.classList.remove('bg-[#00ffff]', 'text-black');
                        btn.classList.add('text-white', 'hover:bg-white/10');
                    });
                    button.classList.add('bg-[#00ffff]', 'text-black');
                    button.classList.remove('text-white', 'hover:bg-white/10');
                });
                gameSelector.appendChild(button);
            });

            updateChart(Object.keys(performanceData)[0]);
        });
    </script>
</body>
</html>
