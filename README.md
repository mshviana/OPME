# OPME
Ferramenta de decisão
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Classificador Técnico de Materiais: OPME vs Consumo</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
        }
        /* Custom scrollbar for library */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col">

    <!-- Header -->
    <header class="bg-gradient-to-r from-blue-700 to-indigo-800 text-white shadow-md">
        <div class="max-w-7xl mx-auto px-4 py-5 sm:px-6 lg:px-8 flex flex-col md:flex-row justify-between items-center gap-4">
            <div class="flex items-center gap-3">
                <div class="bg-white/10 p-2.5 rounded-lg">
                    <!-- Stethoscope Icon -->
                    <svg class="w-8 h-8 text-blue-200" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-3 7h3m-3 4h3m-6-4h.01M9 16h.01"></path>
                    </svg>
                </div>
                <div>
                    <h1 class="text-2xl font-bold tracking-tight">Decisor Técnico de Cadastro</h1>
                    <p class="text-xs text-blue-200">Padronização Científica e Sanitária: OPME vs. Material de Consumo</p>
                </div>
            </div>
            <div class="flex gap-2 text-sm">
                <span class="bg-blue-600/50 px-3 py-1.5 rounded-full border border-blue-500/30 text-xs flex items-center gap-1.5 font-medium">
                    <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
                    Versão de Critérios Técnicos (ANVISA RDC 751)
                </span>
            </div>
        </div>
    </header>

    <!-- Main Workspace -->
    <main class="flex-grow max-w-7xl mx-auto px-4 py-8 sm:px-6 lg:px-8 w-full">
        
        <!-- Navigation Tabs -->
        <div class="flex border-b border-slate-200 mb-8 overflow-x-auto">
            <button onclick="switchTab('decisor')" id="tab-decisor" class="px-5 py-3 border-b-2 border-blue-600 text-blue-600 font-semibold text-sm transition-all whitespace-nowrap flex items-center gap-2">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                Assistente de Cadastro
            </button>
            <button onclick="switchTab('biblioteca')" id="tab-biblioteca" class="px-5 py-3 border-b-2 border-transparent text-slate-500 hover:text-slate-700 font-medium text-sm transition-all whitespace-nowrap flex items-center gap-2">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path></svg>
                Biblioteca de Referência Rápida
            </button>
            <button onclick="switchTab('regras')" id="tab-regras" class="px-5 py-3 border-b-2 border-transparent text-slate-500 hover:text-slate-700 font-medium text-sm transition-all whitespace-nowrap flex items-center gap-2">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path></svg>
                Matriz de Critérios Técnicos
            </button>
        </div>

        <!-- Notification Banner Container -->
        <div id="toast-container" class="hidden mb-6 p-4 rounded-xl border flex justify-between items-center transition-all duration-300">
            <span id="toast-text" class="text-sm font-medium"></span>
            <button onclick="hideToast()" class="text-slate-400 hover:text-slate-600">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
            </button>
        </div>

        <!-- TAB: DECISOR INTERATIVO -->
        <section id="pane-decisor" class="grid grid-cols-1 lg:grid-cols-12 gap-8">
            
            <!-- Left Side: Interactive Wizard/Survey -->
            <div class="lg:col-span-7 bg-white p-6 rounded-2xl shadow-sm border border-slate-200">
                <div class="flex items-center justify-between mb-6 pb-4 border-b border-slate-100">
                    <h2 class="text-lg font-bold text-slate-800 flex items-center gap-2">
                        <span class="bg-blue-100 text-blue-700 w-6 h-6 rounded-full flex items-center justify-center text-xs">?</span>
                        Avaliação Técnica do Dispositivo
                    </h2>
                    <button onclick="resetWizard()" class="text-xs text-rose-600 hover:text-rose-700 font-semibold flex items-center gap-1 transition-colors">
                        <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"></path></svg>
                        Limpar Dados
                    </button>
                </div>

                <!-- Input Item Name -->
                <div class="mb-6">
                    <label class="block text-sm font-semibold text-slate-700 mb-2">Nome Completo do Item a Cadastrar</label>
                    <input type="text" id="input-item-name" oninput="runLogic()" placeholder="Ex: Cateter Balão para Angioplastia Coronária" class="w-full px-4 py-2.5 rounded-lg border border-slate-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all placeholder:text-slate-400">
                </div>

                <!-- Step 1: Classe ANVISA -->
                <div class="mb-6 bg-slate-50 p-4 rounded-xl border border-slate-200">
                    <h3 class="text-sm font-bold text-slate-700 mb-3 flex items-center gap-1.5">
                        <span class="text-blue-600">1.</span> Classe de Risco Sanitário (ANVISA RDC 751/2022)
                    </h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <label class="relative flex flex-col p-3 bg-white border border-slate-200 rounded-lg cursor-pointer hover:bg-slate-50 transition-all">
                            <input type="radio" name="anvisa_class" value="classe_1" onchange="runLogic()" class="absolute right-3 top-3 text-blue-600 focus:ring-blue-500">
                            <span class="text-xs font-bold text-slate-500 uppercase">Classe I</span>
                            <span class="text-sm font-semibold text-slate-800 mt-1">Baixo Risco</span>
                            <span class="text-xxs text-slate-400 mt-1">Equipamentos não invasivos, compressas comuns, etc.</span>
                        </label>
                        <label class="relative flex flex-col p-3 bg-white border border-slate-200 rounded-lg cursor-pointer hover:bg-slate-50 transition-all">
                            <input type="radio" name="anvisa_class" value="classe_2" onchange="runLogic()" class="absolute right-3 top-3 text-blue-600 focus:ring-blue-500">
                            <span class="text-xs font-bold text-slate-500 uppercase">Classe II</span>
                            <span class="text-sm font-semibold text-slate-800 mt-1">Médio Risco</span>
                            <span class="text-xxs text-slate-400 mt-1">Seringas, agulhas descartáveis, cateteres periféricos básicos.</span>
                        </label>
                        <label class="relative flex flex-col p-3 bg-white border border-slate-200 rounded-lg cursor-pointer hover:bg-slate-50 transition-all">
                            <input type="radio" name="anvisa_class" value="classe_3" onchange="runLogic()" class="absolute right-3 top-3 text-blue-600 focus:ring-blue-500" checked>
                            <span class="text-xs font-bold text-slate-500 uppercase">Classe III</span>
                            <span class="text-sm font-semibold text-slate-800 mt-1">Alto Risco</span>
                            <span class="text-xxs text-slate-400 mt-1">Fios guias hidrofílicos, implantes ortopédicos básicos, etc.</span>
                        </label>
                        <label class="relative flex flex-col p-3 bg-white border border-slate-200 rounded-lg cursor-pointer hover:bg-slate-50 transition-all">
                            <input type="radio" name="anvisa_class" value="classe_4" onchange="runLogic()" class="absolute right-3 top-3 text-blue-600 focus:ring-blue-500">
                            <span class="text-xs font-bold text-slate-500 uppercase">Classe IV</span>
                            <span class="text-sm font-semibold text-slate-800 mt-1">Máximo Risco</span>
                            <span class="text-xxs text-slate-400 mt-1">Stents coronários, marcapassos, implantes ativos e neurológicos.</span>
                        </label>
                    </div>
                </div>

                <!-- Step 2: Sítio Anatômico / Grau de Invasividade -->
                <div class="mb-6 bg-slate-50 p-4 rounded-xl border border-slate-200">
                    <h3 class="text-sm font-bold text-slate-700 mb-3 flex items-center gap-1.5">
                        <span class="text-blue-600">2.</span> Sítio Anatômico e Invasividade Corporal
                    </h3>
                    <div class="space-y-2">
                        <label class="flex items-start gap-3 p-2 bg-white rounded-lg border border-slate-200 cursor-pointer hover:bg-slate-50">
                            <input type="radio" name="sitio" value="superficial" onchange="runLogic()" class="mt-1 text-blue-600">
                            <div class="text-xs">
                                <span class="font-bold block text-slate-800">Superficial / Pele / Mucosas de entrada</span>
                                <span class="text-slate-500">Contato apenas externo, pele íntegra ou pequenas mucosas naturais (sem perfuração profunda).</span>
                            </div>
                        </label>
                        <label class="flex items-start gap-3 p-2 bg-white rounded-lg border border-slate-200 cursor-pointer hover:bg-slate-50">
                            <input type="radio" name="sitio" value="invasivo_geral" onchange="runLogic()" class="mt-1 text-blue-600">
                            <div class="text-xs">
                                <span class="font-bold block text-slate-800">Invasivo Geral (Tecidos moles, ossos periféricos, músculos)</span>
                                <span class="text-slate-500">Penetra por meio de cirurgia ou punção em órgãos comuns ou esqueleto comum.</span>
                            </div>
                        </label>
                        <label class="flex items-start gap-3 p-2 bg-white rounded-lg border border-slate-200 cursor-pointer hover:bg-slate-50" checked>
                            <input type="radio" name="sitio" value="sistema_central" onchange="runLogic()" class="mt-1 text-blue-600" checked>
                            <div class="text-xs">
                                <span class="font-bold block text-slate-800">Invasivo em Sistema Circulatório Central ou Nervoso Central</span>
                                <span class="text-slate-500">Contato direto com coração, cérebro, medula, artérias coronárias, aorta ou ramificações vitais primárias.</span>
                            </div>
                        </label>
                    </div>
                </div>

                <!-- Step 3: Tempo de Contato / Ciclo de Vida -->
                <div class="mb-6 bg-slate-50 p-4 rounded-xl border border-slate-200">
                    <h3 class="text-sm font-bold text-slate-700 mb-3 flex items-center gap-1.5">
                        <span class="text-blue-600">3.</span> Tempo de Contato e Ciclo de Vida no Corpo
                    </h3>
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-xs">
                        <label class="flex flex-col p-3 bg-white border border-slate-200 rounded-lg cursor-pointer hover:bg-slate-50">
                            <div class="flex items-center gap-2 mb-1">
                                <input type="radio" name="tempo" value="transitorio" onchange="runLogic()" class="text-blue-600" checked>
                                <span class="font-bold text-slate-800">Transitório (< 60 min)</span>
                            </div>
                            <span class="text-slate-500">Usado temporariamente no ato cirúrgico e removido de imediato.</span>
                        </label>
                        <label class="flex flex-col p-3 bg-white border border-slate-200 rounded-lg cursor-pointer hover:bg-slate-50">
                            <div class="flex items-center gap-2 mb-1">
                                <input type="radio" name="tempo" value="temporario" onchange="runLogic()" class="text-blue-600">
                                <span class="font-bold text-slate-800">Curto Prazo (Até 30 dias)</span>
                            </div>
                            <span class="text-slate-500">Permanência temporária (ex: drenos, cateteres de duplo lúmen).</span>
                        </label>
                        <label class="flex flex-col p-3 bg-white border border-slate-200 rounded-lg cursor-pointer hover:bg-slate-50">
                            <div class="flex items-center gap-2 mb-1">
                                <input type="radio" name="tempo" value="permanente" onchange="runLogic()" class="text-blue-600">
                                <span class="font-bold text-slate-800">Longo Prazo / Permanente</span>
                            </div>
                            <span class="text-slate-500">Implantado para substituição anatômica definitiva (> 30 dias).</span>
                        </label>
                    </div>
                </div>

                <!-- Step 4: Engenharia de Materiais e Biocompatibilidade -->
                <div class="bg-slate-50 p-4 rounded-xl border border-slate-200">
                    <h3 class="text-sm font-bold text-slate-700 mb-3 flex items-center gap-1.5">
                        <span class="text-blue-600">4.</span> Engenharia de Materiais & Propriedades Avançadas
                    </h3>
                    <p class="text-xxs text-slate-500 mb-3">Marque todas as opções técnicas aplicáveis ao material avaliado:</p>
                    <div class="space-y-2.5">
                        <label class="flex items-start gap-3 cursor-pointer">
                            <input type="checkbox" id="chk-hidrofilico" onchange="runLogic()" class="mt-1 rounded text-blue-600 focus:ring-blue-500 w-4 h-4" checked>
                            <div class="text-xs">
                                <span class="font-semibold block text-slate-800">Revestimento Ativo / Reatividade Biológica</span>
                                <span class="text-slate-500">O material é revestido de polímero hidrofílico (escorregadio ao líquido) ou possui liberação farmacológica ativa.</span>
                            </div>
                        </label>
                        <label class="flex items-start gap-3 cursor-pointer">
                            <input type="checkbox" id="chk-radiopaco" onchange="runLogic()" class="mt-1 rounded text-blue-600 focus:ring-blue-500 w-4 h-4" checked>
                            <div class="text-xs">
                                <span class="font-semibold block text-slate-800">Radiopacidade Integrada</span>
                                <span class="text-slate-500">Possui marcadores físicos específicos em metais de transição (Ouro, Platina, Tungstênio) para visualização radiológica direta.</span>
                            </div>
                        </label>
                        <label class="flex items-start gap-3 cursor-pointer">
                            <input type="checkbox" id="chk-biocompatibilidade" onchange="runLogic()" class="mt-1 rounded text-blue-600 focus:ring-blue-500 w-4 h-4">
                            <div class="text-xs">
                                <span class="font-semibold block text-slate-800">Ligas Metálicas de Memória de Forma ou Alta Tecnologia</span>
                                <span class="text-slate-500">Construído em Titânio grau médico, Nitinol, Polímero PEEK, ou cerâmicas ortopédicas estruturais.</span>
                            </div>
                        </label>
                        <label class="flex items-start gap-3 cursor-pointer">
                            <input type="checkbox" id="chk-rastreabilidade" onchange="runLogic()" class="mt-1 rounded text-blue-600 focus:ring-blue-500 w-4 h-4" checked>
                            <div class="text-xs">
                                <span class="font-semibold block text-slate-800">Rastreabilidade Rígida Exigida</span>
                                <span class="text-slate-500">Exige obrigatoriamente etiqueta de Lote e Número de Série no prontuário do paciente (norma de tecnovigilância ANVISA).</span>
                            </div>
                        </label>
                    </div>
                </div>

            </div>

            <!-- Right Side: Real-time Analysis & Justification -->
            <div class="lg:col-span-5 flex flex-col gap-6">
                
                <!-- Main Decision Result Box -->
                <div id="box-decision" class="p-6 rounded-2xl shadow-sm border text-white transition-all duration-300 flex flex-col justify-between bg-gradient-to-br from-indigo-900 to-indigo-950 border-indigo-700">
                    <div>
                        <div class="flex items-center justify-between mb-4">
                            <span class="text-xs font-bold tracking-wider uppercase bg-white/20 px-2.5 py-1 rounded-md text-blue-100">Resultado Técnico</span>
                            <span id="score-indicator" class="text-xs font-semibold px-2.5 py-1 rounded-md bg-indigo-500/30 text-indigo-200">Sensibilidade: Alta</span>
                        </div>
                        
                        <h3 id="txt-item-title" class="text-lg font-bold truncate mb-1">Cateter Balão para Angioplastia Coronária</h3>
                        <p id="txt-decision-badge" class="text-2xl font-extrabold text-indigo-300 tracking-tight">OPME (Material Especial)</p>
                    </div>

                    <!-- Visual Indicator Bar -->
                    <div class="my-6">
                        <div class="flex justify-between text-xs text-indigo-300 mb-1.5 font-semibold">
                            <span>Perfil Técnico: Consumo</span>
                            <span>OPME</span>
                        </div>
                        <div class="w-full bg-indigo-950/80 rounded-full h-3.5 p-0.5 border border-indigo-700/50">
                            <div id="bar-probability" class="bg-gradient-to-r from-blue-400 to-indigo-400 h-2 rounded-full transition-all duration-500" style="width: 85%;"></div>
                        </div>
                    </div>

                    <div class="bg-white/5 rounded-xl p-4 border border-white/10">
                        <h4 class="text-xs font-bold uppercase tracking-wider text-indigo-200 mb-2 flex items-center gap-1.5">
                            <svg class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"></path></svg>
                            Pilares do Diagnóstico
                        </h4>
                        <ul id="list-reasons" class="text-xs space-y-2 text-indigo-100">
                            <!-- Populated by JS -->
                        </ul>
                    </div>
                </div>

                <!-- Technical Justification Box (Copiable) -->
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex-grow flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <h3 class="text-sm font-bold text-slate-800">Parecer Técnico Recomendado</h3>
                            <span class="text-xxs text-slate-400 font-semibold uppercase">Pronto para o ERP/Prontuário</span>
                        </div>
                        <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 font-mono text-xs text-slate-600 min-h-[140px] max-h-[220px] overflow-y-auto leading-relaxed" id="txt-justification">
                            <!-- Populated by JS -->
                        </div>
                    </div>
                    
                    <button onclick="copyToClipboard()" class="mt-4 w-full bg-slate-900 hover:bg-slate-800 text-white font-semibold py-2.5 px-4 rounded-xl text-sm flex items-center justify-center gap-2 transition-all shadow-sm">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m-5 10v6m0-3h6"></path></svg>
                        Copiar Parecer Técnico
                    </button>
                </div>

            </div>

        </section>

        <!-- TAB: BIBLIOTECA DE EXEMPLOS -->
        <section id="pane-biblioteca" class="hidden bg-white p-6 rounded-2xl shadow-sm border border-slate-200">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4 mb-6 pb-4 border-b border-slate-200">
                <div>
                    <h2 class="text-lg font-bold text-slate-800">Biblioteca de Consulta Rápida</h2>
                    <p class="text-xs text-slate-500">Modelos clássicos padronizados segundo critérios regulatórios.</p>
                </div>
                <div class="w-full md:w-80">
                    <input type="text" id="library-search" onkeyup="filterLibrary()" placeholder="Buscar material (ex: fio guia, seringa)..." class="w-full px-4 py-2 rounded-lg border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500">
                </div>
            </div>

            <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse text-xs md:text-sm">
                    <thead>
                        <tr class="bg-slate-50 border-b border-slate-200 text-slate-500 font-bold">
                            <th class="p-3">Nome Técnico / Item</th>
                            <th class="p-3">Classe ANVISA</th>
                            <th class="p-3">Categoria</th>
                            <th class="p-3">Justificativa de Classificação</th>
                            <th class="p-3 text-right">Ação</th>
                        </tr>
                    </thead>
                    <tbody id="library-table-body" class="divide-y divide-slate-100">
                        <!-- Populated by JS -->
                    </tbody>
                </table>
            </div>
        </section>

        <!-- TAB: MATRIZ DE REGRAS -->
        <section id="pane-regras" class="hidden grid grid-cols-1 md:grid-cols-2 gap-8">
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200">
                <h2 class="text-lg font-bold text-slate-800 mb-4 pb-2 border-b border-slate-100">Pilares Técnicos das OPMEs</h2>
                <div class="space-y-4 text-sm leading-relaxed">
                    <div class="p-3.5 bg-blue-50 rounded-xl border border-blue-100">
                        <span class="font-bold text-blue-800 block text-xs uppercase tracking-wider mb-1">1. Rastreabilidade Obrigatória</span>
                        <p class="text-xs text-blue-700">Normas técnicas exigem rastreamento completo de lote e série no prontuário do paciente por fins de segurança sanitária, permitindo isolamento em caso de contaminação ou desvio fabril.</p>
                    </div>
                    <div class="p-3.5 bg-indigo-50 rounded-xl border border-indigo-100">
                        <span class="font-bold text-indigo-800 block text-xs uppercase tracking-wider mb-1">2. Biocompatibilidade e Engenharia</span>
                        <p class="text-xs text-indigo-700">O material é projetado para interagir quimicamente com tecidos ou fluidos do organismo. Exige testes rigorosos de citotoxicidade e biocompatibilidade segundo a ISO 10993.</p>
                    </div>
                    <div class="p-3.5 bg-purple-50 rounded-xl border border-purple-100">
                        <span class="font-bold text-purple-800 block text-xs uppercase tracking-wider mb-1">3. Invasibilidade Crítica</span>
                        <p class="text-xs text-purple-700">Se o produto adentra o coração, cérebro ou ramificações do sistema circulatório central, ele representa risco direto de vida se houver falha mecânica. Logo, é categorizado preventivamente como material especial.</p>
                    </div>
                </div>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200">
                <h2 class="text-lg font-bold text-slate-800 mb-4 pb-2 border-b border-slate-100">Por que evitar critérios puramente comerciais?</h2>
                <div class="space-y-4 text-sm leading-relaxed">
                    <p class="text-xs text-slate-600">A estruturação baseada puramente nas tabelas comerciais dos convênios (como cobrança por pacotes ou tabelas próprias de taxas) é altamente flutuante e varia de operadora para operadora.</p>
                    
                    <div class="border-l-4 border-amber-500 pl-4 py-1">
                        <span class="font-semibold block text-slate-700 text-xs">Exemplo Técnico Real:</span>
                        <p class="text-xs text-slate-500 mt-1">O <strong>Fio Guia Hidrofílico</strong> pode ser cobrado como taxa inclusa em pacote por determinados contratos. No entanto, por sua classificação de risco (Classe III ANVISA) e sua tecnologia de revestimento, ele é e continuará sendo um <strong>Material Especial</strong>, devendo ser classificado como tal no seu almoxarifado de cadastro.</p>
                    </div>

                    <div class="bg-slate-50 p-4 rounded-xl border border-slate-200">
                        <span class="font-bold block text-slate-700 text-xs mb-1.5">Tabela de Classes ANVISA e Enquadramento:</span>
                        <div class="grid grid-cols-2 gap-2 text-xxs">
                            <div class="bg-white p-2 rounded border border-slate-200">
                                <span class="font-bold block">Classe I (Baixo)</span>
                                99% Material de Consumo
                            </div>
                            <div class="bg-white p-2 rounded border border-slate-200">
                                <span class="font-bold block">Classe II (Médio)</span>
                                Geralmente Consumo
                            </div>
                            <div class="bg-white p-2 rounded border border-slate-200">
                                <span class="font-bold block text-indigo-700">Classe III (Alto)</span>
                                Majoritariamente OPME
                            </div>
                            <div class="bg-white p-2 rounded border border-slate-200">
                                <span class="font-bold block text-indigo-700">Classe IV (Máximo)</span>
                                100% OPME
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 text-xs py-6 mt-12 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center flex flex-col md:flex-row justify-between items-center gap-4">
            <p>© 2026 Sistema de Padronização e Cadastro Técnico. Todos os direitos reservados.</p>
            <p>Conforme diretrizes técnicas da ANVISA e biocompatibilidade internacional (ISO 10993).</p>
        </div>
    </footer>

    <!-- Interactive JS Logic -->
    <script>
        // Database of Examples for the Library
        const libraryData = [
            { name: 'Fio Guia Hidrofílico (Terumo)', class: 'Classe III', category: 'OPME', desc: 'Contém revestimento hidrofílico que desliza por vasos e radiopacidade integrada.' },
            { name: 'Cateter Diagnóstico JR', class: 'Classe III', category: 'OPME', desc: 'Dispositivo pré-moldado específico para guiar contraste e canular a coronária direita.' },
            { name: 'Introdutor Radial (Bainha)', class: 'Classe III', category: 'OPME', desc: 'Acesso arterial com válvula hemostática, inserção no sistema vascular periférico/central.' },
            { name: 'Prótese de Quadril (Titânio)', class: 'Classe IV', category: 'OPME (Prótese)', desc: 'Implante estrutural permanente para substituição de articulação óssea.' },
            { name: 'Seringa Descartável Luer Lock 10ml', class: 'Classe II', category: 'Material de Consumo', desc: 'Apenas para aspiração e infusão de líquidos gerais, sem biocompatibilidade avançada.' },
            { name: 'Fio de Sutura Mononylon 3-0', class: 'Classe II', category: 'Material de Consumo', desc: 'Consumido e descartado, sem rastreabilidade rígida exigida de lote individual para auditoria.' },
            { name: 'Campo Cirúrgico de TNT', class: 'Classe I', category: 'Material de Consumo', desc: 'Barreira física de uso superficial na pele íntegra.' },
            { name: 'Grampeador Linear Cortante', class: 'Classe III', category: 'OPME', desc: 'Suporte cirúrgico de alto custo que executa grampeamento estrutural de tecidos internos.' },
            { name: 'Torneira de 3 vias (Three-way)', class: 'Classe II', category: 'Material de Consumo', desc: 'Controle de fluxo de infusão de medicamentos simples.' },
            { name: 'Stent Coronário Farmacológico', class: 'Classe IV', category: 'OPME (Prótese)', desc: 'Implante expansível permanente no sistema circulatório central com liberação farmacológica.' }
        ];

        // Tab Switching
        function switchTab(tabId) {
            // Hide all panes
            document.getElementById('pane-decisor').classList.add('hidden');
            document.getElementById('pane-biblioteca').classList.add('hidden');
            document.getElementById('pane-regras').classList.add('hidden');

            // Reset tab classes
            const tabs = ['decisor', 'biblioteca', 'regras'];
            tabs.forEach(t => {
                const el = document.getElementById(`tab-${t}`);
                el.classList.remove('border-blue-600', 'text-blue-600');
                el.classList.add('border-transparent', 'text-slate-500');
            });

            // Show selected pane and style tab
            document.getElementById(`pane-${tabId}`).classList.remove('hidden');
            const activeTab = document.getElementById(`tab-${tabId}`);
            activeTab.classList.remove('border-transparent', 'text-slate-500');
            activeTab.classList.add('border-blue-600', 'text-blue-600');
        }

        // Search Filter for Library
        function filterLibrary() {
            const query = document.getElementById('library-search').value.toLowerCase();
            const filtered = libraryData.filter(item => 
                item.name.toLowerCase().includes(query) || 
                item.desc.toLowerCase().includes(query) ||
                item.category.toLowerCase().includes(query)
            );
            renderLibrary(filtered);
        }

        // Render Library Data
        function renderLibrary(data) {
            const tbody = document.getElementById('library-table-body');
            tbody.innerHTML = '';
            
            if(data.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" class="p-8 text-center text-slate-400">Nenhum material encontrado.</td></tr>`;
                return;
            }

            data.forEach(item => {
                const isOpme = item.category.startsWith('OPME');
                const badgeClass = isOpme 
                    ? 'bg-indigo-100 text-indigo-700 font-bold' 
                    : 'bg-emerald-100 text-emerald-800 font-medium';
                
                const tr = document.createElement('tr');
                tr.className = "hover:bg-slate-50 transition-colors border-b border-slate-100";
                tr.innerHTML = `
                    <td class="p-3 font-semibold text-slate-800">${item.name}</td>
                    <td class="p-3 text-slate-500 text-xs font-semibold">${item.class}</td>
                    <td class="p-3"><span class="px-2.5 py-1 rounded-full text-xxs ${badgeClass}">${item.category}</span></td>
                    <td class="p-3 text-slate-600 text-xs max-w-md">${item.desc}</td>
                    <td class="p-3 text-right">
                        <button onclick="loadMaterialToWizard('${item.name}')" class="text-xs bg-slate-100 hover:bg-slate-200 text-slate-700 px-3 py-1.5 rounded-lg transition-colors font-semibold">
                            Testar no Assistente
                        </button>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        // Load a material from library directly to wizard to test
        function loadMaterialToWizard(name) {
            document.getElementById('input-item-name').value = name;
            
            // Apply corresponding values based on specific pre-defined rules
            const lowerName = name.toLowerCase();
            if (lowerName.includes('stent') || lowerName.includes('marcapasso') || lowerName.includes('prótese')) {
                setRadio('anvisa_class', 'classe_4');
                setRadio('sitio', 'sistema_central');
                setRadio('tempo', 'permanente');
                setCheckbox('chk-hidrofilico', lowerName.includes('stent'));
                setCheckbox('chk-radiopaco', true);
                setCheckbox('chk-biocompatibilidade', true);
                setCheckbox('chk-rastreabilidade', true);
            } else if (lowerName.includes('fio guia') || lowerName.includes('cateter') || lowerName.includes('introdutor')) {
                setRadio('anvisa_class', 'classe_3');
                setRadio('sitio', 'sistema_central');
                setRadio('tempo', 'transitorio');
                setCheckbox('chk-hidrofilico', true);
                setCheckbox('chk-radiopaco', true);
                setCheckbox('chk-biocompatibilidade', false);
                setCheckbox('chk-rastreabilidade', true);
            } else if (lowerName.includes('grampeador')) {
                setRadio('anvisa_class', 'classe_3');
                setRadio('sitio', 'invasivo_geral');
                setRadio('tempo', 'transitorio');
                setCheckbox('chk-hidrofilico', false);
                setCheckbox('chk-radiopaco', false);
                setCheckbox('chk-biocompatibilidade', false);
                setCheckbox('chk-rastreabilidade', true);
            } else {
                setRadio('anvisa_class', 'classe_2');
                setRadio('sitio', 'superficial');
                setRadio('tempo', 'transitorio');
                setCheckbox('chk-hidrofilico', false);
                setCheckbox('chk-radiopaco', false);
                setCheckbox('chk-biocompatibilidade', false);
                setCheckbox('chk-rastreabilidade', false);
            }

            switchTab('decisor');
            runLogic();
            showToast(`Material "${name}" carregado com sucesso no Assistente de Avaliação!`, 'success');
        }

        // Helpers to set form values programmatically
        function setRadio(name, value) {
            const el = document.querySelector(`input[name="${name}"][value="${value}"]`);
            if (el) el.checked = true;
        }
        function setCheckbox(id, value) {
            const el = document.getElementById(id);
            if (el) el.checked = value;
        }

        // Main Decision Logic & Scoring Engine
        function runLogic() {
            const name = document.getElementById('input-item-name').value.trim() || "Item sem identificação";
            document.getElementById('txt-item-title').innerText = name;

            // Gather values
            const anvisa = document.querySelector('input[name="anvisa_class"]:checked').value;
            const sitio = document.querySelector('input[name="sitio"]:checked').value;
            const tempo = document.querySelector('input[name="tempo"]:checked').value;
            
            const isHidrofilico = document.getElementById('chk-hidrofilico').checked;
            const isRadiopaco = document.getElementById('chk-radiopaco').checked;
            const isBiocompativel = document.getElementById('chk-biocompatibilidade').checked;
            const isRastreavel = document.getElementById('chk-rastreabilidade').checked;

            let score = 0; // Scoring system to weigh OPME likelihood (0 to 100)
            let reasons = [];

            // 1. Evaluate ANVISA Class (Strict weight)
            if (anvisa === 'classe_4') {
                score += 50;
                reasons.push("✔️ Classe IV ANVISA (Máximo risco, inerente a implantes de suporte à vida).");
            } else if (anvisa === 'classe_3') {
                score += 30;
                reasons.push("✔️ Classe III ANVISA (Alto risco, inerente a dispositivos cirúrgicos invasivos).");
            } else if (anvisa === 'classe_2') {
                score += 5;
            }

            // 2. Evaluate Sítio Anatômico / Invasividade (Extremely critical technical aspect)
            if (sitio === 'sistema_central') {
                score += 30;
                reasons.push("✔️ Acesso direto ao Sistema Circulatório Central ou Nervoso Central.");
            } else if (sitio === 'invasivo_geral') {
                score += 15;
                reasons.push("✔️ Penetração invasiva em tecidos internos/osso.");
            } else {
                score -= 10;
            }

            // 3. Contact time
            if (tempo === 'permanente') {
                score += 25;
                reasons.push("✔️ Dispositivo de contato permanente/longo prazo no corpo.");
            } else if (tempo === 'temporario') {
                score += 15;
                reasons.push("✔️ Permanência transitória ativa no pós-operatório (Curto prazo).");
            }

            // 4. Engineering & design features
            if (isHidrofilico) {
                score += 10;
                reasons.push("✔️ Revestimento ativo inteligente (polímero hidrofílico/fármaco).");
            }
            if (isRadiopaco) {
                score += 10;
                reasons.push("✔️ Marcadores radiopacos estruturais de platina, ouro ou tungstênio.");
            }
            if (isBiocompativel) {
                score += 10;
                reasons.push("✔️ Material de engenharia metalúrgica avançada (PEEK, Nitinol ou Titânio).");
            }
            if (isRastreavel) {
                score += 15;
                reasons.push("✔️ Rastreabilidade obrigatória de lote e série.");
            }

            // Clamp score between 0 and 100
            score = Math.max(0, Math.min(100, score));

            // Determine categorization based on score
            const isOpme = score >= 45;
            const resultBox = document.getElementById('box-decision');
            const decisionBadge = document.getElementById('txt-decision-badge');
            const probabilityBar = document.getElementById('bar-probability');
            const scoreIndicator = document.getElementById('score-indicator');
            const reasonsList = document.getElementById('list-reasons');
            const justificationBox = document.getElementById('txt-justification');

            probabilityBar.style.width = `${score}%`;

            if (isOpme) {
                // UI styles for OPME
                resultBox.className = "p-6 rounded-2xl shadow-sm border text-white transition-all duration-300 flex flex-col justify-between bg-gradient-to-br from-indigo-900 to-indigo-950 border-indigo-700 shadow-indigo-100";
                decisionBadge.innerText = "OPME (Material Especial)";
                decisionBadge.className = "text-2xl font-extrabold text-indigo-300 tracking-tight";
                scoreIndicator.innerText = `Sensibilidade: ${score}% (Forte OPME)`;
                scoreIndicator.className = "text-xs font-semibold px-2.5 py-1 rounded-md bg-indigo-500/30 text-indigo-200";
            } else {
                // UI styles for Consumo
                resultBox.className = "p-6 rounded-2xl shadow-sm border text-white transition-all duration-300 flex flex-col justify-between bg-gradient-to-br from-slate-800 to-slate-900 border-slate-700 shadow-slate-100";
                decisionBadge.innerText = "Material de Consumo";
                decisionBadge.className = "text-2xl font-extrabold text-emerald-400 tracking-tight";
                scoreIndicator.innerText = `Sensibilidade: ${score}% (Baixo Indicador)`;
                scoreIndicator.className = "text-xs font-semibold px-2.5 py-1 rounded-md bg-emerald-500/30 text-emerald-100";
            }

            // Populate reasons list
            reasonsList.innerHTML = '';
            if (reasons.length === 0) {
                reasonsList.innerHTML = `<li>⚠️ Nenhum pilar de alta complexidade técnica detectado.</li>`;
            } else {
                reasons.forEach(r => {
                    const li = document.createElement('li');
                    li.className = "flex items-start gap-1.5";
                    li.innerText = r;
                    reasonsList.appendChild(li);
                });
            }

            // Generate structured justification for ERP
            const timestamp = new Date().toLocaleDateString('pt-BR');
            const categoryLabel = isOpme ? "OPME (Órteses, Próteses e Materiais Especiais)" : "MATERIAL DE CONSUMO";
            const codeAnvisa = anvisa.replace('classe_', 'Classe ').toUpperCase();
            
            let justificationText = `--- PARECER DE CADASTRO TÉCNICO ---\n`;
            justificationText += `DATA DE AVALIAÇÃO: ${timestamp}\n`;
            justificationText += `PRODUTO: ${name.toUpperCase()}\n`;
            justificationText += `CLASSIFICAÇÃO DE DESTINO: ${categoryLabel}\n`;
            justificationText += `RISCO REGULATÓRIO: ${codeAnvisa} (ANVISA)\n`;
            justificationText += `ANÁLISE DE FISIOPATOLOGIA:\n`;
            
            if (isOpme) {
                justificationText += `- Item enquadrado como material especial devido ao seu grau de risco biológico e invasibilidade.\n`;
                if (sitio === 'sistema_central') {
                    justificationText += `- Atuação direta em contato com o sistema circulatório/nervoso central.\n`;
                }
                if (isRastreavel) {
                    justificationText += `- Atende aos requisitos rígidos de rastreabilidade e tecnovigilância sanitária.\n`;
                }
                if (isHidrofilico || isRadiopaco) {
                    justificationText += `- Engenharia de precisão com revestimentos e marcadores de visibilidade sob fluoroscopia.\n`;
                }
            } else {
                justificationText += `- Item de uso geral, consumível estéril ou descartável periférico.\n`;
                justificationText += `- Ausência de fatores de invasibilidade cardíaca, neurológica ou osteossíntese complexa.\n`;
                justificationText += `- Destinado à dispensação em massa ou kits de consumo básico hospitalar.\n`;
            }
            justificationText += `-------------------------------------`;

            justificationBox.innerText = justificationText;
        }

        // Copy Parecer to Clipboard (Fallback compatible with iframe restrictions)
        function copyToClipboard() {
            const justificationText = document.getElementById('txt-justification').innerText;
            
            // Create a temporary textarea to run execCommand
            const textarea = document.createElement('textarea');
            textarea.value = justificationText;
            textarea.style.position = 'fixed'; // Prevent scrolling to bottom
            document.body.appendChild(textarea);
            textarea.select();
            
            try {
                const successful = document.execCommand('copy');
                if (successful) {
                    showToast('Parecer Técnico copiado para a área de transferência!', 'success');
                } else {
                    showToast('Não foi possível copiar o texto automaticamente.', 'error');
                }
            } catch (err) {
                showToast('Erro ao copiar parecer técnico.', 'error');
            }
            
            document.body.removeChild(textarea);
        }

        // UI Toast Messages
        function showToast(text, type) {
            const toast = document.getElementById('toast-container');
            const toastText = document.getElementById('toast-text');
            
            toastText.innerText = text;
            toast.classList.remove('hidden');
            
            if (type === 'success') {
                toast.className = "mb-6 p-4 rounded-xl border flex justify-between items-center transition-all duration-300 bg-emerald-50 border-emerald-200 text-emerald-800 shadow-sm";
            } else {
                toast.className = "mb-6 p-4 rounded-xl border flex justify-between items-center transition-all duration-300 bg-rose-50 border-rose-200 text-rose-800 shadow-sm";
            }

            // Auto-hide after 5 seconds
            setTimeout(() => {
                hideToast();
            }, 5000);
        }

        function hideToast() {
            document.getElementById('toast-container').classList.add('hidden');
        }

        // Reset wizard forms
        function resetWizard() {
            document.getElementById('input-item-name').value = '';
            setRadio('anvisa_class', 'classe_3');
            setRadio('sitio', 'sistema_central');
            setRadio('tempo', 'transitorio');
            setCheckbox('chk-hidrofilico', true);
            setCheckbox('chk-radiopaco', true);
            setCheckbox('chk-biocompatibilidade', false);
            setCheckbox('chk-rastreabilidade', true);
            runLogic();
            showToast('Formulário de cadastro reiniciado!', 'success');
        }

        // Window Onload initialization
        window.onload = function() {
            renderLibrary(libraryData);
            runLogic();
        }
    </script>
</body>
</html>
