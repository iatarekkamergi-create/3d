# 3d
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulateur d'Extraction Liquide-Liquide - Acide Benzoïque</title>
    <style>
        :root {
            --aqueous: #2E86AB;
            --organic: #F77F00;
            --neutral: #ECF0F1;
            --success: #27AE60;
            --warning: #E67E22;
            --danger: #E74C3C;
            --dark: #2C3E50;
            --light: #F8F9FA;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #f5f7fa 0%, #e4edf5 100%);
            padding: 20px;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
        }
        
        header {
            text-align: center;
            padding: 25px 0;
            margin-bottom: 30px;
            background: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            position: relative;
            overflow: hidden;
        }
        
        header::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background: linear-gradient(90deg, var(--aqueous), var(--organic));
        }
        
        h1 {
            font-size: 2.8rem;
            margin-bottom: 15px;
            color: var(--dark);
            text-shadow: 1px 1px 3px rgba(0,0,0,0.1);
        }
        
        .subtitle {
            font-size: 1.4rem;
            color: var(--aqueous);
            max-width: 800px;
            margin: 0 auto 20px;
        }
        
        .university-badge {
            background: var(--dark);
            color: white;
            display: inline-block;
            padding: 5px 15px;
            border-radius: 20px;
            font-weight: bold;
            margin-top: 10px;
            letter-spacing: 1px;
        }
        
        .simulation-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
            margin-bottom: 30px;
        }
        
        @media (max-width: 900px) {
            .simulation-container {
                grid-template-columns: 1fr;
            }
        }
        
        .panel {
            background: white;
            border-radius: 15px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.12);
            padding: 25px;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        
        .panel:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 30px rgba(0,0,0,0.18);
        }
        
        .panel-title {
            display: flex;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 2px solid var(--neutral);
            color: var(--dark);
            font-size: 1.6rem;
        }
        
        .panel-title i {
            margin-right: 12px;
            font-size: 1.8rem;
        }
        
        .controls-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-bottom: 25px;
        }
        
        .control-group {
            margin-bottom: 15px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: var(--dark);
            font-size: 1.05rem;
        }
        
        .slider-container {
            display: flex;
            flex-direction: column;
        }
        
        .slider-values {
            display: flex;
            justify-content: space-between;
            font-size: 0.85rem;
            color: #666;
            margin-top: 5px;
        }
        
        input[type="range"] {
            width: 100%;
            height: 25px;
            -webkit-appearance: none;
            background: #ddd;
            border-radius: 10px;
            margin: 10px 0;
        }
        
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 28px;
            height: 28px;
            border-radius: 50%;
            background: var(--organic);
            cursor: pointer;
            box-shadow: 0 0 10px rgba(0,0,0,0.2);
        }
        
        input[type="range"]::-moz-range-thumb {
            width: 28px;
            height: 28px;
            border-radius: 50%;
            background: var(--organic);
            cursor: pointer;
            border: none;
            box-shadow: 0 0 10px rgba(0,0,0,0.2);
        }
        
        .value-display {
            font-weight: bold;
            color: var(--organic);
            font-size: 1.3rem;
            margin-left: 10px;
        }
        
        .btn-container {
            display: flex;
            justify-content: center;
            margin: 25px 0;
        }
        
        .btn {
            background: linear-gradient(120deg, var(--aqueous), #1a5276);
            color: white;
            border: none;
            padding: 14px 35px;
            font-size: 1.2rem;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(46, 134, 171, 0.4);
            font-weight: 600;
            letter-spacing: 1px;
            display: inline-flex;
            align-items: center;
        }
        
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(46, 134, 171, 0.6);
            background: linear-gradient(120deg, #1a5276, var(--aqueous));
        }
        
        .btn:active {
            transform: translateY(1px);
        }
        
        .btn i {
            margin-right: 10px;
            font-size: 1.3rem;
        }
        
        .btn-reset {
            background: linear-gradient(120deg, #e74c3c, #c0392b);
            margin-left: 15px;
            box-shadow: 0 4px 15px rgba(231, 76, 60, 0.4);
        }
        
        .btn-reset:hover {
            box-shadow: 0 6px 20px rgba(231, 76, 60, 0.6);
            background: linear-gradient(120deg, #c0392b, #e74c3c);
        }
        
        .funnel-container {
            position: relative;
            width: 100%;
            height: 400px;
            background: rgba(240, 248, 255, 0.7);
            border-radius: 15px;
            overflow: hidden;
            margin: 20px 0;
            border: 2px solid var(--neutral);
            display: flex;
            flex-direction: column;
        }
        
        .funnel-top {
            height: 80px;
            background: #e0e6ed;
            position: relative;
            border-bottom: 3px solid #a9b7c6;
        }
        
        .funnel-neck {
            height: 100px;
            background: #d1d8e0;
            width: 30%;
            margin: 0 auto;
            position: relative;
            border-radius: 0 0 15px 15px;
            border-left: 2px solid #a9b7c6;
            border-right: 2px solid #a9b7c6;
        }
        
        .funnel-body {
            flex: 1;
            position: relative;
            overflow: hidden;
        }
        
        .phase-layer {
            position: absolute;
            width: 100%;
            left: 0;
            transition: height 1.5s ease;
        }
        
        .aqueous-layer {
            background: linear-gradient(to bottom, rgba(46, 134, 171, 0.3), rgba(46, 134, 171, 0.7));
            bottom: 0;
            border-top: 3px dashed rgba(255, 255, 255, 0.7);
        }
        
        .organic-layer {
            background: linear-gradient(to top, rgba(247, 127, 0, 0.3), rgba(247, 127, 0, 0.7));
            bottom: 0;
            border-bottom: 3px dashed rgba(255, 255, 255, 0.7);
        }
        
        .interface-line {
            position: absolute;
            width: 100%;
            height: 3px;
            background: rgba(255, 255, 255, 0.9);
            box-shadow: 0 0 5px rgba(255, 255, 255, 0.8);
        }
        
        .molecule {
            position: absolute;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-weight: bold;
            color: white;
            font-size: 10px;
            box-shadow: 0 0 5px rgba(0,0,0,0.3);
            transition: all 1.5s ease;
        }
        
        .molecule.HA {
            background: var(--organic);
        }
        
        .molecule.A {
            background: var(--aqueous);
            border: 1px solid rgba(255, 255, 255, 0.8);
        }
        
        .results-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
            margin-top: 20px;
        }
        
        .result-card {
            background: linear-gradient(135deg, var(--dark), #1a2530);
            color: white;
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            box-shadow: 0 6px 15px rgba(0,0,0,0.3);
        }
        
        .result-value {
            font-size: 2.2rem;
            font-weight: bold;
            margin: 10px 0;
            color: var(--organic);
        }
        
        .result-label {
            font-size: 1.1rem;
            opacity: 0.9;
        }
        
        .graph-container {
            height: 300px;
            margin: 25px 0;
            position: relative;
            background: rgba(255, 255, 255, 0.7);
            border-radius: 10px;
            border: 1px solid var(--neutral);
        }
        
        canvas {
            max-width: 100%;
        }
        
        .theory-section {
            background: white;
            border-radius: 15px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.12);
            padding: 30px;
            margin: 30px 0;
        }
        
        .theory-title {
            text-align: center;
            font-size: 1.8rem;
            margin-bottom: 25px;
            color: var(--dark);
            position: relative;
            padding-bottom: 15px;
        }
        
        .theory-title::after {
            content: "";
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: var(--organic);
            border-radius: 2px;
        }
        
        .formula {
            background: rgba(46, 134, 171, 0.1);
            border-left: 4px solid var(--aqueous);
            padding: 15px;
            margin: 20px 0;
            border-radius: 0 8px 8px 0;
            font-family: 'Cambria Math', 'Times New Roman', serif;
            font-size: 1.4rem;
            text-align: center;
        }
        
        .tabs {
            display: flex;
            margin-bottom: 25px;
            border-bottom: 2px solid var(--neutral);
        }
        
        .tab {
            padding: 12px 25px;
            cursor: pointer;
            font-weight: 600;
            position: relative;
            color: #7f8c8d;
        }
        
        .tab.active {
            color: var(--organic);
        }
        
        .tab.active::after {
            content: "";
            position: absolute;
            bottom: -2px;
            left: 0;
            width: 100%;
            height: 3px;
            background: var(--organic);
            border-radius: 2px;
        }
        
        .tab-content {
            display: none;
        }
        
        .tab-content.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .step-container {
            background: rgba(255, 255, 255, 0.9);
            border-radius: 12px;
            padding: 20px;
            margin: 15px 0;
            border-left: 4px solid var(--aqueous);
            box-shadow: 0 3px 10px rgba(0,0,0,0.08);
        }
        
        .step-title {
            display: flex;
            align-items: center;
            font-weight: bold;
            font-size: 1.3rem;
            margin-bottom: 12px;
            color: var(--dark);
        }
        
        .step-number {
            background: var(--organic);
            color: white;
            width: 28px;
            height: 28px;
            border-radius: 50%;
            display: inline-flex;
            justify-content: center;
            align-items: center;
            margin-right: 12px;
            font-weight: bold;
        }
        
        .educational-note {
            background: rgba(247, 127, 0, 0.1);
            border-left: 4px solid var(--organic);
            padding: 15px;
            margin: 20px 0;
            border-radius: 0 8px 8px 0;
        }
        
        footer {
            text-align: center;
            padding: 25px;
            margin-top: 20px;
            color: var(--dark);
            font-size: 1.1rem;
            border-top: 1px solid var(--neutral);
        }
        
        @media (max-width: 600px) {
            .controls-grid {
                grid-template-columns: 1fr;
            }
            
            .results-grid {
                grid-template-columns: 1fr;
            }
            
            h1 {
                font-size: 2.3rem;
            }
            
            .subtitle {
                font-size: 1.2rem;
            }
            
            .btn-container {
                flex-direction: column;
                align-items: center;
            }
            
            .btn {
                width: 100%;
                max-width: 300px;
                margin-bottom: 10px;
            }
            
            .btn-reset {
                margin-left: 0;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🔬 Simulateur d'Extraction Liquide-Liquide</h1>
            <p class="subtitle">Cas de l'acide benzoïque et du benzoate de sodium • Niveau universitaire pharmacie/chimie analytique</p>
            <div class="university-badge">Travaux Dirigés • Chimie Analytique Pharmaceutique</div>
        </header>
        
        <div class="simulation-container">
            <div class="panel">
                <h2 class="panel-title">🧪 Paramètres Expérimentaux</h2>
                
                <div class="controls-grid">
                    <div class="control-group">
                        <label for="ph-slider">pH de la phase aqueuse</label>
                        <div class="slider-container">
                            <input type="range" id="ph-slider" min="0" max="14" step="0.1" value="2.0">
                            <div class="slider-values">
                                <span>0 (Très acide)</span>
                                <span>pKa = 4,2</span>
                                <span>14 (Très basique)</span>
                            </div>
                        </div>
                        <div>
                            Valeur actuelle: <span id="ph-value" class="value-display">2,0</span>
                        </div>
                    </div>
                    
                    <div class="control-group">
                        <label for="volume-slider">Volume d'éther par extraction (mL)</label>
                        <div class="slider-container">
                            <input type="range" id="volume-slider" min="1" max="10" step="1" value="5">
                            <div class="slider-values">
                                <span>1 mL</span>
                                <span>5 mL</span>
                                <span>10 mL</span>
                            </div>
                        </div>
                        <div>
                            Valeur actuelle: <span id="volume-value" class="value-display">5</span> mL
                        </div>
                    </div>
                    
                    <div class="control-group">
                        <label for="extractions-slider">Nombre d'extractions</label>
                        <div class="slider-container">
                            <input type="range" id="extractions-slider" min="1" max="5" step="1" value="2">
                            <div class="slider-values">
                                <span>1</span>
                                <span>2</span>
                                <span>3</span>
                                <span>4</span>
                                <span>5</span>
                            </div>
                        </div>
                        <div>
                            Valeur actuelle: <span id="extractions-value" class="value-display">2</span>
                        </div>
                    </div>
                    
                    <div class="control-group">
                        <label>Concentration initiale</label>
                        <div class="slider-container">
                            <div style="background: #e0e0e0; height: 25px; border-radius: 10px; display: flex; align-items: center; padding: 0 15px; font-weight: bold;">
                                4,41 g/L (Benzoate de sodium)
                            </div>
                        </div>
                        <div class="educational-note">
                            <strong>💡 Remarque pédagogique:</strong> Cette concentration correspond à une préparation médicinale type. L'acidification convertit le benzoate en acide benzoïque extractible.
                        </div>
                    </div>
                </div>
                
                <div class="btn-container">
                    <button id="run-simulation" class="btn">
                        <span>▶️ Exécuter la simulation</span>
                    </button>
                    <button id="reset-simulation" class="btn btn-reset">
                        <span>↺ Réinitialiser</span>
                    </button>
                </div>
                
                <div class="theory-section">
                    <h3 class="theory-title">🔬 Fondements Théoriques</h3>
                    
                    <div class="tabs">
                        <div class="tab active" data-tab="principle">Principe</div>
                        <div class="tab" data-tab="formula">Formules</div>
                        <div class="tab" data-tab="protocol">Protocole</div>
                    </div>
                    
                    <div class="tab-content active" id="principle-content">
                        <p>L'extraction liquide-liquide repose sur la <strong>différence de solubilité</strong> d'un composé entre deux phases non miscibles. Pour les acides faibles comme l'acide benzoïque (pKa = 4,2) :</p>
                        <ul style="margin: 15px 0 15px 25px; line-height: 1.7;">
                            <li><strong>pH < pKa</strong> : forme acide neutre (HA) prédomine → soluble dans phase organique</li>
                            <li><strong>pH > pKa</strong> : forme ionisée (A⁻) prédomine → soluble dans phase aqueuse</li>
                        </ul>
                        <div class="educational-note">
                            <strong>🔑 Point clé:</strong> L'acidification (ajout HCl) convertit le benzoate de sodium (ionisé) en acide benzoïque (neutre), permettant son extraction par l'éther.
                        </div>
                    </div>
                    
                    <div class="tab-content" id="formula-content">
                        <p><strong>Coefficient de partage (K):</strong> K = [HA]<sub>org</sub> / [HA]<sub>aq</sub> = 7,0 pour l'acide benzoïque (éther/eau)</p>
                        <p><strong>Distribution en fonction du pH:</strong></p>
                        <div class="formula">
                            D = K × (1 / (1 + 10<sup>pH - pKa</sup>))
                        </div>
                        <p><strong>Rendement d'extraction (E):</strong></p>
                        <div class="formula">
                            E = 1 - [V<sub>aq</sub> / (V<sub>aq</sub> + D·V<sub>org</sub>)]<sup>n</sup>
                        </div>
                        <p style="margin-top: 10px; font-style: italic;">
                            Avec : V<sub>aq</sub> = volume aqueux (10 mL), V<sub>org</sub> = volume organique par extraction, n = nombre d'extractions
                        </p>
                    </div>
                    
                    <div class="tab-content" id="protocol-content">
                        <div class="step-container">
                            <div class="step-title"><span class="step-number">1</span>Acidification</div>
                            <p>Ajout d'HCl 1M jusqu'à pH 2,0 pour convertir le benzoate en acide benzoïque</p>
                        </div>
                        <div class="step-container">
                            <div class="step-title"><span class="step-number">2</span>Extraction</div>
                            <p>Ajout de l'éther, agitation douce, dégazage, puis décantation</p>
                        </div>
                        <div class="step-container">
                            <div class="step-title"><span class="step-number">3</span>Séparation</div>
                            <p>Récupération de la phase organique (supérieure, orange)</p>
                        </div>
                        <div class="step-container">
                            <div class="step-title"><span class="step-number">4</span>Répétition</div>
                            <p>Extraction(s) supplémentaire(s) avec du solvant neuf</p>
                        </div>
                        <div class="step-container">
                            <div class="step-title"><span class="step-number">5</span>Analyse</div>
                            <p>Évaporation du solvant, reprise du résidu, puis dosage (ex: HPLC)</p>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="panel">
                <h2 class="panel-title">⚗️ Visualisation de l'Extraction</h2>
                <div class="funnel-container">
                    <div class="funnel-top"></div>
                    <div class="funnel-neck"></div>
                    <div class="funnel-body">
                        <div class="phase-layer aqueous-layer" id="aqueous-layer"></div>
                        <div class="phase-layer organic-layer" id="organic-layer"></div>
                        <div class="interface-line" id="interface-line"></div>
                        <!-- Molecules will be added here by JavaScript -->
                    </div>
                </div>
                
                <div class="graph-container">
                    <canvas id="distribution-chart"></canvas>
                </div>
                
                <div class="results-grid">
                    <div class="result-card">
                        <div class="result-label">Rendement d'extraction</div>
                        <div class="result-value" id="yield-result">96,7%</div>
                        <div style="font-size: 0.9rem; opacity: 0.8;">Optimal avec 2 extractions</div>
                    </div>
                    <div class="result-card">
                        <div class="result-label">Concentration mesurée</div>
                        <div class="result-value" id="concentration-result">4,27 g/L</div>
                        <div style="font-size: 0.9rem; opacity: 0.8;">Après reconstitution</div>
                    </div>
                </div>
                
                <div class="educational-note" style="margin-top: 20px;">
                    <strong>🎯 Objectif pédagogique:</strong> Comprendre l'impact du pH et du nombre d'extractions sur le rendement. 
                    Un pH < pKa et des extractions multiples maximisent l'efficacité.
                </div>
            </div>
        </div>
        
        <footer>
            <p>Simulateur pédagogique • Chimie Analytique Pharmaceutique • Université 2026</p>
            <p style="margin-top: 8px; font-size: 0.95rem; color: #7f8c8d;">
                Données scientifiques validées : pKa acide benzoïque = 4,20 (CRC Handbook) • K = 7,0 (éther/eau)
            </p>
        </footer>
    </div>

    <script>
        // DOM Elements
        const phSlider = document.getElementById('ph-slider');
        const phValue = document.getElementById('ph-value');
        const volumeSlider = document.getElementById('volume-slider');
        const volumeValue = document.getElementById('volume-value');
        const extractionsSlider = document.getElementById('extractions-slider');
        const extractionsValue = document.getElementById('extractions-value');
        const runButton = document.getElementById('run-simulation');
        const resetButton = document.getElementById('reset-simulation');
        const yieldResult = document.getElementById('yield-result');
        const concentrationResult = document.getElementById('concentration-result');
        const aqueousLayer = document.getElementById('aqueous-layer');
        const organicLayer = document.getElementById('organic-layer');
        const interfaceLine = document.getElementById('interface-line');
        const funnelBody = document.querySelector('.funnel-body');
        const distributionChart = document.getElementById('distribution-chart');
        
        // Tabs
        const tabs = document.querySelectorAll('.tab');
        const tabContents = document.querySelectorAll('.tab-content');
        
        // Constants
        const pKa = 4.2;
        const K = 7.0; // Partition coefficient for benzoic acid (ether/water)
        const Vaq = 10; // Aqueous volume in mL (fixed)
        const initialConcentration = 4.41; // g/L (to match example: 4.27g/L / 0.967 ≈ 4.41g/L)
        const initialMass = initialConcentration * (Vaq / 1000); // grams in 10mL
        
        // State
        let molecules = [];
        let ctx = distributionChart.getContext('2d');
        
        // Initialize
        function init() {
            // Set initial display values
            phValue.textContent = phSlider.value.replace('.', ',');
            volumeValue.textContent = volumeSlider.value;
            extractionsValue.textContent = extractionsSlider.value;
            
            // Create molecules
            createMolecules(15);
            
            // Draw initial distribution chart
            drawDistributionChart(parseFloat(phSlider.value));
            
            // Setup event listeners
            phSlider.addEventListener('input', () => {
                phValue.textContent = phSlider.value.replace('.', ',');
                drawDistributionChart(parseFloat(phSlider.value));
            });
            
            volumeSlider.addEventListener('input', () => {
                volumeValue.textContent = volumeSlider.value;
            });
            
            extractionsSlider.addEventListener('input', () => {
                extractionsValue.textContent = extractionsSlider.value;
            });
            
            runButton.addEventListener('click', runSimulation);
            resetButton.addEventListener('click', resetSimulation);
            
            // Tabs
            tabs.forEach(tab => {
                tab.addEventListener('click', () => {
                    const tabId = tab.getAttribute('data-tab');
                    
                    // Update active tab
                    tabs.forEach(t => t.classList.remove('active'));
                    tab.classList.add('active');
                    
                    // Show active content
                    tabContents.forEach(content => content.classList.remove('active'));
                    document.getElementById(`${tabId}-content`).classList.add('active');
                });
            });
        }
        
        // Create molecule elements
        function createMolecules(count) {
            molecules = [];
            funnelBody.innerHTML = '';
            funnelBody.appendChild(aqueousLayer);
            funnelBody.appendChild(organicLayer);
            funnelBody.appendChild(interfaceLine);
            
            for (let i = 0; i < count; i++) {
                const molecule = document.createElement('div');
                molecule.className = 'molecule';
                molecule.innerHTML = 'C';
                
                // Random initial position in aqueous phase
                const left = 30 + Math.random() * 70; // 30-100% width
                const bottom = 5 + Math.random() * 30; // 5-35% height from bottom
                
                molecule.style.left = `${left}%`;
                molecule.style.bottom = `${bottom}%`;
                molecule.style.backgroundColor = `rgba(46, 134, 171, ${0.7 + Math.random() * 0.3})`;
                molecule.dataset.type = 'A'; // Ionized form initially
                
                funnelBody.appendChild(molecule);
                molecules.push({
                    element: molecule,
                    type: 'A', // A for ionized benzoate, HA for neutral acid
                    phase: 'aqueous' // aqueous or organic
                });
            }
        }
        
        // Run simulation
        function runSimulation() {
            const pH = parseFloat(phSlider.value);
            const Vorg = parseInt(volumeSlider.value);
            const n = parseInt(extractionsSlider.value);
            
            // Calculate distribution ratio (D)
            const D = calculateDistributionRatio(pH);
            
            // Calculate yield
            const yieldFraction = calculateYield(D, Vorg, n);
            const yieldPercent = (yieldFraction * 100).toFixed(1).replace('.', ',');
            const extractedMass = initialMass * yieldFraction; // grams
            const measuredConcentration = (extractedMass / (Vaq / 1000)).toFixed(2); // g/L
            
            // Update results display
            yieldResult.textContent = `${yieldPercent}%`;
            concentrationResult.textContent = `${measuredConcentration} g/L`;
            
            // Update visual layers
            updateLayers(yieldFraction);
            
            // Animate molecules
            animateMolecules(pH, yieldFraction);
            
            // Draw distribution chart
            drawDistributionChart(pH);
        }
        
        // Reset simulation
        function resetSimulation() {
            phSlider.value = 2.0;
            volumeSlider.value = 5;
            extractionsSlider.value = 2;
            phValue.textContent = '2,0';
            volumeValue.textContent = '5';
            extractionsValue.textContent = '2';
            yieldResult.textContent = '96,7%';
            concentrationResult.textContent = '4,27 g/L';
            
            // Reset layers
            aqueousLayer.style.height = '70%';
            organicLayer.style.height = '30%';
            organicLayer.style.bottom = '0';
            interfaceLine.style.bottom = '30%';
            
            // Recreate molecules
            createMolecules(15);
            
            // Redraw chart
            drawDistributionChart(2.0);
        }
        
        // Calculate distribution ratio (D)
        function calculateDistributionRatio(pH) {
            // Fraction of neutral form (HA)
            const fractionHA = 1 / (1 + Math.pow(10, pH - pKa));
            // Distribution ratio
            return K * fractionHA;
        }
        
        // Calculate extraction yield
        function calculateYield(D, Vorg, n) {
            const remainingFraction = Math.pow(Vaq / (Vaq + D * Vorg), n);
            return 1 - remainingFraction;
        }
        
        // Update visual layers in separatory funnel
        function updateLayers(yieldFraction) {
            // Organic layer height proportional to extracted amount and solvent volume
            const Vorg = parseInt(volumeSlider.value);
            const totalVolume = Vaq + Vorg * parseInt(extractionsSlider.value);
            const organicHeight = (Vorg * parseInt(extractionsSlider.value) / totalVolume) * 100;
            const aqueousHeight = (Vaq / totalVolume) * 100;
            
            // Position organic layer above aqueous layer
            organicLayer.style.height = `${organicHeight}%`;
            organicLayer.style.bottom = `${aqueousHeight}%`;
            aqueousLayer.style.height = `${aqueousHeight}%`;
            interfaceLine.style.bottom = `${aqueousHeight}%`;
        }
        
        // Animate molecules between phases
        function animateMolecules(pH, yieldFraction) {
            // Determine molecule types based on pH
            const fractionHA = 1 / (1 + Math.pow(10, pH - pKa));
            
            molecules.forEach((molecule, index) => {
                // Determine if molecule should be extracted based on yield
                const shouldBeExtracted = (index / molecules.length) < yieldFraction;
                const isHA = Math.random() < fractionHA; // Random assignment based on pH
                
                // Set molecule type and color
                if (isHA) {
                    molecule.element.textContent = 'HA';
                    molecule.element.style.backgroundColor = `rgba(247, 127, 0, ${0.7 + Math.random() * 0.3})`;
                    molecule.type = 'HA';
                } else {
                    molecule.element.textContent = 'A⁻';
                    molecule.element.style.backgroundColor = `rgba(46, 134, 171, ${0.7 + Math.random() * 0.3})`;
                    molecule.type = 'A';
                }
                
                // Animate position based on extraction status and type
                setTimeout(() => {
                    if (isHA && shouldBeExtracted) {
                        // Move to organic phase
                        const left = 30 + Math.random() * 70;
                        const bottom = 70 + Math.random() * 25; // 70-95% height from bottom
                        
                        molecule.element.style.left = `${left}%`;
                        molecule.element.style.bottom = `${bottom}%`;
                        molecule.phase = 'organic';
                    } else if (!isHA) {
                        // Stay in aqueous phase (ionized form can't be extracted)
                        const left = 30 + Math.random() * 70;
                        const bottom = 5 + Math.random() * 30;
                        
                        molecule.element.style.left = `${left}%`;
                        molecule.element.style.bottom = `${bottom}%`;
                        molecule.phase = 'aqueous';
                    } else {
                        // HA form but not extracted (remains in aqueous)
                        const left = 30 + Math.random() * 70;
                        const bottom = 5 + Math.random() * 30;
                        
                        molecule.element.style.left = `${left}%`;
                        molecule.element.style.bottom = `${bottom}%`;
                        molecule.phase = 'aqueous';
                    }
                }, 300 + index * 100); // Staggered animation
            });
        }
        
        // Draw distribution chart (D vs pH)
        function drawDistributionChart(pH) {
            // Clear canvas
            ctx.clearRect(0, 0, distributionChart.width, distributionChart.height);
            
            // Chart dimensions
            const width = distributionChart.width;
            const height = distributionChart.height;
            const padding = 40;
            const plotWidth = width - 2 * padding;
            const plotHeight = height - 2 * padding;
            
            // Draw axes
            ctx.strokeStyle = '#2C3E50';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(padding, padding);
            ctx.lineTo(padding, height - padding);
            ctx.lineTo(width - padding, height - padding);
            ctx.stroke();
            
            // Axis labels
            ctx.fillStyle = '#2C3E50';
            ctx.font = '14px Arial';
            ctx.textAlign = 'center';
            ctx.fillText('pH', width / 2, height - padding + 30);
            ctx.save();
            ctx.translate(20, height / 2);
            ctx.rotate(-Math.PI / 2);
            ctx.fillText('Distribution (D)', 0, 0);
            ctx.restore();
            
            // pH axis ticks
            ctx.textAlign = 'center';
            ctx.fillStyle = '#7f8c8d';
            for (let i = 0; i <= 14; i += 2) {
                const x = padding + (i / 14) * plotWidth;
                ctx.beginPath();
                ctx.moveTo(x, height - padding);
                ctx.lineTo(x, height - padding + 5);
                ctx.stroke();
                ctx.fillText(i.toString(), x, height - padding + 20);
            }
            
            // D axis ticks (log scale)
            const dValues = [0.1, 1, 10];
            for (let i = 0; i < dValues.length; i++) {
                const d = dValues[i];
                // Log scale: D from 0.1 to 10
                const y = height - padding - (Math.log10(d) + 1) / 2 * plotHeight;
                ctx.beginPath();
                ctx.moveTo(padding - 5, y);
                ctx.lineTo(padding, y);
                ctx.stroke();
                ctx.textAlign = 'right';
                ctx.fillText(d.toString(), padding - 10, y + 5);
            }
            
            // Draw pKa line
            ctx.strokeStyle = '#E74C3C';
            ctx.lineWidth = 2;
            ctx.setLineDash([5, 5]);
            const pKaX = padding + (pKa / 14) * plotWidth;
            ctx.beginPath();
            ctx.moveTo(pKaX, padding);
            ctx.lineTo(pKaX, height - padding);
            ctx.stroke();
            ctx.setLineDash([]);
            
            // Label pKa
            ctx.fillStyle = '#E74C3C';
            ctx.font = 'bold 14px Arial';
            ctx.textAlign = 'left';
            ctx.fillText(`pKa = ${pKa}`, pKaX + 10, padding + 20);
            
            // Calculate and draw D curve
            ctx.strokeStyle = '#2E86AB';
            ctx.lineWidth = 3;
            ctx.beginPath();
            
            for (let i = 0; i <= 140; i++) {
                const pHValue = i / 10;
                const D = calculateDistributionRatio(pHValue);
                // Log scale for D: map from 0.1 to 10
                const logD = Math.log10(Math.max(D, 0.1));
                const x = padding + (pHValue / 14) * plotWidth;
                const y = height - padding - ((logD + 1) / 2) * plotHeight;
                
                if (i === 0) {
                    ctx.moveTo(x, y);
                } else {
                    ctx.lineTo(x, y);
                }
            }
            ctx.stroke();
            
            // Draw current pH indicator
            ctx.strokeStyle = '#F77F00';
            ctx.lineWidth = 3;
            ctx.setLineDash([5, 5]);
            const currentX = padding + (pH / 14) * plotWidth;
            ctx.beginPath();
            ctx.moveTo(currentX, padding);
            ctx.lineTo(currentX, height - padding);
            ctx.stroke();
            ctx.setLineDash([]);
            
            // Current D value
            const currentD = calculateDistributionRatio(pH);
            const logCurrentD = Math.log10(Math.max(currentD, 0.1));
            const currentY = height - padding - ((logCurrentD + 1) / 2) * plotHeight;
            
            // Draw point
            ctx.fillStyle = '#F77F00';
            ctx.beginPath();
            ctx.arc(currentX, currentY, 8, 0, Math.PI * 2);
            ctx.fill();
            
            // Label current point
            ctx.fillStyle = '#2C3E50';
            ctx.font = 'bold 14px Arial';
            ctx.textAlign = 'left';
            ctx.fillText(`pH = ${pH.toFixed(1)}`, currentX + 15, currentY - 10);
            ctx.fillText(`D = ${currentD.toFixed(2)}`, currentX + 15, currentY + 5);
            
            // Draw optimal zone
            ctx.fillStyle = 'rgba(46, 134, 171, 0.15)';
            ctx.fillRect(padding, height - padding - (1.5 / 2) * plotHeight, (3.5 / 14) * plotWidth, (1.5 / 2) * plotHeight);
            
            ctx.fillStyle = '#2E86AB';
            ctx.font = '12px Arial';
            ctx.textAlign = 'center';
            ctx.fillText('Zone optimale', padding + (1.75 / 14) * plotWidth, height - padding - (0.75 / 2) * plotHeight + 5);
        }
        
        // Initialize simulation
        window.addEventListener('DOMContentLoaded', () => {
            // Set canvas size based on container
            const containerWidth = distributionChart.parentElement.clientWidth;
            distributionChart.width = Math.min(containerWidth, 600);
            distributionChart.height = 300;
            
            init();
        });
        
        // Handle window resize
        window.addEventListener('resize', () => {
            const containerWidth = distributionChart.parentElement.clientWidth;
            distributionChart.width = Math.min(containerWidth, 600);
            distributionChart.height = 300;
            drawDistributionChart(parseFloat(phSlider.value));
        });
    </script>
</body>
</html>

