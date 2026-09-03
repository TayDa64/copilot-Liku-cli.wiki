<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="color-scheme" content="dark" />
    <title>Liku — Ambient Intelligence OS</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            bg: { DEFAULT: '#0d1117', card: '#1c2128', sidebar: '#161b22', elevated: '#21262d' },
            border: { DEFAULT: '#30363d', light: '#484f58' },
            accent: { DEFAULT: '#58a6ff', dim: '#388bfd', bright: '#79c0ff' },
            success: { DEFAULT: '#3fb950', dim: '#2ea043' },
            warn: { DEFAULT: '#f0883e', dim: '#d29922' },
            danger: { DEFAULT: '#f85149' },
            purple: { DEFAULT: '#bc8cff', dim: '#a371f7' },
            text: { DEFAULT: '#e6edf3', muted: '#8b949e', dim: '#6e7681' }
          }
        }
      }
    };
    </script>
    <script src="https://unpkg.com/lucide@latest" defer></script>
    <style>
      :root { --sidebar-w: 270px; --topbar-h: 48px; }
      * { box-sizing: border-box; margin: 0; padding: 0; }
      body { background: #0d1117; color: #e6edf3; font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6; }
      ::-webkit-scrollbar { width: 7px; height: 7px; }
      ::-webkit-scrollbar-track { background: #161b22; }
      ::-webkit-scrollbar-thumb { background: #30363d; border-radius: 4px; }
      ::-webkit-scrollbar-thumb:hover { background: #484f58; }
      .page-section { display: none; animation: fadeIn .3s ease; }
      .page-section.active { display: block; }
      @keyframes fadeIn { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }
      .code-block { background: #0d1117; border: 1px solid #30363d; border-radius: 8px; padding: 16px; font-family: 'Courier New', monospace; font-size: 13px; line-height: 1.7; overflow-x: auto; position: relative; white-space: pre; }
      .code-block .copy-btn { position: absolute; top: 8px; right: 8px; background: #21262d; border: 1px solid #30363d; color: #8b949e; border-radius: 6px; padding: 4px 8px; font-size: 11px; cursor: pointer; opacity: 0; transition: opacity .2s; display: flex; align-items: center; gap: 4px; }
      .code-block:hover .copy-btn { opacity: 1; }
      .code-block .copy-btn:hover { color: #e6edf3; border-color: #58a6ff; }
      .kw { color: #ff7b72; } .str { color: #a5d6ff; } .cm { color: #6e7681; font-style: italic; } .fn { color: #d2a8ff; } .num { color: #79c0ff; } .flag { color: #ffa657; }
      .card { background: #1c2128; border: 1px solid #30363d; border-radius: 10px; padding: 20px; transition: transform .2s, box-shadow .2s; }
      .card:hover { transform: translateY(-2px); box-shadow: 0 4px 20px rgba(0,0,0,.3); }
      .stat-card { text-align: center; }
      .stat-card .stat-num { font-size: 2rem; font-weight: 700; color: #58a6ff; font-family: 'Courier New', monospace; }
      .stat-card .stat-label { color: #8b949e; font-size: .85rem; margin-top: 4px; }
      table.doc-table { width: 100%; border-collapse: collapse; font-size: .875rem; }
      table.doc-table thead th { background: #161b22; color: #8b949e; text-align: left; padding: 10px 14px; font-weight: 600; text-transform: uppercase; font-size: .75rem; letter-spacing: .05em; border-bottom: 2px solid #30363d; position: sticky; top: 0; z-index: 2; }
      table.doc-table tbody tr { border-bottom: 1px solid #21262d; }
      table.doc-table tbody tr:nth-child(even) { background: rgba(22,27,34,.5); }
      table.doc-table tbody tr:hover { background: rgba(88,166,255,.05); }
      table.doc-table td { padding: 10px 14px; vertical-align: top; }
      .nav-link { display: flex; align-items: center; gap: 8px; padding: 6px 12px; border-radius: 6px; color: #8b949e; font-size: .8rem; cursor: pointer; transition: all .15s; text-decoration: none; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
      .nav-link:hover { color: #e6edf3; background: rgba(88,166,255,.08); }
      .nav-link.active { color: #58a6ff; background: rgba(88,166,255,.12); font-weight: 600; }
      .nav-section-header { display: flex; align-items: center; justify-content: space-between; padding: 8px 12px; color: #6e7681; font-size: .7rem; font-weight: 700; text-transform: uppercase; letter-spacing: .08em; cursor: pointer; user-select: none; }
      .nav-section-header:hover { color: #8b949e; }
      .section-title { font-size: 1.75rem; font-weight: 700; color: #e6edf3; margin-bottom: 8px; display: flex; align-items: center; gap: 12px; }
      .section-subtitle { color: #8b949e; font-size: .95rem; margin-bottom: 24px; }
      .sticky-header { position: sticky; top: var(--topbar-h); z-index: 5; background: rgba(13,17,23,.85); backdrop-filter: blur(12px); padding: 16px 0; border-bottom: 1px solid #30363d; margin-bottom: 24px; }
      .version-badge { display: inline-flex; align-items: center; gap: 4px; background: rgba(88,166,255,.12); color: #58a6ff; border: 1px solid rgba(88,166,255,.2); border-radius: 9999px; padding: 2px 10px; font-size: 12px; font-weight: 600; font-family: 'Courier New', monospace; }
      .gap-badge { display: inline-flex; align-items: center; gap: 4px; background: rgba(240,136,62,.15); color: #f0883e; border: 1px solid rgba(240,136,62,.3); border-radius: 9999px; padding: 2px 10px; font-size: 11px; font-weight: 600; }
      .accordion-header { display: flex; align-items: center; justify-content: space-between; padding: 10px 14px; background: #1c2128; border: 1px solid #30363d; border-radius: 8px; cursor: pointer; transition: all .15s; margin-bottom: 3px; font-size: .875rem; }
      .accordion-header:hover { border-color: #484f58; }
      .accordion-header.open { border-radius: 8px 8px 0 0; border-bottom-color: transparent; margin-bottom: 0; }
      .accordion-body { display: none; padding: 14px; background: #161b22; border: 1px solid #30363d; border-top: none; border-radius: 0 0 8px 8px; margin-bottom: 3px; }
      .accordion-body.open { display: block; }
      .diagram-box { display: inline-flex; align-items: center; justify-content: center; padding: 8px 14px; background: #1c2128; border: 1px solid #30363d; border-radius: 8px; font-size: .78rem; font-family: 'Courier New', monospace; color: #e6edf3; min-width: 90px; text-align: center; }
      .diagram-arrow { color: #58a6ff; font-size: 1.2rem; margin: 0 4px; }
      .file-tree { font-family: 'Courier New', monospace; font-size: 13px; line-height: 1.8; color: #8b949e; }
      .file-tree .dir { color: #58a6ff; } .file-tree .file { color: #e6edf3; }
      .timeline-entry { position: relative; padding-left: 28px; padding-bottom: 24px; border-left: 2px solid #30363d; }
      .timeline-entry::before { content: ''; position: absolute; left: -6px; top: 4px; width: 10px; height: 10px; border-radius: 50%; background: #58a6ff; border: 2px solid #0d1117; }
      .timeline-entry.current::before { background: #3fb950; box-shadow: 0 0 8px rgba(63,185,80,.4); }
      .search-input { background: #0d1117; border: 1px solid #30363d; border-radius: 6px; padding: 8px 12px 8px 36px; color: #e6edf3; font-size: .85rem; width: 100%; outline: none; transition: border-color .2s; }
      .search-input:focus { border-color: #58a6ff; }
      .search-wrap { position: relative; }
      .search-wrap i { position: absolute; left: 10px; top: 50%; transform: translateY(-50%); color: #6e7681; pointer-events: none; }
      .pillar-card { border-top: 3px solid; }
      .pipeline-step { background: #1c2128; border: 1px solid #30363d; border-radius: 8px; padding: 10px 14px; text-align: center; font-size: .78rem; min-width: 100px; transition: all .2s; }
      .pipeline-step:hover { border-color: #58a6ff; transform: translateY(-2px); }
      .severity-0 { background: rgba(63,185,80,.1); color: #3fb950; }
      .severity-1 { background: rgba(210,168,34,.1); color: #d29922; }
      .severity-2 { background: rgba(240,136,62,.1); color: #f0883e; }
      .severity-3 { background: rgba(248,81,73,.1); color: #f85149; }
      .severity-4 { background: rgba(248,81,73,.2); color: #f85149; font-weight: 700; }
      #progress-bar { position: fixed; top: 0; left: 0; height: 3px; background: linear-gradient(90deg, #58a6ff, #3fb950); z-index: 100; transition: width .1s; width: 0%; }
      #back-to-top { position: fixed; bottom: 80px; right: 24px; width: 40px; height: 40px; border-radius: 50%; background: #21262d; border: 1px solid #30363d; color: #8b949e; cursor: pointer; display: none; align-items: center; justify-content: center; z-index: 50; transition: all .2s; }
      #back-to-top:hover { background: #30363d; color: #58a6ff; }
      #gap-panel { position: fixed; right: 0; top: var(--topbar-h); bottom: 0; width: 340px; background: #161b22; border-left: 1px solid #30363d; z-index: 40; transform: translateX(100%); transition: transform .3s ease; overflow-y: auto; padding: 20px; }
      #gap-panel.open { transform: translateX(0); }
      #gap-toggle { position: fixed; bottom: 24px; right: 24px; width: 52px; height: 52px; border-radius: 50%; background: linear-gradient(135deg, #f0883e, #d29922); border: none; color: #fff; cursor: pointer; z-index: 50; display: flex; align-items: center; justify-content: center; font-size: 18px; box-shadow: 0 4px 16px rgba(240,136,62,.3); transition: transform .2s; }
      #gap-toggle:hover { transform: scale(1.1); }
      .tab-btn { padding: 8px 16px; border-radius: 6px 6px 0 0; border: 1px solid transparent; color: #8b949e; cursor: pointer; font-size: .85rem; background: transparent; transition: all .15s; }
      .tab-btn.active { background: #1c2128; color: #58a6ff; border-color: #30363d; border-bottom-color: #1c2128; }
      .tab-content { display: none; } .tab-content.active { display: block; }
      .invariant-banner { background: rgba(240,136,62,.08); border: 1px solid rgba(240,136,62,.3); border-radius: 10px; padding: 16px 20px; }
      .agent-card { background: #1c2128; border: 1px solid #30363d; border-radius: 10px; padding: 16px; transition: all .2s; }
      .agent-card:hover { border-color: #58a6ff; transform: translateY(-2px); box-shadow: 0 6px 20px rgba(0,0,0,.3); }
      .constraint-card { background: #1c2128; border: 1px solid rgba(248,81,73,.3); border-radius: 10px; padding: 16px; }
      @media (max-width: 767px) {
        #sidebar { transform: translateX(-100%); position: fixed; z-index: 60; width: 280px; }
        #sidebar.open { transform: translateX(0); }
        #main-content { margin-left: 0 !important; }
        #gap-panel { width: 100%; }
        .section-title { font-size: 1.3rem; }
      }
    </style>
</head>
<body data-id="0" class="bg-bg min-h-screen">
    <app-icon data-id="1" hidden data-icon="terminal" data-palette="Dark"></app-icon>
    <div id="progress-bar" data-id="2"></div>

    <!-- TOP BAR -->
    <header data-id="3" class="fixed top-[3px] left-0 right-0 h-[48px] bg-bg/90 backdrop-blur-md border-b border-border z-30 flex items-center px-4 gap-3">
        <button data-id="4" id="mobile-menu-btn" class="md:hidden p-2 text-text-muted hover:text-text"><i data-id="5" data-lucide="menu" class="w-5 h-5"></i></button>
        <div data-id="6" class="flex items-center gap-2">
            <i data-id="7" data-lucide="terminal" class="w-5 h-5 text-accent"></i>
            <span data-id="8" class="font-bold text-sm text-text">Liku</span>
        </div>
        <span data-id="9" class="text-text-muted text-xs hidden sm:inline">/ <span id="breadcrumb-text" data-id="10">Home</span></span>
        <div data-id="11" class="flex-1"></div>
        <span data-id="12" class="version-badge">v0.0.16 · Phase 40</span>
    </header>

    <!-- SIDEBAR -->
    <aside data-id="13" id="sidebar" class="fixed top-[51px] left-0 bottom-0 w-[270px] bg-bg-sidebar border-r border-border overflow-y-auto z-20 transition-transform duration-300">
        <div data-id="14" class="p-3">
            <button data-id="15" id="mobile-close-btn" class="md:hidden absolute top-3 right-3 p-1 text-text-muted hover:text-text"><i data-id="16" data-lucide="x" class="w-5 h-5"></i></button>
            <div data-id="17" class="px-2 pt-1 pb-3 border-b border-border mb-3">
                <div data-id="18" class="font-bold text-text text-base">Liku</div>
                <div data-id="19" class="text-text-dim text-[11px]">Ambient Intelligence OS</div>
                <span data-id="20" class="version-badge mt-1 text-[10px]">v0.0.16</span>
            </div>
            <div data-id="21" class="search-wrap mb-3">
                <i data-id="22" data-lucide="search" class="w-4 h-4"></i>
                <input data-id="23" type="text" id="sidebar-search" class="search-input" placeholder="Search docs..." />
            </div>
            <nav data-id="24" id="sidebar-nav" class="flex flex-col gap-0.5">
                <!-- Overview -->
                <div data-id="25" class="nav-section" data-section-id="s-overview">
                    <div data-id="26" class="nav-section-header" data-collapse="s-overview"><span data-id="27">🏠 Overview</span><i data-id="28" data-lucide="chevron-down" class="w-3 h-3 transition-transform"></i></div>
                    <div data-id="29" class="nav-section-body" data-body="s-overview">
                        <a data-id="30" href="#home" class="nav-link active" data-page="home"><i data-id="31" data-lucide="home" class="w-4 h-4"></i> Home</a>
                    </div>
                </div>
                <!-- Three Pillars -->
                <div data-id="32" class="nav-section" data-section-id="s-pillars">
                    <div data-id="33" class="nav-section-header" data-collapse="s-pillars"><span data-id="34">🧠 Three Pillars</span><i data-id="35" data-lucide="chevron-down" class="w-3 h-3 transition-transform"></i></div>
                    <div data-id="36" class="nav-section-body" data-body="s-pillars">
                        <a data-id="37" href="#cognitive-substrate" class="nav-link" data-page="cognitive-substrate"><i data-id="38" data-lucide="brain" class="w-4 h-4"></i> Cognitive Substrate</a>
                        <a data-id="39" href="#multi-agent" class="nav-link" data-page="multi-agent"><i data-id="40" data-lucide="users" class="w-4 h-4"></i> Multi-Agent Intelligence</a>
                        <a data-id="41" href="#pal" class="nav-link" data-page="pal"><i data-id="42" data-lucide="radio" class="w-4 h-4"></i> Peripheral Abstraction</a>
                    </div>
                </div>
                <!-- Operations -->
                <div data-id="43" class="nav-section" data-section-id="s-ops">
                    <div data-id="44" class="nav-section-header" data-collapse="s-ops"><span data-id="45">🛡️ Operations</span><i data-id="46" data-lucide="chevron-down" class="w-3 h-3 transition-transform"></i></div>
                    <div data-id="47" class="nav-section-body" data-body="s-ops">
                        <a data-id="48" href="#safety" class="nav-link" data-page="safety"><i data-id="49" data-lucide="shield-check" class="w-4 h-4"></i> Safety Model</a>
                        <a data-id="50" href="#ops" class="nav-link" data-page="ops"><i data-id="51" data-lucide="activity" class="w-4 h-4"></i> Ops &amp; Observability</a>
                    </div>
                </div>
                <!-- Reference -->
                <div data-id="52" class="nav-section" data-section-id="s-ref">
                    <div data-id="53" class="nav-section-header" data-collapse="s-ref"><span data-id="54">🔧 Reference</span><i data-id="55" data-lucide="chevron-down" class="w-3 h-3 transition-transform"></i></div>
                    <div data-id="56" class="nav-section-body" data-body="s-ref">
                        <a data-id="57" href="#github-integration" class="nav-link" data-page="github-integration"><i data-id="58" data-lucide="github" class="w-4 h-4"></i> GitHub Integration</a>
                        <a data-id="59" href="#visual-overlay" class="nav-link" data-page="visual-overlay"><i data-id="60" data-lucide="layers" class="w-4 h-4"></i> Visual Overlay</a>
                        <a data-id="61" href="#cli-reference" class="nav-link" data-page="cli-reference"><i data-id="62" data-lucide="terminal-square" class="w-4 h-4"></i> CLI Reference</a>
                        <a data-id="63" href="#architecture" class="nav-link" data-page="architecture"><i data-id="64" data-lucide="cpu" class="w-4 h-4"></i> Architecture</a>
                        <a data-id="65" href="#configuration" class="nav-link" data-page="configuration"><i data-id="66" data-lucide="settings" class="w-4 h-4"></i> Configuration</a>
                    </div>
                </div>
                <!-- Quality -->
                <div data-id="67" class="nav-section" data-section-id="s-quality">
                    <div data-id="68" class="nav-section-header" data-collapse="s-quality"><span data-id="69">🧪 Quality</span><i data-id="70" data-lucide="chevron-down" class="w-3 h-3 transition-transform"></i></div>
                    <div data-id="71" class="nav-section-body" data-body="s-quality">
                        <a data-id="72" href="#testing" class="nav-link" data-page="testing"><i data-id="73" data-lucide="test-tubes" class="w-4 h-4"></i> Testing</a>
                        <a data-id="74" href="#workflows" class="nav-link" data-page="workflows"><i data-id="75" data-lucide="git-branch" class="w-4 h-4"></i> GitHub Actions</a>
                        <a data-id="76" href="#release" class="nav-link" data-page="release"><i data-id="77" data-lucide="package" class="w-4 h-4"></i> Release Process</a>
                    </div>
                </div>
                <!-- Community -->
                <div data-id="78" class="nav-section" data-section-id="s-community">
                    <div data-id="79" class="nav-section-header" data-collapse="s-community"><span data-id="80">🤝 Community</span><i data-id="81" data-lucide="chevron-down" class="w-3 h-3 transition-transform"></i></div>
                    <div data-id="82" class="nav-section-body" data-body="s-community">
                        <a data-id="83" href="#contributing" class="nav-link" data-page="contributing"><i data-id="84" data-lucide="git-pull-request" class="w-4 h-4"></i> Contributing</a>
                        <a data-id="85" href="#changelog" class="nav-link" data-page="changelog"><i data-id="86" data-lucide="scroll-text" class="w-4 h-4"></i> Changelog</a>
                    </div>
                </div>
            </nav>
        </div>
    </aside>

    <!-- MAIN -->
    <main data-id="87" id="main-content" class="md:ml-[270px] pt-[56px] min-h-screen">
        <div data-id="88" class="max-w-5xl mx-auto px-4 md:px-8 py-8">

<!-- ==================== HOME ==================== -->
<section id="home" class="page-section active" data-id="89">
    <div data-id="90" class="text-center mb-12 pt-8">
        <div data-id="91" class="inline-block mb-4 px-4 py-1 rounded-full bg-accent/10 border border-accent/20">
            <span data-id="92" class="text-accent text-xs font-semibold font-mono">Phase 40 Complete</span>
        </div>
        <h1 data-id="93" class="text-3xl md:text-5xl font-bold text-text mb-3 tracking-tight">Copilot Liku</h1>
        <p data-id="94" class="text-lg md:text-xl text-text-muted mb-2">Ambient Intelligence OS</p>
        <p data-id="95" class="text-sm text-text-dim max-w-2xl mx-auto mb-4">A terminal-first AI assistant that sees, remembers, and acts — with full ambient peripheral intelligence.</p>
        <div data-id="96" class="flex flex-wrap items-center justify-center gap-2 text-sm">
            <span data-id="97" class="version-badge">v0.0.16</span>
            <span data-id="98" class="px-3 py-1 rounded-full bg-success/10 text-success border border-success/20 text-xs font-semibold">Public Preview</span>
            <span data-id="99" class="text-text-dim text-xs">2026 · MIT License</span>
        </div>
    </div>

    <!-- Three Pillars Cards -->
    <h2 data-id="100" class="text-xl font-bold mb-4 flex items-center gap-2"><i data-id="101" data-lucide="layout-grid" class="w-5 h-5 text-accent"></i> Three Pillars</h2>
    <div data-id="102" class="grid md:grid-cols-3 gap-4 mb-10">
        <div data-id="103" class="card pillar-card" style="border-top-color:#58a6ff">
            <div data-id="104" class="flex items-center gap-2 mb-2"><i data-id="105" data-lucide="brain" class="w-5 h-5 text-accent"></i><h3 data-id="106" class="font-bold text-text text-sm">Cognitive Substrate</h3></div>
            <p data-id="107" class="text-xs text-text-muted">SystemContextManager with atomic persistence, TF-IDF relevance, selective injection. Default cognitive fragment: 262 BPE (byte-identical invariant).</p>
        </div>
        <div data-id="108" class="card pillar-card" style="border-top-color:#3fb950">
            <div data-id="109" class="flex items-center gap-2 mb-2"><i data-id="110" data-lucide="users" class="w-5 h-5 text-success"></i><h3 data-id="111" class="font-bold text-text text-sm">Multi-Agent Intelligence</h3></div>
            <p data-id="112" class="text-xs text-text-muted">PeripheralMonitor → event → alert → notification → task pipeline. Fairness-weighted rebalancing with step-back-one-rung de-escalation.</p>
        </div>
        <div data-id="113" class="card pillar-card" style="border-top-color:#bc8cff">
            <div data-id="114" class="flex items-center gap-2 mb-2"><i data-id="115" data-lucide="radio" class="w-5 h-5 text-purple"></i><h3 data-id="116" class="font-bold text-text text-sm">Peripheral Abstraction Layer</h3></div>
            <p data-id="117" class="text-xs text-text-muted">Mock + MQTT + Serial + BLE + Zigbee + ROS2 + Matter + Thread/Z-Wave/KNX/USB-HID via shared mesh-driver-factory. Full cross-host coordination.</p>
        </div>
    </div>

    <!-- Quick Stats -->
    <div data-id="118" class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-10">
        <div data-id="119" class="card stat-card"><div data-id="120" class="stat-num">40</div><div data-id="121" class="stat-label">Phases Complete</div></div>
        <div data-id="122" class="card stat-card"><div data-id="123" class="stat-num">262</div><div data-id="124" class="stat-label">BPE Cognitive Fragment</div></div>
        <div data-id="125" class="card stat-card"><div data-id="126" class="stat-num">339+</div><div data-id="127" class="stat-label">Test Assertions</div></div>
        <div data-id="128" class="card stat-card"><div data-id="129" class="stat-num">12+</div><div data-id="130" class="stat-label">Peripheral Protocols</div></div>
    </div>

    <!-- Two Modes -->
    <h2 data-id="131" class="text-xl font-bold mb-4 flex items-center gap-2"><i data-id="132" data-lucide="columns-2" class="w-5 h-5 text-accent"></i> Two Operating Modes</h2>
    <div data-id="133" class="overflow-x-auto mb-10">
        <table data-id="134" class="doc-table">
            <thead data-id="135"><tr data-id="136"><th data-id="137">Feature</th><th data-id="138">Headless (<code data-id="139" class="text-accent">liku chat</code>)</th><th data-id="140">Visual (<code data-id="141" class="text-accent">liku start</code>)</th></tr></thead>
            <tbody data-id="142">
                <tr data-id="143"><td data-id="144" class="font-medium text-text">AI Chat</td><td data-id="145" class="text-success">✅</td><td data-id="146" class="text-success">✅</td></tr>
                <tr data-id="147"><td data-id="148" class="font-medium text-text">All 20 CLI Commands</td><td data-id="149" class="text-success">✅</td><td data-id="150" class="text-success">✅</td></tr>
                <tr data-id="151"><td data-id="152" class="font-medium text-text">Cognitive Layer</td><td data-id="153" class="text-success">✅</td><td data-id="154" class="text-success">✅</td></tr>
                <tr data-id="155"><td data-id="156" class="font-medium text-text">PAL + Peripherals</td><td data-id="157" class="text-success">✅</td><td data-id="158" class="text-success">✅</td></tr>
                <tr data-id="159"><td data-id="160" class="font-medium text-text">Multi-Agent Pipeline</td><td data-id="161" class="text-success">✅</td><td data-id="162" class="text-success">✅</td></tr>
                <tr data-id="163"><td data-id="164" class="font-medium text-text">Transparent Overlay</td><td data-id="165" class="text-danger">✗</td><td data-id="166" class="text-success">✅</td></tr>
                <tr data-id="167"><td data-id="168" class="font-medium text-text">Dot Grid Targeting</td><td data-id="169" class="text-danger">✗</td><td data-id="170" class="text-success">✅</td></tr>
                <tr data-id="171"><td data-id="172" class="font-medium text-text">Inspect Mode</td><td data-id="173" class="text-danger">✗</td><td data-id="174" class="text-success">✅</td></tr>
                <tr data-id="175"><td data-id="176" class="font-medium text-text">Electron Slash Cmds</td><td data-id="177" class="text-danger">✗</td><td data-id="178" class="text-success">✅</td></tr>
            </tbody>
        </table>
    </div>

    <!-- Perf Targets -->
    <h2 data-id="179" class="text-xl font-bold mb-4 flex items-center gap-2"><i data-id="180" data-lucide="gauge" class="w-5 h-5 text-accent"></i> Performance Targets</h2>
    <div data-id="181" class="overflow-x-auto mb-10">
        <table data-id="182" class="doc-table">
            <thead data-id="183"><tr data-id="184"><th data-id="185">Metric</th><th data-id="186">Target</th><th data-id="187">Notes</th></tr></thead>
            <tbody data-id="188">
                <tr data-id="189"><td data-id="190" class="font-medium text-text">Memory</td><td data-id="191" class="font-mono text-accent">&lt; 300 MB</td><td data-id="192" class="text-text-muted">Electron + overlay + native host</td></tr>
                <tr data-id="193"><td data-id="194" class="font-medium text-text">CPU (idle)</td><td data-id="195" class="font-mono text-accent">&lt; 0.5%</td><td data-id="196" class="text-text-muted">No polling loops when passive</td></tr>
                <tr data-id="197"><td data-id="198" class="font-medium text-text">CPU (selection)</td><td data-id="199" class="font-mono text-accent">&lt; 2%</td><td data-id="200" class="text-text-muted">Overlay in selection mode</td></tr>
                <tr data-id="201"><td data-id="202" class="font-medium text-text">Startup</td><td data-id="203" class="font-mono text-accent">&lt; 3 s</td><td data-id="204" class="text-text-muted">Cold start to interactive</td></tr>
                <tr data-id="205"><td data-id="206" class="font-medium text-text">Tarball Size</td><td data-id="207" class="font-mono text-accent">~196 KB</td><td data-id="208" class="text-text-muted">npm pack output</td></tr>
            </tbody>
        </table>
    </div>

    <!-- Repo Layout -->
    <h2 data-id="209" class="text-xl font-bold mb-4 flex items-center gap-2"><i data-id="210" data-lucide="folder-tree" class="w-5 h-5 text-accent"></i> Repository Layout</h2>
    <div data-id="211" class="card mb-10">
        <div data-id="212" class="file-tree"><span data-id="213" class="dir">copilot-Liku-cli/</span>
├── <span data-id="214" class="file">liku.js</span>                    <span data-id="215" class="cm">← root stub (225B redirect shim)</span>
├── <span data-id="216" class="file">copilot-Liku-cli.sln</span>       <span data-id="217" class="cm">← VS solution for .NET projects</span>
├── <span data-id="218" class="file">package.json</span>
├── <span data-id="219" class="dir">src/</span>
│   ├── <span data-id="220" class="dir">cli/</span>
│   │   └── <span data-id="221" class="file">liku.js</span>             <span data-id="222" class="cm">← real CLI binary entry</span>
│   ├── <span data-id="223" class="dir">main/</span>
│   │   └── <span data-id="224" class="dir">ai-service/</span>         <span data-id="225" class="cm">← cognitive layer modules</span>
│   ├── <span data-id="226" class="dir">shared/</span>                  <span data-id="227" class="cm">← shared utilities</span>
│   ├── <span data-id="228" class="dir">renderer/</span>                <span data-id="229" class="cm">← overlay + chat renderers</span>
│   ├── <span data-id="230" class="dir">assets/</span>
│   └── <span data-id="231" class="dir">native/</span>
│       ├── <span data-id="232" class="dir">windows-uia/</span>         <span data-id="233" class="cm">← legacy PowerShell UIA host</span>
│       └── <span data-id="234" class="dir">windows-uia-dotnet/</span>  <span data-id="235" class="cm">← current .NET 9 UIA host</span>
├── <span data-id="236" class="dir">scripts/</span>                     <span data-id="237" class="cm">← 40+ test &amp; build scripts</span>
├── <span data-id="238" class="dir">docs/</span>
├── <span data-id="239" class="dir">.github/</span>
│   ├── <span data-id="240" class="dir">agents/</span>              <span data-id="241" class="cm">← 7 .agent.md definitions</span>
│   ├── <span data-id="242" class="dir">hooks/</span>               <span data-id="243" class="cm">← hook scripts + artifacts</span>
│   ├── <span data-id="244" class="dir">skills/</span>              <span data-id="245" class="cm">← recursive-long-context.skill.md</span>
│   ├── <span data-id="246" class="dir">workflows/</span>           <span data-id="247" class="cm">← 12+ CI/CD workflows</span>
│   └── <span data-id="248" class="file">agent_state.json</span>   <span data-id="249" class="cm">← persisted pipeline state (39KB)</span>
└── <span data-id="250" class="file">README.md</span></div>
    </div>
</section>

<!-- ==================== COGNITIVE SUBSTRATE ==================== -->
<section id="cognitive-substrate" class="page-section" data-id="251">
    <div data-id="252" class="sticky-header">
        <h1 data-id="253" class="section-title"><i data-id="254" data-lucide="brain" class="w-6 h-6 text-accent"></i> Cognitive Substrate</h1>
        <p data-id="255" class="section-subtitle">SystemContextManager — Atomic Persistence + Ambient Intelligence</p>
    </div>

    <div data-id="256" class="invariant-banner mb-8 flex items-start gap-3">
        <i data-id="257" data-lucide="alert-triangle" class="w-5 h-5 text-warn mt-0.5 shrink-0"></i>
        <div data-id="258">
            <h3 data-id="259" class="text-sm font-bold text-warn mb-1">262 BPE Invariant</h3>
            <p data-id="260" class="text-sm text-text-muted">The default cognitive fragment is exactly <strong data-id="261" class="text-text">262 BPE tokens</strong> (byte-identical). This invariant must not drift. All changes to system prompt injection must verify this count before commit.</p>
        </div>
    </div>

    <h2 data-id="262" class="text-lg font-bold mb-4 text-text">SystemContextManager Components</h2>
    <div data-id="263" class="grid grid-cols-2 md:grid-cols-4 gap-3 mb-8">
        <div data-id="264" class="card text-center !p-3"><div data-id="265" class="text-accent text-xs font-bold mb-1">Atomic Persistence</div><p data-id="266" class="text-[11px] text-text-dim">Crash-safe state writes with rollback</p></div>
        <div data-id="267" class="card text-center !p-3"><div data-id="268" class="text-accent text-xs font-bold mb-1">Provenance Tracking</div><p data-id="269" class="text-[11px] text-text-dim">Origin metadata for every context note</p></div>
        <div data-id="270" class="card text-center !p-3"><div data-id="271" class="text-accent text-xs font-bold mb-1">Selective Injection</div><p data-id="272" class="text-[11px] text-text-dim">Token-budgeted prompt augmentation</p></div>
        <div data-id="273" class="card text-center !p-3"><div data-id="274" class="text-accent text-xs font-bold mb-1">TF-IDF Relevance</div><p data-id="275" class="text-[11px] text-text-dim">Combined keyword + cosine scoring ×5</p></div>
        <div data-id="276" class="card text-center !p-3"><div data-id="277" class="text-accent text-xs font-bold mb-1">Live Guard Grounding</div><p data-id="278" class="text-[11px] text-text-dim">Real-time safety boundary enforcement</p></div>
        <div data-id="279" class="card text-center !p-3"><div data-id="280" class="text-accent text-xs font-bold mb-1">Pending Queue</div><p data-id="281" class="text-[11px] text-text-dim">Deferred operations with retry</p></div>
        <div data-id="282" class="card text-center !p-3"><div data-id="283" class="text-accent text-xs font-bold mb-1">Reflection Engine</div><p data-id="284" class="text-[11px] text-text-dim">RLVR self-improvement loop (MAX=2)</p></div>
        <div data-id="285" class="card text-center !p-3"><div data-id="286" class="text-accent text-xs font-bold mb-1">Evidence Hygiene</div><p data-id="287" class="text-[11px] text-text-dim">Stale context pruning + validation</p></div>
    </div>

    <h2 data-id="288" class="text-lg font-bold mb-3 text-text">Memory Store (A-MEM)</h2>
    <div data-id="289" class="card mb-6">
        <ul data-id="290" class="text-sm text-text-muted space-y-1.5">
            <li data-id="291" class="flex items-start gap-2"><i data-id="292" data-lucide="database" class="w-4 h-4 text-accent mt-0.5 shrink-0"></i> CRUD for structured notes with Zettelkasten-style linking</li>
            <li data-id="293" class="flex items-start gap-2"><i data-id="294" data-lucide="calculator" class="w-4 h-4 text-accent mt-0.5 shrink-0"></i> Token-budgeted context injection (BPE counting via js-tiktoken ^1.0.21, cl100k_base)</li>
            <li data-id="295" class="flex items-start gap-2"><i data-id="296" data-lucide="trash-2" class="w-4 h-4 text-accent mt-0.5 shrink-0"></i> LRU pruning at MAX_NOTES = 500</li>
            <li data-id="297" class="flex items-start gap-2"><i data-id="298" data-lucide="sparkles" class="w-4 h-4 text-accent mt-0.5 shrink-0"></i> AWM: successful 3+ step sequences auto-extracted as skills</li>
        </ul>
    </div>

    <h2 data-id="299" class="text-lg font-bold mb-3 text-text">Skill Router (TF-IDF)</h2>
    <div data-id="300" class="card mb-6">
        <ul data-id="301" class="text-sm text-text-muted space-y-1.5">
            <li data-id="302">Combined keyword + TF-IDF scoring (cosine similarity scaled ×5)</li>
            <li data-id="303">Budget: 1500 tokens/skill, max 3 skills/call</li>
            <li data-id="304">Word-boundary regex (not substring match)</li>
            <li data-id="305">Staleness pruning via <code data-id="306" class="text-accent">fs.existsSync</code> at index load</li>
        </ul>
    </div>

    <h2 data-id="307" class="text-lg font-bold mb-3 text-text">Dynamic Tool Generation</h2>
    <div data-id="308" class="card mb-6">
        <div data-id="309" class="flex flex-wrap items-center justify-center gap-2 p-3 mb-3">
            <div data-id="310" class="diagram-box border-accent/50 text-xs">proposeTool()</div>
            <div data-id="311" class="diagram-arrow">→</div>
            <div data-id="312" class="diagram-box border-warn/50 text-xs">~/.liku/tools/proposed/</div>
            <div data-id="313" class="diagram-arrow">→</div>
            <div data-id="314" class="diagram-box border-success/50 text-xs">approveTool()</div>
            <div data-id="315" class="diagram-arrow">→</div>
            <div data-id="316" class="diagram-box border-purple/50 text-xs">sandbox-worker.js</div>
        </div>
        <p data-id="317" class="text-xs text-text-dim text-center">Sandbox: child_process.fork(), 5.5s SIGKILL, 16 banned patterns, stripped env (NODE_ENV: 'sandbox' + PATH only)</p>
    </div>

    <h2 data-id="318" class="text-lg font-bold mb-3 text-text">Telemetry &amp; RLVR</h2>
    <div data-id="319" class="card mb-8">
        <p data-id="320" class="text-sm text-text-muted">JSONL telemetry log with 10MB rotation. MAX_REFLECTION_ITERATIONS = 2. Session failure decay -1 per success. Cross-model reflection via <code data-id="321" class="text-accent">/rmodel</code>.</p>
    </div>

    <!-- Phase 0-14 Accordion -->
    <h2 data-id="322" class="text-lg font-bold mb-4 text-text">Phase 0–14 Progression</h2>
    <div data-id="323" class="space-y-1 mb-8" id="phase-accordion">
        <div data-id="324" class="accordion-item"><div data-id="325" class="accordion-header open" data-acc="cph0"><span data-id="326" class="text-sm"><span data-id="327" class="font-mono text-accent mr-2">Phase 0</span> ~/.liku/ home directory + migration</span><i data-id="328" data-lucide="chevron-down" class="w-4 h-4 text-text-dim"></i></div><div data-id="329" class="accordion-body open" data-acc-body="cph0"><p data-id="330" class="text-sm text-text-muted">Establishes the ~/.liku/ home directory structure with automatic migration from legacy paths.</p></div></div>
        <div data-id="331" class="accordion-item"><div data-id="332" class="accordion-header open" data-acc="cph1"><span data-id="333" class="text-sm"><span data-id="334" class="font-mono text-accent mr-2">Phase 1</span> A-MEM (Agentic Memory)</span><i data-id="335" data-lucide="chevron-down" class="w-4 h-4 text-text-dim"></i></div><div data-id="336" class="accordion-body open" data-acc-body="cph1"><p data-id="337" class="text-sm text-text-muted">CRUD + Zettelkasten-style linking + token-budgeted context injection into prompts.</p></div></div>
        <div data-id="338" class="accordion-item"><div data-id="339" class="accordion-header open" data-acc="cph2"><span data-id="340" class="text-sm"><span data-id="341" class="font-mono text-accent mr-2">Phase 2</span> RLVR Telemetry</span><i data-id="342" data-lucide="chevron-down" class="w-4 h-4 text-text-dim"></i></div><div data-id="343" class="accordion-body open" data-acc-body="cph2"><p data-id="344" class="text-sm text-text-muted">Structured telemetry writer + reflection trigger + phase-aware temperature adjustment.</p></div></div>
        <div data-id="345" class="accordion-item"><div data-id="346" class="accordion-header" data-acc="cph3"><span data-id="347" class="text-sm"><span data-id="348" class="font-mono text-accent mr-2">Phase 3</span> Dynamic Tool Generation — VM sandbox + approval gate + PreToolUse hook</span><i data-id="349" data-lucide="chevron-right" class="w-4 h-4 text-text-dim"></i></div><div data-id="350" class="accordion-body" data-acc-body="cph3"><p data-id="351" class="text-sm text-text-muted">Tools proposed by AI → quarantined → user approved → executed in sandbox.</p></div></div>
        <div data-id="352" class="accordion-item"><div data-id="353" class="accordion-header" data-acc="cph4"><span data-id="354" class="text-sm"><span data-id="355" class="font-mono text-accent mr-2">Phase 4</span> Semantic Skill Router — keyword scoring + 1500-token budget + max 3 skills</span><i data-id="356" data-lucide="chevron-right" class="w-4 h-4 text-text-dim"></i></div><div data-id="357" class="accordion-body" data-acc-body="cph4"><p data-id="358" class="text-sm text-text-muted">TF-IDF combined scoring to select relevant skills dynamically.</p></div></div>
        <div data-id="359" class="accordion-item"><div data-id="360" class="accordion-header" data-acc="cph5"><span data-id="361" class="text-sm"><span data-id="362" class="font-mono text-accent mr-2">Phase 5</span> Deeper Integration — cognitive system prompt + /memory /skills /tools commands</span><i data-id="363" data-lucide="chevron-right" class="w-4 h-4 text-text-dim"></i></div><div data-id="364" class="accordion-body" data-acc-body="cph5"><p data-id="365" class="text-sm text-text-muted">Full integration of memory, skills, and tools into the chat system prompt.</p></div></div>
        <div data-id="366" class="accordion-item"><div data-id="367" class="accordion-header" data-acc="cph6"><span data-id="368" class="text-sm"><span data-id="369" class="font-mono text-accent mr-2">Phase 6</span> Safety Hardening — bounded reflection (MAX=2) + LRU pruning + log rotation</span><i data-id="370" data-lucide="chevron-right" class="w-4 h-4 text-text-dim"></i></div><div data-id="371" class="accordion-body" data-acc-body="cph6"><p data-id="372" class="text-sm text-text-muted">Caps reflection loops, adds memory pruning, and telemetry log rotation.</p></div></div>
        <div data-id="373" class="accordion-item"><div data-id="374" class="accordion-header" data-acc="cph7"><span data-id="375" class="text-sm"><span data-id="376" class="font-mono text-accent mr-2">Phase 7</span> AWM + PostToolUse hook + unapproved tool filtering + CLI subcommands</span><i data-id="377" data-lucide="chevron-right" class="w-4 h-4 text-text-dim"></i></div><div data-id="378" class="accordion-body" data-acc-body="cph7"><p data-id="379" class="text-sm text-text-muted">Auto-extracted workflow memories and post-execution audit hooks.</p></div></div>
        <div data-id="380" class="accordion-item"><div data-id="381" class="accordion-header" data-acc="cph8"><span data-id="382" class="text-sm"><span data-id="383" class="font-mono text-accent mr-2">Phase 8</span> Audit-driven fixes — telemetry schema + staleness pruning + word-boundary scoring</span><i data-id="384" data-lucide="chevron-right" class="w-4 h-4 text-text-dim"></i></div><div data-id="385" class="accordion-body" data-acc-body="cph8"><p data-id="386" class="text-sm text-text-muted">Quality fixes from telemetry audit findings.</p></div></div>
        <div data-id="387" class="accordion-item"><div data-id="388" class="accordion-header" data-acc="cph9"><span data-id="389" class="text-sm"><span data-id="390" class="font-mono text-accent mr-2">Phase 9</span> BPE token counting + quarantine pipeline + sandbox fork isolation</span><i data-id="391" data-lucide="chevron-right" class="w-4 h-4 text-text-dim"></i></div><div data-id="392" class="accordion-body" data-acc-body="cph9"><p data-id="393" class="text-sm text-text-muted">Accurate BPE counting via js-tiktoken and isolated fork sandbox for tools.</p></div></div>
        <div data-id="394" class="accordion-item"><div data-id="395" class="accordion-header" data-acc="cph10"><span data-id="396" class="text-sm"><span data-id="397" class="font-mono text-accent mr-2">Phase 10</span> E2E dynamic tool smoke test (propose→quarantine→approve→execute→telemetry)</span><i data-id="398" data-lucide="chevron-right" class="w-4 h-4 text-text-dim"></i></div><div data-id="399" class="accordion-body" data-acc-body="cph10"><p data-id="400" class="text-sm text-text-muted">Full end-to-end verification of the dynamic tool lifecycle.</p></div></div>
        <div data-id="401" class="accordion-item"><div data-id="402" class="accordion-header" data-acc="cph11"><span data-id="403" class="text-sm"><span data-id="404" class="font-mono text-accent mr-2">Phase 11</span> TF-IDF skill routing (combined keyword + cosine similarity ×5)</span><i data-id="405" data-lucide="chevron-right" class="w-4 h-4 text-text-dim"></i></div><div data-id="406" class="accordion-body" data-acc-body="cph11"><p data-id="407" class="text-sm text-text-muted">Advanced skill scoring combining keyword matches with TF-IDF cosine similarity.</p></div></div>
        <div data-id="408" class="accordion-item"><div data-id="409" class="accordion-header" data-acc="cph12"><span data-id="410" class="text-sm"><span data-id="411" class="font-mono text-accent mr-2">Phase 12</span> Session persistence — saveSessionNote() on chat exit</span><i data-id="412" data-lucide="chevron-right" class="w-4 h-4 text-text-dim"></i></div><div data-id="413" class="accordion-body" data-acc-body="cph12"><p data-id="414" class="text-sm text-text-muted">Automatically saves session context as a memory note on exit.</p></div></div>
        <div data-id="415" class="accordion-item"><div data-id="416" class="accordion-header" data-acc="cph13"><span data-id="417" class="text-sm"><span data-id="418" class="font-mono text-accent mr-2">Phase 13</span> Cross-model reflection — reflectionModelOverride + /rmodel</span><i data-id="419" data-lucide="chevron-right" class="w-4 h-4 text-text-dim"></i></div><div data-id="420" class="accordion-body" data-acc-body="cph13"><p data-id="421" class="text-sm text-text-muted">Allows using a different model for reflection analysis.</p></div></div>
        <div data-id="422" class="accordion-item"><div data-id="423" class="accordion-header" data-acc="cph14"><span data-id="424" class="text-sm"><span data-id="425" class="font-mono text-accent mr-2">Phase 14</span> Analytics CLI — liku analytics [--days N] [--raw] [--json]</span><i data-id="426" data-lucide="chevron-right" class="w-4 h-4 text-text-dim"></i></div><div data-id="427" class="accordion-body" data-acc-body="cph14"><p data-id="428" class="text-sm text-text-muted">CLI analytics dashboard with configurable time range and output formats.</p></div></div>
    </div>
</section>

<!-- ==================== MULTI-AGENT ==================== -->
<section id="multi-agent" class="page-section" data-id="429">
    <div data-id="430" class="sticky-header">
        <h1 data-id="431" class="section-title"><i data-id="432" data-lucide="users" class="w-6 h-6 text-accent"></i> Multi-Agent Intelligence</h1>
        <p data-id="433" class="section-subtitle">PeripheralMonitor Pipeline · Anomaly Ladder · Fairness Rebalancer</p>
    </div>

    <h2 data-id="434" class="text-lg font-bold mb-4 text-text">Pipeline Flow</h2>
    <div data-id="435" class="card mb-8">
        <div data-id="436" class="flex flex-wrap items-center justify-center gap-2 p-4 overflow-x-auto">
            <div data-id="437" class="pipeline-step border-accent/50">PeripheralMonitor</div>
            <div data-id="438" class="diagram-arrow">→</div>
            <div data-id="439" class="pipeline-step border-success/50">Alert Engine</div>
            <div data-id="440" class="diagram-arrow">→</div>
            <div data-id="441" class="pipeline-step border-warn/50">Severity Triage</div>
            <div data-id="442" class="diagram-arrow">→</div>
            <div data-id="443" class="pipeline-step border-purple/50">Notification</div>
            <div data-id="444" class="diagram-arrow">→</div>
            <div data-id="445" class="pipeline-step border-danger/50">Task Executor</div>
            <div data-id="446" class="diagram-arrow">→</div>
            <div data-id="447" class="pipeline-step border-success/50">Self-Heal Tick</div>
        </div>
    </div>

    <!-- Severity Tiers -->
    <h2 data-id="448" class="text-lg font-bold mb-3 text-text">Severity Tiers</h2>
    <div data-id="449" class="overflow-x-auto mb-8">
        <table data-id="450" class="doc-table">
            <thead data-id="451"><tr data-id="452"><th data-id="453">Tier</th><th data-id="454">Severity</th><th data-id="455">Description</th><th data-id="456">Action</th></tr></thead>
            <tbody data-id="457">
                <tr data-id="458"><td data-id="459"><span data-id="460" class="px-2 py-0.5 rounded text-xs font-bold severity-0">0</span></td><td data-id="461" class="text-text">Info</td><td data-id="462" class="text-text-muted">Normal operating state</td><td data-id="463" class="text-text-muted">Log only</td></tr>
                <tr data-id="464"><td data-id="465"><span data-id="466" class="px-2 py-0.5 rounded text-xs font-bold severity-1">1</span></td><td data-id="467" class="text-text">Warning</td><td data-id="468" class="text-text-muted">Deviation detected</td><td data-id="469" class="text-text-muted">Alert generated</td></tr>
                <tr data-id="470"><td data-id="471"><span data-id="472" class="px-2 py-0.5 rounded text-xs font-bold severity-2">2</span></td><td data-id="473" class="text-text">High</td><td data-id="474" class="text-text-muted">Anomaly confirmed</td><td data-id="475" class="text-text-muted">Notification sent</td></tr>
                <tr data-id="476"><td data-id="477"><span data-id="478" class="px-2 py-0.5 rounded text-xs font-bold severity-3">3</span></td><td data-id="479" class="text-text">Critical</td><td data-id="480" class="text-text-muted">Action required</td><td data-id="481" class="text-text-muted">Task queued</td></tr>
                <tr data-id="482"><td data-id="483"><span data-id="484" class="px-2 py-0.5 rounded text-xs font-bold severity-4">4</span></td><td data-id="485" class="text-text">Emergency</td><td data-id="486" class="text-text-muted">Immediate intervention</td><td data-id="487" class="text-text-muted">Step-back triggered</td></tr>
            </tbody>
        </table>
    </div>

    <!-- Step-Back De-escalation -->
    <h2 data-id="488" class="text-lg font-bold mb-3 text-text">Step-Back-One-Rung De-escalation</h2>
    <div data-id="489" class="card mb-8">
        <div data-id="490" class="flex items-start gap-3">
            <i data-id="491" data-lucide="arrow-down-circle" class="w-5 h-5 text-success mt-0.5 shrink-0"></i>
            <p data-id="492" class="text-sm text-text-muted">When a recovery action overshoots, the system steps back exactly <strong data-id="493" class="text-text">one severity level</strong> (not to zero), applies a cooldown period, then re-evaluates. This prevents oscillation between aggressive intervention and passive monitoring.</p>
        </div>
    </div>

    <!-- Fairness Rebalancer -->
    <h2 data-id="494" class="text-lg font-bold mb-3 text-text">Fairness-Weighted Rebalancer</h2>
    <div data-id="495" class="grid md:grid-cols-3 gap-4 mb-8">
        <div data-id="496" class="card text-center"><div data-id="497" class="text-accent text-xs font-bold mb-2">Task Load</div><p data-id="498" class="text-[11px] text-text-dim">Current queue depth per agent role</p></div>
        <div data-id="499" class="card text-center"><div data-id="500" class="text-success text-xs font-bold mb-2">Weight Matrix</div><p data-id="501" class="text-[11px] text-text-dim">Historical success rates + hysteresis</p></div>
        <div data-id="502" class="card text-center"><div data-id="503" class="text-purple text-xs font-bold mb-2">Balanced Output</div><p data-id="504" class="text-[11px] text-text-dim">Adjusted assignment distribution</p></div>
    </div>

    <!-- Self-Heal -->
    <h2 data-id="505" class="text-lg font-bold mb-3 text-text">Self-Heal Tick + Observability</h2>
    <div data-id="506" class="code-block mb-8"><button data-id="507" class="copy-btn"><i data-id="508" data-lucide="copy" class="w-3 h-3"></i> Copy</button><span data-id="509" class="cm">// Self-heal tick observability</span>
<span data-id="510" class="kw">const</span> status = selfHeal.<span data-id="511" class="fn">getLastRun</span>();
<span data-id="512" class="cm">// Returns: { lastTick, duration, stepsRun, stepTimings[], errors[], healed }</span>

<span data-id="513" class="cm">// Per-step timings logged to:</span>
<span data-id="514" class="cm">// .github/agent_state.json (39KB persisted pipeline state)</span>
<span data-id="515" class="cm">// self-heal-status.json (latest tick summary)</span></div>

    <!-- 7 Agent Roles -->
    <h2 data-id="516" class="text-lg font-bold mb-4 text-text">7 Agent Roles</h2>
    <div data-id="517" class="grid md:grid-cols-2 gap-3 mb-8">
        <div data-id="518" class="agent-card"><div data-id="519" class="text-xl mb-1">🧭</div><h3 data-id="520" class="text-sm font-bold text-text">Supervisor</h3><p data-id="521" class="text-xs text-text-muted mt-1">Task decomposition + orchestration</p><p data-id="522" class="text-[10px] text-text-dim mt-1 font-mono">recursive-supervisor.agent.md (4240B)</p></div>
        <div data-id="523" class="agent-card"><div data-id="524" class="text-xl mb-1">🔬</div><h3 data-id="525" class="text-sm font-bold text-text">Researcher</h3><p data-id="526" class="text-xs text-text-muted mt-1">Workspace context + web retrieval</p><p data-id="527" class="text-[10px] text-text-dim mt-1 font-mono">recursive-researcher.agent.md (3931B)</p></div>
        <div data-id="528" class="agent-card"><div data-id="529" class="text-xl mb-1">🏗️</div><h3 data-id="530" class="text-sm font-bold text-text">Architect</h3><p data-id="531" class="text-xs text-text-muted mt-1">System design + structural decisions</p><p data-id="532" class="text-[10px] text-text-dim mt-1 font-mono">recursive-architect.agent.md (1525B)</p></div>
        <div data-id="533" class="agent-card"><div data-id="534" class="text-xl mb-1">🔨</div><h3 data-id="535" class="text-sm font-bold text-text">Builder</h3><p data-id="536" class="text-xs text-text-muted mt-1">Code implementation + file modifications</p><p data-id="537" class="text-[10px] text-text-dim mt-1 font-mono">recursive-builder.agent.md (3170B)</p></div>
        <div data-id="538" class="agent-card"><div data-id="539" class="text-xl mb-1">✅</div><h3 data-id="540" class="text-sm font-bold text-text">Verifier</h3><p data-id="541" class="text-xs text-text-muted mt-1">Phased validation + automated testing</p><p data-id="542" class="text-[10px] text-text-dim mt-1 font-mono">recursive-verifier.agent.md (3095B)</p></div>
        <div data-id="543" class="agent-card"><div data-id="544" class="text-xl mb-1">🩺</div><h3 data-id="545" class="text-sm font-bold text-text">Diagnostician</h3><p data-id="546" class="text-xs text-text-muted mt-1">Error diagnosis + failure analysis</p><p data-id="547" class="text-[10px] text-text-dim mt-1 font-mono">recursive-diagnostician.agent.md (1661B)</p></div>
        <div data-id="548" class="agent-card"><div data-id="549" class="text-xl mb-1">👁️</div><h3 data-id="550" class="text-sm font-bold text-text">Vision Operator</h3><p data-id="551" class="text-xs text-text-muted mt-1">Screenshot capture + visual grounding</p><p data-id="552" class="text-[10px] text-text-dim mt-1 font-mono">recursive-vision-operator.agent.md (1882B)</p></div>
    </div>

    <!-- Hook Enforcement -->
    <h2 data-id="553" class="text-lg font-bold mb-3 text-text">Hook Enforcement</h2>
    <div data-id="554" class="overflow-x-auto mb-8">
        <table data-id="555" class="doc-table">
            <thead data-id="556"><tr data-id="557"><th data-id="558">Script</th><th data-id="559">Size</th><th data-id="560">Trigger</th><th data-id="561">Purpose</th></tr></thead>
            <tbody data-id="562">
                <tr data-id="563"><td data-id="564" class="font-mono text-xs text-text">security-check.ps1</td><td data-id="565" class="font-mono text-xs text-text-dim">4731B</td><td data-id="566" class="text-text-muted text-sm">PreToolUse</td><td data-id="567" class="text-text-muted text-sm">Validate before any dynamic tool executes</td></tr>
                <tr data-id="568"><td data-id="569" class="font-mono text-xs text-text">subagent-quality-gate.ps1</td><td data-id="570" class="font-mono text-xs text-text-dim">6593B</td><td data-id="571" class="text-text-muted text-sm">SubagentStop</td><td data-id="572" class="text-text-muted text-sm">Enforce required report sections</td></tr>
                <tr data-id="573"><td data-id="574" class="font-mono text-xs text-text">audit-log.ps1</td><td data-id="575" class="font-mono text-xs text-text-dim">944B</td><td data-id="576" class="text-text-muted text-sm">PostToolUse</td><td data-id="577" class="text-text-muted text-sm">Audit logging (file + stdin input)</td></tr>
                <tr data-id="578"><td data-id="579" class="font-mono text-xs text-text">session-start.ps1</td><td data-id="580" class="font-mono text-xs text-text-dim">1053B</td><td data-id="581" class="text-text-muted text-sm">SessionStart</td><td data-id="582" class="text-text-muted text-sm">Initialize session state</td></tr>
                <tr data-id="583"><td data-id="584" class="font-mono text-xs text-text">session-end.ps1</td><td data-id="585" class="font-mono text-xs text-text-dim">498B</td><td data-id="586" class="text-text-muted text-sm">SessionEnd</td><td data-id="587" class="text-text-muted text-sm">Cleanup + AWM extraction</td></tr>
            </tbody>
        </table>
    </div>
    <div data-id="588" class="card mb-8">
        <p data-id="589" class="text-sm text-text-muted"><i data-id="590" data-lucide="file-text" class="w-4 h-4 text-accent inline mr-1"></i> <strong data-id="591" class="text-text">Long-context skill:</strong> <code data-id="592" class="text-accent">.github/skills/recursive-long-context.skill.md</code> (5054B) — manages context window when output exceeds limits.</p>
    </div>
</section>

<!-- ==================== PAL ==================== -->
<section id="pal" class="page-section" data-id="593">
    <div data-id="594" class="sticky-header">
        <h1 data-id="595" class="section-title"><i data-id="596" data-lucide="radio" class="w-6 h-6 text-purple"></i> Peripheral Abstraction Layer</h1>
        <p data-id="597" class="section-subtitle">Phase 40 Complete · 12+ Protocols · Cross-Host Coordination</p>
    </div>

    <h2 data-id="598" class="text-lg font-bold mb-3 text-text">Driver Matrix</h2>
    <div data-id="599" class="overflow-x-auto mb-8">
        <table data-id="600" class="doc-table">
            <thead data-id="601"><tr data-id="602"><th data-id="603">Protocol</th><th data-id="604">Status</th><th data-id="605">Phase</th><th data-id="606">Transport</th><th data-id="607">Notes</th></tr></thead>
            <tbody data-id="608">
                <tr data-id="609"><td data-id="610" class="font-medium text-text">Mock</td><td data-id="611" class="text-success text-sm">✅ Full</td><td data-id="612" class="font-mono text-xs text-accent">15</td><td data-id="613" class="text-text-muted text-sm">In-process</td><td data-id="614" class="text-text-muted text-sm">Testing and simulation</td></tr>
                <tr data-id="615"><td data-id="616" class="font-medium text-text">MQTT</td><td data-id="617" class="text-success text-sm">✅ Full</td><td data-id="618" class="font-mono text-xs text-accent">16</td><td data-id="619" class="text-text-muted text-sm">TCP/TLS</td><td data-id="620" class="text-text-muted text-sm">IoT standard, broker-based</td></tr>
                <tr data-id="621"><td data-id="622" class="font-medium text-text">Serial (UART)</td><td data-id="623" class="text-success text-sm">✅ Full</td><td data-id="624" class="font-mono text-xs text-accent">17</td><td data-id="625" class="text-text-muted text-sm">RS-232/USB</td><td data-id="626" class="text-text-muted text-sm">Legacy + industrial devices</td></tr>
                <tr data-id="627"><td data-id="628" class="font-medium text-text">BLE</td><td data-id="629" class="text-success text-sm">✅ Full</td><td data-id="630" class="font-mono text-xs text-accent">18</td><td data-id="631" class="text-text-muted text-sm">Bluetooth LE</td><td data-id="632" class="text-text-muted text-sm">Low-energy sensors</td></tr>
                <tr data-id="633"><td data-id="634" class="font-medium text-text">Zigbee</td><td data-id="635" class="text-success text-sm">✅ Full</td><td data-id="636" class="font-mono text-xs text-accent">20</td><td data-id="637" class="text-text-muted text-sm">802.15.4</td><td data-id="638" class="text-text-muted text-sm">Mesh sensor networks</td></tr>
                <tr data-id="639"><td data-id="640" class="font-medium text-text">ROS2</td><td data-id="641" class="text-success text-sm">✅ Full</td><td data-id="642" class="font-mono text-xs text-accent">22</td><td data-id="643" class="text-text-muted text-sm">DDS</td><td data-id="644" class="text-text-muted text-sm">Robotics integration</td></tr>
                <tr data-id="645"><td data-id="646" class="font-medium text-text">Matter</td><td data-id="647" class="text-success text-sm">✅ Full</td><td data-id="648" class="font-mono text-xs text-accent">35</td><td data-id="649" class="text-text-muted text-sm">IPv6 + Thread</td><td data-id="650" class="text-text-muted text-sm">Smart home standard</td></tr>
                <tr data-id="651"><td data-id="652" class="font-medium text-text">Thread</td><td data-id="653" class="text-success text-sm">✅ Full</td><td data-id="654" class="font-mono text-xs text-accent">37</td><td data-id="655" class="text-text-muted text-sm">802.15.4</td><td data-id="656" class="text-text-muted text-sm">Matter transport mesh</td></tr>
                <tr data-id="657"><td data-id="658" class="font-medium text-text">Z-Wave</td><td data-id="659" class="text-success text-sm">✅ Full</td><td data-id="660" class="font-mono text-xs text-accent">38</td><td data-id="661" class="text-text-muted text-sm">Sub-GHz RF</td><td data-id="662" class="text-text-muted text-sm">Home automation protocol</td></tr>
                <tr data-id="663"><td data-id="664" class="font-medium text-text">KNX</td><td data-id="665" class="text-success text-sm">✅ Full</td><td data-id="666" class="font-mono text-xs text-accent">39</td><td data-id="667" class="text-text-muted text-sm">IP/TP</td><td data-id="668" class="text-text-muted text-sm">Building automation</td></tr>
                <tr data-id="669"><td data-id="670" class="font-medium text-text">USB-HID</td><td data-id="671" class="text-success text-sm">✅ Full</td><td data-id="672" class="font-mono text-xs text-accent">39</td><td data-id="673" class="text-text-muted text-sm">USB</td><td data-id="674" class="text-text-muted text-sm">Human interface devices</td></tr>
                <tr data-id="675"><td data-id="676" class="font-medium text-text">Shared Mesh Driver</td><td data-id="677" class="text-success text-sm">✅ Full</td><td data-id="678" class="font-mono text-xs text-accent">37</td><td data-id="679" class="text-text-muted text-sm">All above</td><td data-id="680" class="text-text-muted text-sm">Unified driver abstraction</td></tr>
            </tbody>
        </table>
    </div>

    <!-- DCP Token -->
    <h2 data-id="681" class="text-lg font-bold mb-3 text-text">DCP Token Lifecycle</h2>
    <div data-id="682" class="card mb-4">
        <div data-id="683" class="flex flex-wrap items-center justify-center gap-2 p-3">
            <div data-id="684" class="diagram-box border-accent/50 text-xs">Pair Request</div><div data-id="685" class="diagram-arrow">→</div>
            <div data-id="686" class="diagram-box border-success/50 text-xs">DCP Token Issued</div><div data-id="687" class="diagram-arrow">→</div>
            <div data-id="688" class="diagram-box border-warn/50 text-xs">Active Lease</div><div data-id="689" class="diagram-arrow">→</div>
            <div data-id="690" class="diagram-box border-purple/50 text-xs">Refresh / Expire</div><div data-id="691" class="diagram-arrow">→</div>
            <div data-id="692" class="diagram-box border-danger/50 text-xs">Tombstone</div>
        </div>
    </div>
    <div data-id="693" class="code-block mb-8"><button data-id="694" class="copy-btn"><i data-id="695" data-lucide="copy" class="w-3 h-3"></i> Copy</button><span data-id="696" class="cm">// DCP Token Lifecycle</span>
<span data-id="697" class="kw">await</span> pal.<span data-id="698" class="fn">pair</span>({ protocol: <span data-id="699" class="str">'matter'</span>, deviceId: <span data-id="700" class="str">'light-01'</span> });
<span data-id="701" class="cm">// Returns: { dcpToken, lease: { start, expiry, renewAt } }</span>

<span data-id="702" class="cm">// Lease-aware health check</span>
<span data-id="703" class="kw">const</span> health = <span data-id="704" class="kw">await</span> pal.<span data-id="705" class="fn">checkHealth</span>(dcpToken);
<span data-id="706" class="cm">// Includes: flapping suppression, confirmed-schedule mirroring</span></div>

    <!-- Cross-Host -->
    <h2 data-id="707" class="text-lg font-bold mb-3 text-text">Cross-Host Coordination</h2>
    <div data-id="708" class="code-block mb-4"><button data-id="709" class="copy-btn"><i data-id="710" data-lucide="copy" class="w-3 h-3"></i> Copy</button><span data-id="711" class="cm">// Only active when LIKU_CLUSTER_DIR is set</span>
<span data-id="712" class="cm">// Single-machine behavior stays byte-compatible when unset</span>

<span data-id="713" class="cm">// Features:</span>
<span data-id="714" class="cm">// - Distributed leases (with shared state)</span>
<span data-id="715" class="cm">// - Confirmed-schedule mirroring + tombstones</span>
<span data-id="716" class="cm">// - Cluster anomaly aggregation</span>
<span data-id="717" class="cm">// - Durable lock history</span>
<span data-id="718" class="cm">// - Fleet snapshots</span>
<span data-id="719" class="cm">// - Long-horizon scheduling</span></div>
    <div data-id="720" class="card mb-8 border-success/20">
        <div data-id="721" class="flex items-start gap-3"><i data-id="722" data-lucide="shield-check" class="w-5 h-5 text-success mt-0.5 shrink-0"></i>
            <p data-id="723" class="text-sm text-text-muted"><strong data-id="724" class="text-text">Single-machine safety:</strong> When LIKU_CLUSTER_DIR is unset, all cluster coordination paths are bypassed. Single-machine behavior is byte-compatible and unchanged.</p>
        </div>
    </div>

    <!-- Phase 37-40 -->
    <h2 data-id="725" class="text-lg font-bold mb-4 text-text">Phase 37–40 Highlights</h2>
    <div data-id="726" class="ml-4 mb-8">
        <div data-id="727" class="timeline-entry"><h3 data-id="728" class="text-sm font-bold text-text mb-1">Phase 37</h3><p data-id="729" class="text-xs text-text-muted">Matter commissioning depth + Thread/Z-Wave/KNX/USB-HID via shared mesh-driver-factory + lease-aware health</p></div>
        <div data-id="730" class="timeline-entry"><h3 data-id="731" class="text-sm font-bold text-text mb-1">Phase 38</h3><p data-id="732" class="text-xs text-text-muted">Flapping suppression + fleet snapshots + long-horizon scheduling</p></div>
        <div data-id="733" class="timeline-entry"><h3 data-id="734" class="text-sm font-bold text-text mb-1">Phase 39</h3><p data-id="735" class="text-xs text-text-muted">Live-peripheral smoke harness (live-peripheral-smoke.js) + fleet degradation alerts</p></div>
        <div data-id="736" class="timeline-entry current"><h3 data-id="737" class="text-sm font-bold text-text mb-1">Phase 40</h3><p data-id="738" class="text-xs text-text-muted">Full pairing parity across all protocols + cross-host coordination GA</p></div>
    </div>

    <h2 data-id="739" class="text-lg font-bold mb-3 text-text">Live Peripheral Smoke</h2>
    <div data-id="740" class="code-block mb-8"><button data-id="741" class="copy-btn"><i data-id="742" data-lucide="copy" class="w-3 h-3"></i> Copy</button><span data-id="743" class="kw">npm</span> run smoke:live-peripherals
<span data-id="744" class="cm"># → scripts/live-peripheral-smoke.js (2171 bytes)</span>
<span data-id="745" class="cm"># Tests: mock device pair/unpair, event emission, anomaly inject, auto-heal</span></div>
</section>

<!-- ==================== SAFETY ==================== -->
<section id="safety" class="page-section" data-id="746">
    <div data-id="747" class="sticky-header">
        <h1 data-id="748" class="section-title"><i data-id="749" data-lucide="shield-check" class="w-6 h-6 text-accent"></i> Safety Model</h1>
        <p data-id="750" class="section-subtitle">Fail-Closed · All High-Risk Paths Require Explicit Human Confirmation</p>
    </div>

    <h2 data-id="751" class="text-lg font-bold mb-4 text-text">Non-Negotiable Constraints</h2>
    <div data-id="752" class="space-y-3 mb-8">
        <div data-id="753" class="constraint-card"><p data-id="754" class="text-sm text-text"><strong data-id="755" class="text-danger">1.</strong> All high-risk paths: proposal → explicit human confirmation</p></div>
        <div data-id="756" class="constraint-card"><p data-id="757" class="text-sm text-text"><strong data-id="758" class="text-danger">2.</strong> No new autonomous actuation paths</p></div>
        <div data-id="759" class="constraint-card"><p data-id="760" class="text-sm text-text"><strong data-id="761" class="text-danger">3.</strong> Everything feature-flagged (default OFF)</p></div>
        <div data-id="762" class="constraint-card"><p data-id="763" class="text-sm text-text"><strong data-id="764" class="text-danger">4.</strong> HIL (Human-in-the-Loop) fully isolated</p></div>
        <div data-id="765" class="constraint-card"><p data-id="766" class="text-sm text-text"><strong data-id="767" class="text-danger">5.</strong> Single-machine behavior byte-compatible when LIKU_CLUSTER_DIR unset</p></div>
        <div data-id="768" class="constraint-card"><p data-id="769" class="text-sm text-text"><strong data-id="770" class="text-danger">6.</strong> Default cognitive fragment must stay 262 BPE</p></div>
        <div data-id="771" class="constraint-card"><p data-id="772" class="text-sm text-text"><strong data-id="773" class="text-danger">7.</strong> Prefer simplest correct design reusing existing primitives</p></div>
    </div>

    <h2 data-id="774" class="text-lg font-bold mb-3 text-text">Action Classification</h2>
    <div data-id="775" class="overflow-x-auto mb-8">
        <table data-id="776" class="doc-table">
            <thead data-id="777"><tr data-id="778"><th data-id="779">Level</th><th data-id="780">Examples</th><th data-id="781">Verification</th></tr></thead>
            <tbody data-id="782">
                <tr data-id="783"><td data-id="784"><span data-id="785" class="px-2 py-0.5 rounded text-xs font-bold bg-success/15 text-success">Standard</span></td><td data-id="786" class="text-sm text-text-muted">Read file, search, list</td><td data-id="787" class="text-sm text-text-muted">Automatic</td></tr>
                <tr data-id="788"><td data-id="789"><span data-id="790" class="px-2 py-0.5 rounded text-xs font-bold bg-warn/15 text-warn">High-Risk</span></td><td data-id="791" class="text-sm text-text-muted">Write file, execute command</td><td data-id="792" class="text-sm text-text-muted">Focus verification + confirmation</td></tr>
                <tr data-id="793"><td data-id="794"><span data-id="795" class="px-2 py-0.5 rounded text-xs font-bold bg-danger/15 text-danger">Critical</span></td><td data-id="796" class="text-sm text-text-muted">Delete, system config, financial action</td><td data-id="797" class="text-sm text-text-muted">Double confirmation + audit log</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="798" class="text-lg font-bold mb-3 text-text">Focus Verification</h2>
    <div data-id="799" class="card mb-8">
        <p data-id="800" class="text-sm text-text-muted">After any window/focus change: verify active process before sending keys. Prevents keystroke injection into wrong windows.</p>
    </div>

    <h2 data-id="801" class="text-lg font-bold mb-3 text-text">TradingView Safety Boundary</h2>
    <div data-id="802" class="overflow-x-auto mb-8">
        <table data-id="803" class="doc-table">
            <thead data-id="804"><tr data-id="805"><th data-id="806">Action</th><th data-id="807">Status</th></tr></thead>
            <tbody data-id="808">
                <tr data-id="809"><td data-id="810" class="text-text">DOM order-entry</td><td data-id="811" class="text-danger font-bold">BLOCKED</td></tr>
                <tr data-id="812"><td data-id="813" class="text-text">Position management</td><td data-id="814" class="text-danger font-bold">BLOCKED</td></tr>
                <tr data-id="815"><td data-id="816" class="text-text">Chart observation</td><td data-id="817" class="text-success font-bold">ALLOWED</td></tr>
                <tr data-id="818"><td data-id="819" class="text-text">Pine Editor workflows</td><td data-id="820" class="text-success font-bold">ALLOWED</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="821" class="text-lg font-bold mb-3 text-text">Dynamic Tool Sandbox</h2>
    <div data-id="822" class="overflow-x-auto mb-8">
        <table data-id="823" class="doc-table">
            <thead data-id="824"><tr data-id="825"><th data-id="826">Constraint</th><th data-id="827">Value</th></tr></thead>
            <tbody data-id="828">
                <tr data-id="829"><td data-id="830" class="font-medium text-text">Execution</td><td data-id="831" class="text-text-muted text-sm">child_process.fork()</td></tr>
                <tr data-id="832"><td data-id="833" class="font-medium text-text">Timeout</td><td data-id="834" class="font-mono text-accent text-sm">5.5s SIGKILL</td></tr>
                <tr data-id="835"><td data-id="836" class="font-medium text-text">Patterns</td><td data-id="837" class="text-text-muted text-sm">16 banned patterns</td></tr>
                <tr data-id="838"><td data-id="839" class="font-medium text-text">Environment</td><td data-id="840" class="text-text-muted text-sm">Stripped (NODE_ENV: 'sandbox' + PATH only)</td></tr>
                <tr data-id="841"><td data-id="842" class="font-medium text-text">Approval</td><td data-id="843" class="text-text-muted text-sm">User must explicitly approve before execution</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="844" class="text-lg font-bold mb-3 text-text">Electron Security</h2>
    <div data-id="845" class="card mb-8">
        <ul data-id="846" class="text-sm text-text-muted space-y-1">
            <li data-id="847"><code data-id="848" class="text-accent">contextIsolation: true</code> — renderer cannot access Node APIs</li>
            <li data-id="849"><code data-id="850" class="text-accent">nodeIntegration: false</code> — disabled in all renderers</li>
            <li data-id="851"><code data-id="852" class="text-accent">CSP: default-src 'self'</code> — strict Content Security Policy</li>
            <li data-id="853">No remote content — all UI served from local files</li>
            <li data-id="854">No bundled secrets — API keys via env vars or runtime input only</li>
        </ul>
    </div>
</section>

<!-- ==================== OPS ==================== -->
<section id="ops" class="page-section" data-id="855">
    <div data-id="856" class="sticky-header">
        <h1 data-id="857" class="section-title"><i data-id="858" data-lucide="activity" class="w-6 h-6 text-accent"></i> Ops &amp; Observability</h1>
        <p data-id="859" class="section-subtitle">Self-Heal Tick · Telemetry · Analytics · Health Monitoring</p>
    </div>

    <h2 data-id="860" class="text-lg font-bold mb-3 text-text">Self-Heal Status</h2>
    <div data-id="861" class="code-block mb-8"><button data-id="862" class="copy-btn"><i data-id="863" data-lucide="copy" class="w-3 h-3"></i> Copy</button><span data-id="864" class="cm">// self-heal-status.json — updated after every tick</span>
{
  <span data-id="865" class="str">"lastTick"</span>: <span data-id="866" class="str">"2026-07-29T14:23:11.000Z"</span>,
  <span data-id="867" class="str">"duration"</span>: <span data-id="868" class="num">847</span>,           <span data-id="869" class="cm">// ms</span>
  <span data-id="870" class="str">"stepsRun"</span>: <span data-id="871" class="num">7</span>,
  <span data-id="872" class="str">"stepTimings"</span>: [<span data-id="873" class="num">112</span>, <span data-id="874" class="num">95</span>, <span data-id="875" class="num">203</span>, <span data-id="876" class="num">88</span>, <span data-id="877" class="num">91</span>, <span data-id="878" class="num">134</span>, <span data-id="879" class="num">124</span>],
  <span data-id="880" class="str">"errors"</span>: [],
  <span data-id="881" class="str">"healed"</span>: <span data-id="882" class="kw">true</span>
}</div>

    <h2 data-id="883" class="text-lg font-bold mb-3 text-text">Telemetry Schema</h2>
    <div data-id="884" class="code-block mb-8"><button data-id="885" class="copy-btn"><i data-id="886" data-lucide="copy" class="w-3 h-3"></i> Copy</button>{
  <span data-id="887" class="str">"task"</span>: <span data-id="888" class="str">"string"</span>,
  <span data-id="889" class="str">"phase"</span>: <span data-id="890" class="str">"planning | execution | verification"</span>,
  <span data-id="891" class="str">"outcome"</span>: <span data-id="892" class="str">"success | failure"</span>,
  <span data-id="893" class="str">"timestamp"</span>: <span data-id="894" class="str">"ISO 8601"</span>,
  <span data-id="895" class="str">"stepTimings"</span>: [],
  <span data-id="896" class="str">"peripheralId"</span>: <span data-id="897" class="str">"optional"</span>
}
<span data-id="898" class="cm">// Log rotation at 10MB, naming: .rotated-{timestamp}</span></div>

    <h2 data-id="899" class="text-lg font-bold mb-3 text-text">Analytics CLI</h2>
    <div data-id="900" class="code-block mb-8"><button data-id="901" class="copy-btn"><i data-id="902" data-lucide="copy" class="w-3 h-3"></i> Copy</button><span data-id="903" class="kw">liku</span> analytics                  <span data-id="904" class="cm"># All-time summary</span>
<span data-id="905" class="kw">liku</span> analytics <span data-id="906" class="flag">--days</span> <span data-id="907" class="num">7</span>         <span data-id="908" class="cm"># Last 7 days</span>
<span data-id="909" class="kw">liku</span> analytics <span data-id="910" class="flag">--raw</span>            <span data-id="911" class="cm"># Raw JSONL</span>
<span data-id="912" class="kw">liku</span> analytics <span data-id="913" class="flag">--json</span>           <span data-id="914" class="cm"># JSON summary</span></div>

    <h2 data-id="915" class="text-lg font-bold mb-3 text-text">Key Config Knobs</h2>
    <div data-id="916" class="overflow-x-auto mb-8">
        <table data-id="917" class="doc-table">
            <thead data-id="918"><tr data-id="919"><th data-id="920">Parameter</th><th data-id="921">Default</th><th data-id="922">Location</th></tr></thead>
            <tbody data-id="923">
                <tr data-id="924"><td data-id="925" class="font-mono text-accent text-xs">MAX_NOTES</td><td data-id="926" class="font-mono text-sm">500</td><td data-id="927" class="text-text-muted text-sm">memory-store.js</td></tr>
                <tr data-id="928"><td data-id="929" class="font-mono text-accent text-xs">MAX_REFLECTION_ITERATIONS</td><td data-id="930" class="font-mono text-sm">2</td><td data-id="931" class="text-text-muted text-sm">ai-service.js</td></tr>
                <tr data-id="932"><td data-id="933" class="font-mono text-accent text-xs">Token budget/skill</td><td data-id="934" class="font-mono text-sm">1500</td><td data-id="935" class="text-text-muted text-sm">skill-router.js</td></tr>
                <tr data-id="936"><td data-id="937" class="font-mono text-accent text-xs">Max skills/call</td><td data-id="938" class="font-mono text-sm">3</td><td data-id="939" class="text-text-muted text-sm">skill-router.js</td></tr>
                <tr data-id="940"><td data-id="941" class="font-mono text-accent text-xs">Telemetry rotation</td><td data-id="942" class="font-mono text-sm">10 MB</td><td data-id="943" class="text-text-muted text-sm">telemetry-writer.js</td></tr>
                <tr data-id="944"><td data-id="945" class="font-mono text-accent text-xs">Sandbox timeout</td><td data-id="946" class="font-mono text-sm">5500ms</td><td data-id="947" class="text-text-muted text-sm">sandbox-worker.js</td></tr>
                <tr data-id="948"><td data-id="949" class="font-mono text-accent text-xs">262 BPE fragment</td><td data-id="950" class="font-mono text-sm text-warn">INVARIANT</td><td data-id="951" class="text-text-muted text-sm">system-prompt.js</td></tr>
                <tr data-id="952"><td data-id="953" class="font-mono text-accent text-xs">LIKU_CLUSTER_DIR</td><td data-id="954" class="font-mono text-sm">unset</td><td data-id="955" class="text-text-muted text-sm">env</td></tr>
            </tbody>
        </table>
    </div>
</section>

<!-- ==================== GITHUB INTEGRATION ==================== -->
<section id="github-integration" class="page-section" data-id="956">
    <div data-id="957" class="sticky-header">
        <h1 data-id="958" class="section-title"><i data-id="959" data-lucide="github" class="w-6 h-6 text-accent"></i> GitHub Integration</h1>
        <p data-id="960" class="section-subtitle">10-Phase Defensive Automation · Preview/Apply Safety Pattern</p>
    </div>

    <h2 data-id="961" class="text-lg font-bold mb-3 text-text">Phase Progression</h2>
    <div data-id="962" class="overflow-x-auto mb-8">
        <table data-id="963" class="doc-table">
            <thead data-id="964"><tr data-id="965"><th data-id="966">Phase</th><th data-id="967">Name</th><th data-id="968">Test Script</th><th data-id="969">Key Capability</th></tr></thead>
            <tbody data-id="970">
                <tr data-id="971"><td data-id="972" class="font-mono text-accent text-xs">CLI Phase 01</td><td data-id="973" class="text-text text-sm">Feature Flags</td><td data-id="974" class="font-mono text-xs text-text-dim">test-cli-github-command.js</td><td data-id="975" class="text-text-muted text-sm">Feature flag system, command seam, project guard</td></tr>
                <tr data-id="976"><td data-id="977" class="font-mono text-accent text-xs">GitHub Phase 2</td><td data-id="978" class="text-text text-sm">Read-Only + PR Feedback</td><td data-id="979" class="font-mono text-xs text-text-dim">test-github-readonly.js</td><td data-id="980" class="text-text-muted text-sm">Read issues, PRs, feedback commands</td></tr>
                <tr data-id="981"><td data-id="982" class="font-mono text-accent text-xs">GitHub Phase 3</td><td data-id="983" class="text-text text-sm">Capability Policy</td><td data-id="984" class="font-mono text-xs text-text-dim">test-capability-policy.js</td><td data-id="985" class="text-text-muted text-sm">Capability gates before write operations</td></tr>
                <tr data-id="986"><td data-id="987" class="font-mono text-accent text-xs">Phase 4 Bridge</td><td data-id="988" class="text-text text-sm">Plan Builder</td><td data-id="989" class="font-mono text-xs text-text-dim">test-github-plan-builder.js</td><td data-id="990" class="text-text-muted text-sm">Plan builder for multi-step workflows</td></tr>
                <tr data-id="991"><td data-id="992" class="font-mono text-accent text-xs">Phase 4 Executor</td><td data-id="993" class="text-text text-sm">Plan Executor</td><td data-id="994" class="font-mono text-xs text-text-dim">test-github-plan-executor.js</td><td data-id="995" class="text-text-muted text-sm">Execute planned GitHub actions</td></tr>
                <tr data-id="996"><td data-id="997" class="font-mono text-accent text-xs">Phase 5 Bundles</td><td data-id="998" class="text-text text-sm">Context Bundles</td><td data-id="999" class="font-mono text-xs text-text-dim">test-github-context-bundle.js</td><td data-id="1000" class="text-text-muted text-sm">Context bundle aggregation</td></tr>
                <tr data-id="1001"><td data-id="1002" class="font-mono text-accent text-xs">Phase 7 Writes</td><td data-id="1003" class="text-text text-sm">PR Writes</td><td data-id="1004" class="font-mono text-xs text-text-dim">test-github-write-preview-apply.js</td><td data-id="1005" class="text-text-muted text-sm">Create PR, comment, review, codeowners</td></tr>
                <tr data-id="1006"><td data-id="1007" class="font-mono text-accent text-xs">Phase 8</td><td data-id="1008" class="text-text text-sm">Workflow Integration</td><td data-id="1009" class="font-mono text-xs text-text-dim">test-github-workflow-*.js</td><td data-id="1010" class="text-text-muted text-sm">GitHub Actions interaction</td></tr>
                <tr data-id="1011"><td data-id="1012" class="font-mono text-accent text-xs">Phase 9</td><td data-id="1013" class="text-text text-sm">Extended Readonly</td><td data-id="1014" class="font-mono text-xs text-text-dim">(multiple)</td><td data-id="1015" class="text-text-muted text-sm">Read-only hardening</td></tr>
                <tr data-id="1016"><td data-id="1017" class="font-mono text-accent text-xs">Phase 9b</td><td data-id="1018" class="text-text text-sm">CODEOWNERS</td><td data-id="1019" class="font-mono text-xs text-text-dim">test-github-codeowners-preview-apply.js</td><td data-id="1020" class="text-text-muted text-sm">CODEOWNERS preview/apply</td></tr>
                <tr data-id="1021"><td data-id="1022" class="font-mono text-accent text-xs">Phase 10a</td><td data-id="1023" class="text-text text-sm">Webhooks</td><td data-id="1024" class="font-mono text-xs text-text-dim">test-github-webhook-preview-apply.js</td><td data-id="1025" class="text-text-muted text-sm">Webhook preview/apply</td></tr>
                <tr data-id="1026"><td data-id="1027" class="font-mono text-accent text-xs">Phase 10b</td><td data-id="1028" class="text-text text-sm">Event Runtime</td><td data-id="1029" class="font-mono text-xs text-text-dim">test-github-event-runtime.js</td><td data-id="1030" class="text-text-muted text-sm">Runtime event handling</td></tr>
                <tr data-id="1031"><td data-id="1032" class="font-mono text-accent text-xs">Phase 10c</td><td data-id="1033" class="text-text text-sm">Run Ledger</td><td data-id="1034" class="font-mono text-xs text-text-dim">test-github-plan-ledger.js</td><td data-id="1035" class="text-text-muted text-sm">Plan ledger tracking</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="1036" class="text-lg font-bold mb-3 text-text">Preview/Apply Safety Pattern</h2>
    <div data-id="1037" class="card mb-4 border-success/20">
        <div data-id="1038" class="flex items-start gap-3">
            <i data-id="1039" data-lucide="shield-check" class="w-5 h-5 text-success mt-0.5 shrink-0"></i>
            <p data-id="1040" class="text-sm text-text-muted">All GitHub write operations use the <strong data-id="1041" class="text-text">preview/apply</strong> pattern. The agent always shows a diff preview before applying any change. No write executes without explicit human approval.</p>
        </div>
    </div>
    <div data-id="1042" class="code-block mb-8"><button data-id="1043" class="copy-btn"><i data-id="1044" data-lucide="copy" class="w-3 h-3"></i> Copy</button><span data-id="1045" class="cm"># Example: PR creation flow</span>
/gh-create-pr <span data-id="1046" class="str">"Add peripheral health monitoring"</span>
<span data-id="1047" class="cm"># → Agent shows: title, body, base branch, head branch, diff summary</span>
<span data-id="1048" class="cm"># → You confirm: yes / no / edit</span>
<span data-id="1049" class="cm"># → Only then: PR created via GitHub API</span></div>

    <h2 data-id="1050" class="text-lg font-bold mb-3 text-text">GitHub Slash Commands</h2>
    <div data-id="1051" class="overflow-x-auto mb-8">
        <table data-id="1052" class="doc-table">
            <thead data-id="1053"><tr data-id="1054"><th data-id="1055">Command</th><th data-id="1056">Description</th></tr></thead>
            <tbody data-id="1057">
                <tr data-id="1058"><td data-id="1059" class="font-mono text-accent text-sm">/github</td><td data-id="1060" class="text-text-muted">GitHub integration status</td></tr>
                <tr data-id="1061"><td data-id="1062" class="font-mono text-accent text-sm">/gh-status</td><td data-id="1063" class="text-text-muted">Repository status</td></tr>
                <tr data-id="1064"><td data-id="1065" class="font-mono text-accent text-sm">/gh-issues</td><td data-id="1066" class="text-text-muted">List/search issues</td></tr>
                <tr data-id="1067"><td data-id="1068" class="font-mono text-accent text-sm">/gh-pr</td><td data-id="1069" class="text-text-muted">List/search pull requests</td></tr>
                <tr data-id="1070"><td data-id="1071" class="font-mono text-accent text-sm">/gh-create-pr</td><td data-id="1072" class="text-text-muted">Create PR (preview/apply)</td></tr>
                <tr data-id="1073"><td data-id="1074" class="font-mono text-accent text-sm">/gh-comment</td><td data-id="1075" class="text-text-muted">Add comment (preview/apply)</td></tr>
                <tr data-id="1076"><td data-id="1077" class="font-mono text-accent text-sm">/gh-review</td><td data-id="1078" class="text-text-muted">Submit review (preview/apply)</td></tr>
                <tr data-id="1079"><td data-id="1080" class="font-mono text-accent text-sm">/gh-codeowners</td><td data-id="1081" class="text-text-muted">CODEOWNERS preview/apply</td></tr>
                <tr data-id="1082"><td data-id="1083" class="font-mono text-accent text-sm">/gh-webhook</td><td data-id="1084" class="text-text-muted">Webhook management</td></tr>
                <tr data-id="1085"><td data-id="1086" class="font-mono text-accent text-sm">/gh-workflow</td><td data-id="1087" class="text-text-muted">Workflow interaction</td></tr>
            </tbody>
        </table>
    </div>
</section>

<!-- ==================== VISUAL OVERLAY ==================== -->
<section id="visual-overlay" class="page-section" data-id="1088">
    <div data-id="1089" class="sticky-header">
        <h1 data-id="1090" class="section-title"><i data-id="1091" data-lucide="layers" class="w-6 h-6 text-accent"></i> Visual Overlay</h1>
        <p data-id="1092" class="section-subtitle">Electron-based transparent overlay with grid modes, inspection, and tray integration.</p>
    </div>

    <h2 data-id="1093" class="text-lg font-bold mb-4 text-text">Overlay State Machine</h2>
    <div data-id="1094" class="card mb-8">
        <div data-id="1095" class="flex flex-wrap items-center justify-center gap-3 p-4">
            <div data-id="1096" class="diagram-box border-success/50">PASSIVE</div><div data-id="1097" class="diagram-arrow">→</div>
            <div data-id="1098" class="diagram-box border-accent/50">SELECTION<br data-id="1099"><span data-id="1100" class="text-[10px] text-text-dim">Coarse 100px</span></div><div data-id="1101" class="diagram-arrow">→</div>
            <div data-id="1102" class="diagram-box border-warn/50">FINE GRID<br data-id="1103"><span data-id="1104" class="text-[10px] text-text-dim">25px cells</span></div><div data-id="1105" class="diagram-arrow">→</div>
            <div data-id="1106" class="diagram-box border-purple/50">INSPECT<br data-id="1107"><span data-id="1108" class="text-[10px] text-text-dim">Bounding boxes</span></div>
        </div>
        <p data-id="1109" class="text-xs text-text-dim text-center mt-2">Passive mode is click-through transparent. Escape returns to passive.</p>
    </div>

    <h2 data-id="1110" class="text-lg font-bold mb-3 text-text">Keyboard Shortcuts</h2>
    <div data-id="1111" class="overflow-x-auto mb-8">
        <table data-id="1112" class="doc-table">
            <thead data-id="1113"><tr data-id="1114"><th data-id="1115">Shortcut</th><th data-id="1116">Action</th></tr></thead>
            <tbody data-id="1117">
                <tr data-id="1118"><td data-id="1119" class="font-mono text-accent text-sm">Ctrl+Shift+Space</td><td data-id="1120" class="text-text-muted">Toggle overlay (Passive ↔ Selection)</td></tr>
                <tr data-id="1121"><td data-id="1122" class="font-mono text-accent text-sm">Ctrl+Shift+G</td><td data-id="1123" class="text-text-muted">Toggle fine grid</td></tr>
                <tr data-id="1124"><td data-id="1125" class="font-mono text-accent text-sm">Ctrl+Shift+I</td><td data-id="1126" class="text-text-muted">Toggle inspect mode</td></tr>
                <tr data-id="1127"><td data-id="1128" class="font-mono text-accent text-sm">Ctrl+Shift+C</td><td data-id="1129" class="text-text-muted">Open chat window</td></tr>
                <tr data-id="1130"><td data-id="1131" class="font-mono text-accent text-sm">Escape</td><td data-id="1132" class="text-text-muted">Return to passive mode</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="1133" class="text-lg font-bold mb-3 text-text">UI Watcher State Machine</h2>
    <div data-id="1134" class="card mb-8">
        <div data-id="1135" class="flex flex-wrap items-center justify-center gap-3 p-4">
            <div data-id="1136" class="diagram-box border-success/50">POLLING</div><div data-id="1137" class="diagram-arrow">→</div>
            <div data-id="1138" class="diagram-box border-accent/50">EVENT_MODE</div><div data-id="1139" class="diagram-arrow">→</div>
            <div data-id="1140" class="diagram-box border-warn/50">FALLBACK</div><div data-id="1141" class="diagram-arrow">→</div>
            <div data-id="1142" class="diagram-box border-danger/50">DISABLED</div>
        </div>
        <p data-id="1143" class="text-xs text-text-dim text-center mt-2">Starts in POLLING, promotes to EVENT_MODE on native host availability, degrades on errors.</p>
    </div>

    <h2 data-id="1144" class="text-lg font-bold mb-3 text-text">IPC Message Schema</h2>
    <div data-id="1145" class="overflow-x-auto mb-8">
        <table data-id="1146" class="doc-table">
            <thead data-id="1147"><tr data-id="1148"><th data-id="1149">Channel</th><th data-id="1150">Direction</th><th data-id="1151">Payload</th></tr></thead>
            <tbody data-id="1152">
                <tr data-id="1153"><td data-id="1154" class="font-mono text-xs text-accent">overlay:mode</td><td data-id="1155" class="text-text-muted text-sm">Main → Renderer</td><td data-id="1156" class="text-text-muted text-sm">{ mode: 'passive' | 'selection' | 'fine' | 'inspect' }</td></tr>
                <tr data-id="1157"><td data-id="1158" class="font-mono text-xs text-accent">overlay:click</td><td data-id="1159" class="text-text-muted text-sm">Renderer → Main</td><td data-id="1160" class="text-text-muted text-sm">{ x: number, y: number, cell: string }</td></tr>
                <tr data-id="1161"><td data-id="1162" class="font-mono text-xs text-accent">chat:message</td><td data-id="1163" class="text-text-muted text-sm">Bidirectional</td><td data-id="1164" class="text-text-muted text-sm">{ role: string, content: string }</td></tr>
                <tr data-id="1165"><td data-id="1166" class="font-mono text-xs text-accent">uia:result</td><td data-id="1167" class="text-text-muted text-sm">Main → Renderer</td><td data-id="1168" class="text-text-muted text-sm">{ elements: UIAElement[], timestamp: number }</td></tr>
                <tr data-id="1169"><td data-id="1170" class="font-mono text-xs text-accent">tray:action</td><td data-id="1171" class="text-text-muted text-sm">Main → Main</td><td data-id="1172" class="text-text-muted text-sm">{ action: string }</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="1173" class="text-lg font-bold mb-3 text-text">Platform Differences</h2>
    <div data-id="1174" class="overflow-x-auto mb-8">
        <table data-id="1175" class="doc-table">
            <thead data-id="1176"><tr data-id="1177"><th data-id="1178">Feature</th><th data-id="1179">Windows</th><th data-id="1180">macOS</th><th data-id="1181">Linux</th></tr></thead>
            <tbody data-id="1182">
                <tr data-id="1183"><td data-id="1184" class="text-text">Click-through</td><td data-id="1185" class="text-success">Native</td><td data-id="1186" class="text-success">Native</td><td data-id="1187" class="text-warn">X11 only</td></tr>
                <tr data-id="1188"><td data-id="1189" class="text-text">Tray icon</td><td data-id="1190" class="text-success">✅</td><td data-id="1191" class="text-success">✅</td><td data-id="1192" class="text-success">✅</td></tr>
                <tr data-id="1193"><td data-id="1194" class="text-text">UIA inspect</td><td data-id="1195" class="text-success">Full</td><td data-id="1196" class="text-danger">✗</td><td data-id="1197" class="text-danger">✗</td></tr>
                <tr data-id="1198"><td data-id="1199" class="text-text">Global shortcuts</td><td data-id="1200" class="text-success">✅</td><td data-id="1201" class="text-success">✅</td><td data-id="1202" class="text-warn">Partial</td></tr>
            </tbody>
        </table>
    </div>
</section>

<!-- ==================== CLI REFERENCE ==================== -->
<section id="cli-reference" class="page-section" data-id="1203">
    <div data-id="1204" class="sticky-header">
        <h1 data-id="1205" class="section-title"><i data-id="1206" data-lucide="terminal-square" class="w-6 h-6 text-accent"></i> CLI Reference</h1>
        <p data-id="1207" class="section-subtitle">Complete command reference for all 20 CLI commands.</p>
    </div>

    <div data-id="1208" class="search-wrap mb-6">
        <i data-id="1209" data-lucide="search" class="w-4 h-4"></i>
        <input data-id="1210" type="text" id="cmd-search" class="search-input" placeholder="Filter commands..." />
    </div>

    <div data-id="1211" class="overflow-x-auto mb-8">
        <table data-id="1212" class="doc-table" id="cmd-table">
            <thead data-id="1213"><tr data-id="1214"><th data-id="1215">Command</th><th data-id="1216">Description</th><th data-id="1217">Key Flags</th></tr></thead>
            <tbody data-id="1218">
                <tr data-id="1219"><td data-id="1220" class="font-mono text-accent text-sm">liku start</td><td data-id="1221">Launch Electron visual overlay</td><td data-id="1222" class="font-mono text-xs text-text-dim">--no-overlay</td></tr>
                <tr data-id="1223"><td data-id="1224" class="font-mono text-accent text-sm">liku doctor</td><td data-id="1225">System diagnostics &amp; health check</td><td data-id="1226" class="font-mono text-xs text-text-dim">--json</td></tr>
                <tr data-id="1227"><td data-id="1228" class="font-mono text-accent text-sm">liku chat</td><td data-id="1229">Headless AI chat session</td><td data-id="1230" class="font-mono text-xs text-text-dim">--model, --provider</td></tr>
                <tr data-id="1231"><td data-id="1232" class="font-mono text-accent text-sm">liku click</td><td data-id="1233">Click at screen coordinates</td><td data-id="1234" class="font-mono text-xs text-text-dim">--x, --y, --double</td></tr>
                <tr data-id="1235"><td data-id="1236" class="font-mono text-accent text-sm">liku find</td><td data-id="1237">Find UI element via UIA</td><td data-id="1238" class="font-mono text-xs text-text-dim">--name, --type, --json</td></tr>
                <tr data-id="1239"><td data-id="1240" class="font-mono text-accent text-sm">liku type</td><td data-id="1241">Type text via keyboard simulation</td><td data-id="1242" class="font-mono text-xs text-text-dim">--text, --delay</td></tr>
                <tr data-id="1243"><td data-id="1244" class="font-mono text-accent text-sm">liku keys</td><td data-id="1245">Send keyboard shortcuts</td><td data-id="1246" class="font-mono text-xs text-text-dim">--combo</td></tr>
                <tr data-id="1247"><td data-id="1248" class="font-mono text-accent text-sm">liku screenshot</td><td data-id="1249">Capture screen region</td><td data-id="1250" class="font-mono text-xs text-text-dim">--region, --output</td></tr>
                <tr data-id="1251"><td data-id="1252" class="font-mono text-accent text-sm">liku verify-hash</td><td data-id="1253">Verify file integrity hash</td><td data-id="1254" class="font-mono text-xs text-text-dim">--file, --expected</td></tr>
                <tr data-id="1255"><td data-id="1256" class="font-mono text-accent text-sm">liku verify-stable</td><td data-id="1257">Verify UI stability</td><td data-id="1258" class="font-mono text-xs text-text-dim">--retries, --interval</td></tr>
                <tr data-id="1259"><td data-id="1260" class="font-mono text-accent text-sm">liku window</td><td data-id="1261">Window management operations</td><td data-id="1262" class="font-mono text-xs text-text-dim">--title, --action</td></tr>
                <tr data-id="1263"><td data-id="1264" class="font-mono text-accent text-sm">liku mouse</td><td data-id="1265">Mouse movement control</td><td data-id="1266" class="font-mono text-xs text-text-dim">--x, --y</td></tr>
                <tr data-id="1267"><td data-id="1268" class="font-mono text-accent text-sm">liku drag</td><td data-id="1269">Drag from point A to B</td><td data-id="1270" class="font-mono text-xs text-text-dim">--from, --to</td></tr>
                <tr data-id="1271"><td data-id="1272" class="font-mono text-accent text-sm">liku scroll</td><td data-id="1273">Scroll mouse wheel</td><td data-id="1274" class="font-mono text-xs text-text-dim">--direction, --amount</td></tr>
                <tr data-id="1275"><td data-id="1276" class="font-mono text-accent text-sm">liku wait</td><td data-id="1277">Wait for condition or timeout</td><td data-id="1278" class="font-mono text-xs text-text-dim">--ms, --for</td></tr>
                <tr data-id="1279"><td data-id="1280" class="font-mono text-accent text-sm">liku repl</td><td data-id="1281">Interactive REPL session</td><td data-id="1282" class="font-mono text-xs text-text-dim">—</td></tr>
                <tr data-id="1283"><td data-id="1284" class="font-mono text-accent text-sm">liku agent</td><td data-id="1285">Multi-agent orchestration</td><td data-id="1286" class="font-mono text-xs text-text-dim">--plan-only, --autonomous</td></tr>
                <tr data-id="1287"><td data-id="1288" class="font-mono text-accent text-sm">liku memory</td><td data-id="1289">Memory store operations</td><td data-id="1290" class="font-mono text-xs text-text-dim">--list, --search, --clear</td></tr>
                <tr data-id="1291"><td data-id="1292" class="font-mono text-accent text-sm">liku skills</td><td data-id="1293">Skill router management</td><td data-id="1294" class="font-mono text-xs text-text-dim">--list, --add, --remove</td></tr>
                <tr data-id="1295"><td data-id="1296" class="font-mono text-accent text-sm">liku tools</td><td data-id="1297">Dynamic tool management</td><td data-id="1298" class="font-mono text-xs text-text-dim">--list, --approve, --quarantine</td></tr>
                <tr data-id="1299"><td data-id="1300" class="font-mono text-accent text-sm">liku analytics</td><td data-id="1301">Telemetry &amp; analytics dashboard</td><td data-id="1302" class="font-mono text-xs text-text-dim">--days, --raw, --json</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="1303" class="text-lg font-bold mb-3 text-text">Chat Slash Commands</h2>
    <div data-id="1304" class="overflow-x-auto mb-8">
        <table data-id="1305" class="doc-table">
            <thead data-id="1306"><tr data-id="1307"><th data-id="1308">Command</th><th data-id="1309">Description</th></tr></thead>
            <tbody data-id="1310">
                <tr data-id="1311"><td data-id="1312" class="font-mono text-accent text-sm">/login</td><td data-id="1313" class="text-text-muted">Authenticate with GitHub</td></tr>
                <tr data-id="1314"><td data-id="1315" class="font-mono text-accent text-sm">/logout</td><td data-id="1316" class="text-text-muted">Clear authentication</td></tr>
                <tr data-id="1317"><td data-id="1318" class="font-mono text-accent text-sm">/model</td><td data-id="1319" class="text-text-muted">Switch AI model</td></tr>
                <tr data-id="1320"><td data-id="1321" class="font-mono text-accent text-sm">/provider</td><td data-id="1322" class="text-text-muted">Switch AI provider</td></tr>
                <tr data-id="1323"><td data-id="1324" class="font-mono text-accent text-sm">/setkey</td><td data-id="1325" class="text-text-muted">Set API key for provider</td></tr>
                <tr data-id="1326"><td data-id="1327" class="font-mono text-accent text-sm">/status</td><td data-id="1328" class="text-text-muted">Show session status</td></tr>
                <tr data-id="1329"><td data-id="1330" class="font-mono text-accent text-sm">/state</td><td data-id="1331" class="text-text-muted">Inspect cognitive state</td></tr>
                <tr data-id="1332"><td data-id="1333" class="font-mono text-accent text-sm">/vision</td><td data-id="1334" class="text-text-muted">Toggle vision mode</td></tr>
                <tr data-id="1335"><td data-id="1336" class="font-mono text-accent text-sm">/capture</td><td data-id="1337" class="text-text-muted">Capture screen for vision</td></tr>
                <tr data-id="1338"><td data-id="1339" class="font-mono text-accent text-sm">/memory</td><td data-id="1340" class="text-text-muted">Memory store operations</td></tr>
                <tr data-id="1341"><td data-id="1342" class="font-mono text-accent text-sm">/skills</td><td data-id="1343" class="text-text-muted">List/manage skills</td></tr>
                <tr data-id="1344"><td data-id="1345" class="font-mono text-accent text-sm">/tools</td><td data-id="1346" class="text-text-muted">List/manage dynamic tools</td></tr>
                <tr data-id="1347"><td data-id="1348" class="font-mono text-accent text-sm">/rmodel</td><td data-id="1349" class="text-text-muted">Set reasoning model</td></tr>
                <tr data-id="1350"><td data-id="1351" class="font-mono text-accent text-sm">/clear</td><td data-id="1352" class="text-text-muted">Clear chat history</td></tr>
                <tr data-id="1353"><td data-id="1354" class="font-mono text-accent text-sm">/help</td><td data-id="1355" class="text-text-muted">Show slash command help</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="1356" class="text-lg font-bold mb-3 text-text">Power User Chaining</h2>
    <div data-id="1357" class="code-block mb-8"><button data-id="1358" class="copy-btn"><i data-id="1359" data-lucide="copy" class="w-3 h-3"></i> Copy</button><span data-id="1360" class="cm"># Find a button, click it, then verify stability</span>
<span data-id="1361" class="kw">liku</span> find <span data-id="1362" class="flag">--name</span> <span data-id="1363" class="str">"Submit"</span> <span data-id="1364" class="flag">--json</span> | \
  <span data-id="1365" class="kw">liku</span> click <span data-id="1366" class="flag">--x</span> <span data-id="1367" class="num">$(jq .x)</span> <span data-id="1368" class="flag">--y</span> <span data-id="1369" class="num">$(jq .y)</span> && \
  <span data-id="1370" class="kw">liku</span> verify-stable <span data-id="1371" class="flag">--retries</span> <span data-id="1372" class="num">3</span>

<span data-id="1373" class="cm"># Autonomous agent with plan-only dry run</span>
<span data-id="1374" class="kw">liku</span> agent <span data-id="1375" class="flag">--plan-only</span> <span data-id="1376" class="str">"Refactor the auth module"</span></div>
</section>

<!-- ==================== ARCHITECTURE ==================== -->
<section id="architecture" class="page-section" data-id="1377">
    <div data-id="1378" class="sticky-header">
        <h1 data-id="1379" class="section-title"><i data-id="1380" data-lucide="cpu" class="w-6 h-6 text-accent"></i> Architecture</h1>
        <p data-id="1381" class="section-subtitle">Process model, security architecture, IPC schema, and extensibility.</p>
    </div>

    <h2 data-id="1382" class="text-lg font-bold mb-4 text-text">Process Architecture</h2>
    <div data-id="1383" class="card mb-8">
        <div data-id="1384" class="flex flex-col md:flex-row items-center justify-center gap-4 p-4">
            <div data-id="1385" class="diagram-box border-accent/50 min-w-[140px]">Main Process<br data-id="1386"><span data-id="1387" class="text-[10px] text-text-dim">Electron + CLI</span></div>
            <div data-id="1388" class="diagram-arrow hidden md:block">→</div><div data-id="1389" class="diagram-arrow md:hidden">↓</div>
            <div data-id="1390" class="flex flex-col gap-3">
                <div data-id="1391" class="diagram-box border-success/50">Overlay Renderer<br data-id="1392"><span data-id="1393" class="text-[10px] text-text-dim">Transparent BrowserWindow</span></div>
                <div data-id="1394" class="diagram-box border-warn/50">Chat Renderer<br data-id="1395"><span data-id="1396" class="text-[10px] text-text-dim">Chat BrowserWindow</span></div>
            </div>
            <div data-id="1397" class="diagram-arrow hidden md:block">→</div><div data-id="1398" class="diagram-arrow md:hidden">↓</div>
            <div data-id="1399" class="diagram-box border-danger/50">Native UIA Host<br data-id="1400"><span data-id="1401" class="text-[10px] text-text-dim">.NET 9 / PowerShell</span></div>
        </div>
    </div>

    <h2 data-id="1402" class="text-lg font-bold mb-3 text-text">Dual UIA Host Paths</h2>
    <div data-id="1403" class="grid md:grid-cols-2 gap-4 mb-8">
        <div data-id="1404" class="card">
            <h3 data-id="1405" class="text-sm font-bold text-warn mb-2 flex items-center gap-2"><i data-id="1406" data-lucide="alert-triangle" class="w-4 h-4"></i> Legacy (PowerShell)</h3>
            <p data-id="1407" class="text-xs text-text-muted mb-2">Path: <code data-id="1408" class="text-accent">src/native/windows-uia/</code></p>
            <ul data-id="1409" class="text-xs text-text-muted space-y-1"><li data-id="1410">Program.cs + build.ps1</li><li data-id="1411">Still ships for compatibility</li></ul>
        </div>
        <div data-id="1412" class="card border-success/30">
            <h3 data-id="1413" class="text-sm font-bold text-success mb-2 flex items-center gap-2"><i data-id="1414" data-lucide="check-circle" class="w-4 h-4"></i> Current (.NET 9)</h3>
            <p data-id="1415" class="text-xs text-text-muted mb-2">Path: <code data-id="1416" class="text-accent">src/native/windows-uia-dotnet/</code></p>
            <ul data-id="1417" class="text-xs text-text-muted space-y-1"><li data-id="1418">WindowsUIA.csproj + Program.cs + build.ps1</li><li data-id="1419">.NET 9 SDK required</li></ul>
        </div>
    </div>

    <h2 data-id="1420" class="text-lg font-bold mb-3 text-text">Security Architecture</h2>
    <div data-id="1421" class="overflow-x-auto mb-8">
        <table data-id="1422" class="doc-table">
            <thead data-id="1423"><tr data-id="1424"><th data-id="1425">Layer</th><th data-id="1426">Measure</th></tr></thead>
            <tbody data-id="1427">
                <tr data-id="1428"><td data-id="1429" class="font-medium text-text">contextIsolation</td><td data-id="1430" class="text-text-muted text-sm">Enabled — renderer cannot access Node APIs</td></tr>
                <tr data-id="1431"><td data-id="1432" class="font-medium text-text">Preload bridge</td><td data-id="1433" class="text-text-muted text-sm">Whitelisted IPC channels only</td></tr>
                <tr data-id="1434"><td data-id="1435" class="font-medium text-text">CSP</td><td data-id="1436" class="text-text-muted text-sm">Strict Content Security Policy</td></tr>
                <tr data-id="1437"><td data-id="1438" class="font-medium text-text">nodeIntegration</td><td data-id="1439" class="text-text-muted text-sm">Disabled in all renderers</td></tr>
                <tr data-id="1440"><td data-id="1441" class="font-medium text-text">No bundled secrets</td><td data-id="1442" class="text-text-muted text-sm">API keys via env vars only</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="1443" class="text-lg font-bold mb-3 text-text">Performance</h2>
    <div data-id="1444" class="overflow-x-auto mb-8">
        <table data-id="1445" class="doc-table">
            <thead data-id="1446"><tr data-id="1447"><th data-id="1448">Metric</th><th data-id="1449">Target</th><th data-id="1450">Measured</th></tr></thead>
            <tbody data-id="1451">
                <tr data-id="1452"><td data-id="1453" class="text-text">Cold startup</td><td data-id="1454" class="font-mono text-accent text-sm">&lt; 3s</td><td data-id="1455" class="text-success text-sm">~2.1s</td></tr>
                <tr data-id="1456"><td data-id="1457" class="text-text">Memory (idle)</td><td data-id="1458" class="font-mono text-accent text-sm">&lt; 300MB</td><td data-id="1459" class="text-success text-sm">~180MB</td></tr>
                <tr data-id="1460"><td data-id="1461" class="text-text">CPU (idle)</td><td data-id="1462" class="font-mono text-accent text-sm">&lt; 0.5%</td><td data-id="1463" class="text-success text-sm">~0.1%</td></tr>
                <tr data-id="1464"><td data-id="1465" class="text-text">npm tarball</td><td data-id="1466" class="font-mono text-accent text-sm">~196KB</td><td data-id="1467" class="text-success text-sm">196KB</td></tr>
            </tbody>
        </table>
    </div>
</section>

<!-- ==================== CONFIGURATION ==================== -->
<section id="configuration" class="page-section" data-id="1468">
    <div data-id="1469" class="sticky-header">
        <h1 data-id="1470" class="section-title"><i data-id="1471" data-lucide="settings" class="w-6 h-6 text-accent"></i> Configuration</h1>
        <p data-id="1472" class="section-subtitle">Environment variables, files, models, providers, and cognitive layer tuning.</p>
    </div>

    <h2 data-id="1473" class="text-lg font-bold mb-3 text-text">Environment Variables</h2>
    <div data-id="1474" class="overflow-x-auto mb-8">
        <table data-id="1475" class="doc-table">
            <thead data-id="1476"><tr data-id="1477"><th data-id="1478">Variable</th><th data-id="1479">Description</th><th data-id="1480">Default</th></tr></thead>
            <tbody data-id="1481">
                <tr data-id="1482"><td data-id="1483" class="font-mono text-accent text-xs">GH_TOKEN</td><td data-id="1484" class="text-text-muted text-sm">GitHub personal access token</td><td data-id="1485" class="text-text-dim text-xs">—</td></tr>
                <tr data-id="1486"><td data-id="1487" class="font-mono text-accent text-xs">GITHUB_TOKEN</td><td data-id="1488" class="text-text-muted text-sm">Alternative GitHub token</td><td data-id="1489" class="text-text-dim text-xs">—</td></tr>
                <tr data-id="1490"><td data-id="1491" class="font-mono text-accent text-xs">OPENAI_API_KEY</td><td data-id="1492" class="text-text-muted text-sm">OpenAI provider API key</td><td data-id="1493" class="text-text-dim text-xs">—</td></tr>
                <tr data-id="1494"><td data-id="1495" class="font-mono text-accent text-xs">ANTHROPIC_API_KEY</td><td data-id="1496" class="text-text-muted text-sm">Anthropic provider API key</td><td data-id="1497" class="text-text-dim text-xs">—</td></tr>
                <tr data-id="1498"><td data-id="1499" class="font-mono text-accent text-xs">LIKU_MODEL</td><td data-id="1500" class="text-text-muted text-sm">Default AI model</td><td data-id="1501" class="text-text-dim text-xs">Provider default</td></tr>
                <tr data-id="1502"><td data-id="1503" class="font-mono text-accent text-xs">LIKU_PROVIDER</td><td data-id="1504" class="text-text-muted text-sm">Default AI provider</td><td data-id="1505" class="text-text-dim text-xs">openai</td></tr>
                <tr data-id="1506"><td data-id="1507" class="font-mono text-accent text-xs">LIKU_LOG_LEVEL</td><td data-id="1508" class="text-text-muted text-sm">Logging verbosity</td><td data-id="1509" class="text-text-dim text-xs">info</td></tr>
                <tr data-id="1510"><td data-id="1511" class="font-mono text-accent text-xs">LIKU_CLUSTER_DIR</td><td data-id="1512" class="text-text-muted text-sm">Cross-host coordination dir</td><td data-id="1513" class="text-text-dim text-xs">unset</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="1514" class="text-lg font-bold mb-3 text-text">Feature Flags</h2>
    <div data-id="1515" class="card mb-8">
        <p data-id="1516" class="text-sm text-text-muted">All feature flags default to <strong data-id="1517" class="text-danger">OFF</strong>. Enable via environment variable or preferences.json. This is a non-negotiable safety constraint.</p>
    </div>

    <h2 data-id="1518" class="text-lg font-bold mb-3 text-text">Model Configuration</h2>
    <div data-id="1519" class="code-block mb-8"><button data-id="1520" class="copy-btn"><i data-id="1521" data-lucide="copy" class="w-3 h-3"></i> Copy</button><span data-id="1522" class="cm"># In chat session:</span>
/model gpt-4o          <span data-id="1523" class="cm"># Switch primary model</span>
/rmodel o1-preview     <span data-id="1524" class="cm"># Set reasoning model</span>
/provider anthropic    <span data-id="1525" class="cm"># Switch provider</span>
/setkey sk-...         <span data-id="1526" class="cm"># Set API key at runtime</span></div>
</section>

<!-- ==================== TESTING ==================== -->
<section id="testing" class="page-section" data-id="1527">
    <div data-id="1528" class="sticky-header">
        <h1 data-id="1529" class="section-title"><i data-id="1530" data-lucide="test-tubes" class="w-6 h-6 text-accent"></i> Testing</h1>
        <p data-id="1531" class="section-subtitle">40+ npm scripts across 8 categories. 339+ test assertions.</p>
    </div>

    <div data-id="1532" class="search-wrap mb-6">
        <i data-id="1533" data-lucide="search" class="w-4 h-4"></i>
        <input data-id="1534" type="text" id="script-search" class="search-input" placeholder="Filter npm scripts..." />
    </div>

    <h2 data-id="1535" class="text-lg font-bold mb-3 text-text flex items-center gap-2"><span data-id="1536" class="w-3 h-3 rounded-full bg-success inline-block"></span> Smoke Tests</h2>
    <div data-id="1537" class="overflow-x-auto mb-6">
        <table data-id="1538" class="doc-table script-table"><thead data-id="1539"><tr data-id="1540"><th data-id="1541">Script</th><th data-id="1542">Description</th></tr></thead>
            <tbody data-id="1543">
                <tr data-id="1544"><td data-id="1545" class="font-mono text-accent text-xs">npm run smoke</td><td data-id="1546" class="text-sm text-text-muted">Command system smoke test</td></tr>
                <tr data-id="1547"><td data-id="1548" class="font-mono text-accent text-xs">npm run smoke:shortcuts</td><td data-id="1549" class="text-sm text-text-muted">Keyboard shortcut validation</td></tr>
                <tr data-id="1550"><td data-id="1551" class="font-mono text-accent text-xs">npm run smoke:chat-direct</td><td data-id="1552" class="text-sm text-text-muted">Direct chat flow test</td></tr>
                <tr data-id="1553"><td data-id="1554" class="font-mono text-accent text-xs">npm run smoke:live-peripherals</td><td data-id="1555" class="text-sm text-text-muted">Live peripheral device smoke</td></tr>
                <tr data-id="1556"><td data-id="1557" class="font-mono text-accent text-xs">npm run smoke:tradingview-live</td><td data-id="1558" class="text-sm text-text-muted">Live TradingView smoke (~95KB)</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="1559" class="text-lg font-bold mb-3 text-text flex items-center gap-2"><span data-id="1560" class="w-3 h-3 rounded-full bg-accent inline-block"></span> Core &amp; AI Tests</h2>
    <div data-id="1561" class="overflow-x-auto mb-6">
        <table data-id="1562" class="doc-table script-table"><thead data-id="1563"><tr data-id="1564"><th data-id="1565">Script</th><th data-id="1566">Description</th></tr></thead>
            <tbody data-id="1567">
                <tr data-id="1568"><td data-id="1569" class="font-mono text-accent text-xs">npm test</td><td data-id="1570" class="text-sm text-text-muted">Main test grid</td></tr>
                <tr data-id="1571"><td data-id="1572" class="font-mono text-accent text-xs">npm run test:ui</td><td data-id="1573" class="text-sm text-text-muted">UI automation baseline</td></tr>
                <tr data-id="1574"><td data-id="1575" class="font-mono text-accent text-xs">npm run test:ai-focused</td><td data-id="1576" class="text-sm text-text-muted">AI-focused test suite (7 scripts)</td></tr>
                <tr data-id="1577"><td data-id="1578" class="font-mono text-accent text-xs">npm run test:persistence-controls</td><td data-id="1579" class="text-sm text-text-muted">Persistence + memory + proof trace (7 scripts)</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="1580" class="text-lg font-bold mb-3 text-text flex items-center gap-2"><span data-id="1581" class="w-3 h-3 rounded-full bg-purple inline-block"></span> GitHub Integration Tests</h2>
    <div data-id="1582" class="overflow-x-auto mb-6">
        <table data-id="1583" class="doc-table script-table"><thead data-id="1584"><tr data-id="1585"><th data-id="1586">Script</th><th data-id="1587">Phase</th></tr></thead>
            <tbody data-id="1588">
                <tr data-id="1589"><td data-id="1590" class="font-mono text-accent text-xs">npm run test:cli-phase01</td><td data-id="1591" class="text-sm text-text-muted">CLI Feature Flags</td></tr>
                <tr data-id="1592"><td data-id="1593" class="font-mono text-accent text-xs">npm run test:github-phase2</td><td data-id="1594" class="text-sm text-text-muted">Read-Only + PR Feedback</td></tr>
                <tr data-id="1595"><td data-id="1596" class="font-mono text-accent text-xs">npm run test:github-phase3</td><td data-id="1597" class="text-sm text-text-muted">Capability Policy</td></tr>
                <tr data-id="1598"><td data-id="1599" class="font-mono text-accent text-xs">npm run test:github-phase4-bridge</td><td data-id="1600" class="text-sm text-text-muted">Plan Builder</td></tr>
                <tr data-id="1601"><td data-id="1602" class="font-mono text-accent text-xs">npm run test:github-phase4-executor</td><td data-id="1603" class="text-sm text-text-muted">Plan Executor</td></tr>
                <tr data-id="1604"><td data-id="1605" class="font-mono text-accent text-xs">npm run test:github-phase5-bundles</td><td data-id="1606" class="text-sm text-text-muted">Context Bundles</td></tr>
                <tr data-id="1607"><td data-id="1608" class="font-mono text-accent text-xs">npm run test:github-phase7-writes</td><td data-id="1609" class="text-sm text-text-muted">PR Writes</td></tr>
                <tr data-id="1610"><td data-id="1611" class="font-mono text-accent text-xs">npm run test:github-phase8-workflows</td><td data-id="1612" class="text-sm text-text-muted">Workflow Integration</td></tr>
                <tr data-id="1613"><td data-id="1614" class="font-mono text-accent text-xs">npm run test:github-phase9-readonly</td><td data-id="1615" class="text-sm text-text-muted">Extended Readonly</td></tr>
                <tr data-id="1616"><td data-id="1617" class="font-mono text-accent text-xs">npm run test:github-phase9b-codeowners</td><td data-id="1618" class="text-sm text-text-muted">CODEOWNERS</td></tr>
                <tr data-id="1619"><td data-id="1620" class="font-mono text-accent text-xs">npm run test:github-phase10a-webhooks</td><td data-id="1621" class="text-sm text-text-muted">Webhooks</td></tr>
                <tr data-id="1622"><td data-id="1623" class="font-mono text-accent text-xs">npm run test:github-phase10b-event-runtime</td><td data-id="1624" class="text-sm text-text-muted">Event Runtime</td></tr>
                <tr data-id="1625"><td data-id="1626" class="font-mono text-accent text-xs">npm run test:github-phase10c-run-ledger</td><td data-id="1627" class="text-sm text-text-muted">Run Ledger</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="1628" class="text-lg font-bold mb-3 text-text">Recommended Verification Order</h2>
    <div data-id="1629" class="code-block mb-8"><button data-id="1630" class="copy-btn"><i data-id="1631" data-lucide="copy" class="w-3 h-3"></i> Copy</button><span data-id="1632" class="cm"># 1. Smoke</span>
<span data-id="1633" class="kw">npm</span> run smoke:shortcuts
<span data-id="1634" class="kw">npm</span> run smoke:chat-direct

<span data-id="1635" class="cm"># 2. Core</span>
<span data-id="1636" class="kw">npm</span> test

<span data-id="1637" class="cm"># 3. Persistence</span>
<span data-id="1638" class="kw">npm</span> run test:persistence-controls

<span data-id="1639" class="cm"># 4. GitHub (phases in order)</span>
<span data-id="1640" class="kw">npm</span> run test:cli-phase01
<span data-id="1641" class="cm"># ... through phase10c</span>

<span data-id="1642" class="cm"># 5. Full suite</span>
<span data-id="1643" class="kw">npm</span> run test:ai-focused</div>
</section>

<!-- ==================== WORKFLOWS ==================== -->
<section id="workflows" class="page-section" data-id="1644">
    <div data-id="1645" class="sticky-header">
        <h1 data-id="1646" class="section-title"><i data-id="1647" data-lucide="git-branch" class="w-6 h-6 text-accent"></i> GitHub Actions Workflows</h1>
        <p data-id="1648" class="section-subtitle">12+ CI/CD workflow files for testing, validation, release, and issue management.</p>
    </div>

    <div data-id="1649" class="overflow-x-auto mb-8">
        <table data-id="1650" class="doc-table">
            <thead data-id="1651"><tr data-id="1652"><th data-id="1653">File</th><th data-id="1654">Trigger</th><th data-id="1655">Purpose</th><th data-id="1656">Size</th></tr></thead>
            <tbody data-id="1657">
                <tr data-id="1658"><td data-id="1659" class="font-mono text-xs text-text">release.yml</td><td data-id="1660" class="text-xs text-text-muted">tag push</td><td data-id="1661" class="text-sm text-text-muted">Build and publish npm package</td><td data-id="1662" class="font-mono text-xs text-text-dim">5215B</td></tr>
                <tr data-id="1663"><td data-id="1664" class="font-mono text-xs text-text">package.yml</td><td data-id="1665" class="text-xs text-text-muted">push</td><td data-id="1666" class="text-sm text-text-muted">Package validation</td><td data-id="1667" class="font-mono text-xs text-text-dim">1286B</td></tr>
                <tr data-id="1668"><td data-id="1669" class="font-mono text-xs text-text">test.yml</td><td data-id="1670" class="text-xs text-text-muted">push / PR</td><td data-id="1671" class="text-sm text-text-muted">Run test suite</td><td data-id="1672" class="font-mono text-xs text-text-dim">853B</td></tr>
                <tr data-id="1673"><td data-id="1674" class="font-mono text-xs text-text">validate.yml</td><td data-id="1675" class="text-xs text-text-muted">push / PR</td><td data-id="1676" class="text-sm text-text-muted">Validate package structure</td><td data-id="1677" class="font-mono text-xs text-text-dim">837B</td></tr>
                <tr data-id="1678"><td data-id="1679" class="font-mono text-xs text-text">policy.yml</td><td data-id="1680" class="text-xs text-text-muted">push / PR</td><td data-id="1681" class="text-sm text-text-muted">Workflow policy enforcement</td><td data-id="1682" class="font-mono text-xs text-text-dim">1503B</td></tr>
                <tr data-id="1683"><td data-id="1684" class="font-mono text-xs text-text">triage-issues.yml</td><td data-id="1685" class="text-xs text-text-muted">issue opened</td><td data-id="1686" class="text-sm text-text-muted">Auto-triage new issues</td><td data-id="1687" class="font-mono text-xs text-text-dim">928B</td></tr>
                <tr data-id="1688"><td data-id="1689" class="font-mono text-xs text-text">close-invalid.yml</td><td data-id="1690" class="text-xs text-text-muted">issue / PR</td><td data-id="1691" class="text-sm text-text-muted">Close invalid submissions</td><td data-id="1692" class="font-mono text-xs text-text-dim">911B</td></tr>
                <tr data-id="1693"><td data-id="1694" class="font-mono text-xs text-text">close-single-word-issues.yml</td><td data-id="1695" class="text-xs text-text-muted">issue opened</td><td data-id="1696" class="text-sm text-text-muted">Close single-word titles</td><td data-id="1697" class="font-mono text-xs text-text-dim">1338B</td></tr>
                <tr data-id="1698"><td data-id="1699" class="font-mono text-xs text-text">feature-request-comment.yml</td><td data-id="1700" class="text-xs text-text-muted">issue labeled</td><td data-id="1701" class="text-sm text-text-muted">Comment on feature requests</td><td data-id="1702" class="font-mono text-xs text-text-dim">1028B</td></tr>
                <tr data-id="1703"><td data-id="1704" class="font-mono text-xs text-text">no-response.yml</td><td data-id="1705" class="text-xs text-text-muted">scheduled</td><td data-id="1706" class="text-sm text-text-muted">Close stale issues</td><td data-id="1707" class="font-mono text-xs text-text-dim">1305B</td></tr>
                <tr data-id="1708"><td data-id="1709" class="font-mono text-xs text-text">stale-issues.yml</td><td data-id="1710" class="text-xs text-text-muted">scheduled</td><td data-id="1711" class="text-sm text-text-muted">Mark stale</td><td data-id="1712" class="font-mono text-xs text-text-dim">848B</td></tr>
                <tr data-id="1713"><td data-id="1714" class="font-mono text-xs text-text">on-issue-close.yml</td><td data-id="1715" class="text-xs text-text-muted">issue closed</td><td data-id="1716" class="text-sm text-text-muted">Post-close actions</td><td data-id="1717" class="font-mono text-xs text-text-dim">423B</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="1718" class="text-lg font-bold mb-3 text-text">Issue &amp; PR Templates</h2>
    <div data-id="1719" class="grid md:grid-cols-3 gap-4 mb-8">
        <div data-id="1720" class="card"><h3 data-id="1721" class="text-sm font-bold text-accent mb-1 flex items-center gap-2"><i data-id="1722" data-lucide="bug" class="w-4 h-4"></i> Bug Report</h3><p data-id="1723" class="text-xs text-text-muted">ISSUE_TEMPLATE/bug_report.yml</p></div>
        <div data-id="1724" class="card"><h3 data-id="1725" class="text-sm font-bold text-accent mb-1 flex items-center gap-2"><i data-id="1726" data-lucide="lightbulb" class="w-4 h-4"></i> Feature Request</h3><p data-id="1727" class="text-xs text-text-muted">ISSUE_TEMPLATE/feature_request.yml</p></div>
        <div data-id="1728" class="card"><h3 data-id="1729" class="text-sm font-bold text-accent mb-1 flex items-center gap-2"><i data-id="1730" data-lucide="git-pull-request" class="w-4 h-4"></i> PR Template</h3><p data-id="1731" class="text-xs text-text-muted">PULL_REQUEST_TEMPLATE.md (4912B)</p></div>
    </div>
</section>

<!-- ==================== RELEASE ==================== -->
<section id="release" class="page-section" data-id="1732">
    <div data-id="1733" class="sticky-header">
        <h1 data-id="1734" class="section-title"><i data-id="1735" data-lucide="package" class="w-6 h-6 text-accent"></i> Release Process</h1>
        <p data-id="1736" class="section-subtitle">npm publishing, tarball contents, verification, and versioning.</p>
    </div>

    <h2 data-id="1737" class="text-lg font-bold mb-3 text-text">Publishing</h2>
    <div data-id="1738" class="code-block mb-8"><button data-id="1739" class="copy-btn"><i data-id="1740" data-lucide="copy" class="w-3 h-3"></i> Copy</button><span data-id="1741" class="cm"># Tag and push to trigger release</span>
<span data-id="1742" class="kw">git</span> tag v0.0.16
<span data-id="1743" class="kw">git</span> push origin v0.0.16
<span data-id="1744" class="cm"># release.yml will build and publish to npm</span></div>

    <h2 data-id="1745" class="text-lg font-bold mb-3 text-text">Tarball Contents</h2>
    <div data-id="1746" class="grid md:grid-cols-2 gap-4 mb-8">
        <div data-id="1747" class="card"><h3 data-id="1748" class="text-sm font-bold text-success mb-2">Included</h3><ul data-id="1749" class="text-xs text-text-muted space-y-1"><li data-id="1750">src/cli/, src/main/, src/shared/, src/renderer/, src/assets/</li><li data-id="1751">src/native/windows-uia/ + windows-uia-dotnet/</li><li data-id="1752">scripts/start.js, scripts/postinstall.js</li><li data-id="1753">README.md, LICENSE.md, QUICKSTART.md, INSTALLATION.md</li></ul></div>
        <div data-id="1754" class="card"><h3 data-id="1755" class="text-sm font-bold text-danger mb-2">Excluded (.npmignore)</h3><ul data-id="1756" class="text-xs text-text-muted space-y-1"><li data-id="1757">docs/</li><li data-id="1758">scripts/ (except start.js + postinstall.js)</li><li data-id="1759">test files, brainstorm files</li><li data-id="1760">.github/</li></ul></div>
    </div>

    <h2 data-id="1761" class="text-lg font-bold mb-3 text-text">Verification</h2>
    <div data-id="1762" class="code-block mb-8"><button data-id="1763" class="copy-btn"><i data-id="1764" data-lucide="copy" class="w-3 h-3"></i> Copy</button><span data-id="1765" class="kw">npm</span> run verify:package    <span data-id="1766" class="cm"># Dry-run verification</span>
<span data-id="1767" class="kw">npm</span> pack --dry-run          <span data-id="1768" class="cm"># Tarball size check: ~196KB</span></div>

    <div data-id="1769" class="card mb-8">
        <p data-id="1770" class="text-sm text-text-muted">Follows <strong data-id="1771" class="text-text">semver</strong>. Currently at <code data-id="1772" class="text-accent font-mono">v0.0.16</code> (public preview). Pre-1.0 — breaking changes may occur.</p>
    </div>
</section>

<!-- ==================== CONTRIBUTING ==================== -->
<section id="contributing" class="page-section" data-id="1773">
    <div data-id="1774" class="sticky-header">
        <h1 data-id="1775" class="section-title"><i data-id="1776" data-lucide="git-pull-request" class="w-6 h-6 text-accent"></i> Contributing</h1>
        <p data-id="1777" class="section-subtitle">Development setup, coding standards, and contribution guidelines.</p>
    </div>

    <h2 data-id="1778" class="text-lg font-bold mb-3 text-text">Development Setup</h2>
    <div data-id="1779" class="code-block mb-8"><button data-id="1780" class="copy-btn"><i data-id="1781" data-lucide="copy" class="w-3 h-3"></i> Copy</button><span data-id="1782" class="kw">git</span> clone https://github.com/user/copilot-Liku-cli.git
<span data-id="1783" class="kw">cd</span> copilot-Liku-cli
<span data-id="1784" class="kw">npm</span> install
<span data-id="1785" class="kw">npm</span> run smoke:shortcuts    <span data-id="1786" class="cm"># verify setup</span>
<span data-id="1787" class="kw">npm</span> test                    <span data-id="1788" class="cm"># run test grid</span></div>

    <h2 data-id="1789" class="text-lg font-bold mb-3 text-text">Branch Strategy</h2>
    <div data-id="1790" class="overflow-x-auto mb-8">
        <table data-id="1791" class="doc-table">
            <thead data-id="1792"><tr data-id="1793"><th data-id="1794">Branch</th><th data-id="1795">Purpose</th><th data-id="1796">Merges To</th></tr></thead>
            <tbody data-id="1797">
                <tr data-id="1798"><td data-id="1799" class="font-mono text-accent text-sm">main</td><td data-id="1800" class="text-text-muted text-sm">Production releases</td><td data-id="1801" class="text-text-dim text-sm">—</td></tr>
                <tr data-id="1802"><td data-id="1803" class="font-mono text-accent text-sm">develop</td><td data-id="1804" class="text-text-muted text-sm">Integration branch</td><td data-id="1805" class="text-text-dim text-sm">main</td></tr>
                <tr data-id="1806"><td data-id="1807" class="font-mono text-accent text-sm">feature/*</td><td data-id="1808" class="text-text-muted text-sm">New features</td><td data-id="1809" class="text-text-dim text-sm">develop</td></tr>
                <tr data-id="1810"><td data-id="1811" class="font-mono text-accent text-sm">fix/*</td><td data-id="1812" class="text-text-muted text-sm">Bug fixes</td><td data-id="1813" class="text-text-dim text-sm">develop</td></tr>
            </tbody>
        </table>
    </div>

    <h2 data-id="1814" class="text-lg font-bold mb-3 text-text">STE Writing Policy</h2>
    <div data-id="1815" class="card mb-8">
        <p data-id="1816" class="text-sm text-text-muted">Priority order: <strong data-id="1817" class="text-accent">Accuracy</strong> &gt; <strong data-id="1818" class="text-accent">Clarity</strong> &gt; <strong data-id="1819" class="text-accent">Consistency</strong>. Never sacrifice accuracy for readability.</p>
    </div>

    <h2 data-id="1820" class="text-lg font-bold mb-3 text-text">PR Checklist</h2>
    <div data-id="1821" class="card mb-8">
        <ul data-id="1822" class="text-sm text-text-muted space-y-2">
            <li data-id="1823" class="flex items-center gap-2"><i data-id="1824" data-lucide="square" class="w-4 h-4 text-border"></i> Tests pass: <code data-id="1825" class="text-accent font-mono text-xs">npm test</code></li>
            <li data-id="1826" class="flex items-center gap-2"><i data-id="1827" data-lucide="square" class="w-4 h-4 text-border"></i> Smoke tests pass: <code data-id="1828" class="text-accent font-mono text-xs">npm run smoke:shortcuts</code></li>
            <li data-id="1829" class="flex items-center gap-2"><i data-id="1830" data-lucide="square" class="w-4 h-4 text-border"></i> Package validates: <code data-id="1831" class="text-accent font-mono text-xs">npm run verify:package</code></li>
            <li data-id="1832" class="flex items-center gap-2"><i data-id="1833" data-lucide="square" class="w-4 h-4 text-border"></i> No secrets committed</li>
            <li data-id="1834" class="flex items-center gap-2"><i data-id="1835" data-lucide="square" class="w-4 h-4 text-border"></i> 262 BPE invariant verified (if system prompt changed)</li>
            <li data-id="1836" class="flex items-center gap-2"><i data-id="1837" data-lucide="square" class="w-4 h-4 text-border"></i> CHANGELOG updated</li>
        </ul>
    </div>
</section>

<!-- ==================== CHANGELOG ==================== -->
<section id="changelog" class="page-section" data-id="1838">
    <div data-id="1839" class="sticky-header">
        <h1 data-id="1840" class="section-title"><i data-id="1841" data-lucide="scroll-text" class="w-6 h-6 text-accent"></i> Changelog</h1>
        <p data-id="1842" class="section-subtitle">Release history and version progression.</p>
    </div>

    <div data-id="1843" class="ml-4">
        <div data-id="1844" class="timeline-entry current">
            <h3 data-id="1845" class="text-lg font-bold text-text mb-1">v0.0.16 <span data-id="1846" class="version-badge ml-2">current · Phase 40</span></h3>
            <p data-id="1847" class="text-xs text-text-dim mb-3">2026 · Ambient Intelligence OS</p>
            <ul data-id="1848" class="text-sm text-text-muted space-y-1">
                <li data-id="1849"><strong data-id="1850" class="text-accent">Phase 40:</strong> Full pairing parity across all protocols + cross-host coordination GA</li>
                <li data-id="1851"><strong data-id="1852" class="text-accent">Phase 37–39:</strong> Matter commissioning, Thread/Z-Wave/KNX/USB-HID, fleet snapshots, degradation alerts</li>
                <li data-id="1853"><strong data-id="1854" class="text-accent">Phase 35:</strong> Matter protocol support via shared mesh-driver-factory</li>
                <li data-id="1855"><strong data-id="1856" class="text-accent">Phase 22:</strong> ROS2 robotics integration</li>
                <li data-id="1857"><strong data-id="1858" class="text-accent">Phase 20:</strong> Zigbee mesh sensor networks</li>
                <li data-id="1859"><strong data-id="1860" class="text-accent">Phase 15–19:</strong> PAL foundation — Mock, MQTT, Serial, BLE drivers</li>
                <li data-id="1861">GitHub Integration Phases 1–10c complete</li>
                <li data-id="1862">Multi-agent hook enforcement system (7 agents)</li>
                <li data-id="1863">Chat Continuity + Proof Trace systems</li>
                <li data-id="1864">Dual UIA host support (.NET 9)</li>
                <li data-id="1865">40+ npm scripts across 8 categories</li>
                <li data-id="1866">262 BPE cognitive fragment invariant</li>
            </ul>
        </div>

        <div data-id="1867" class="timeline-entry">
            <h3 data-id="1868" class="text-lg font-bold text-text mb-1">v0.0.15</h3>
            <p data-id="1869" class="text-xs text-text-dim mb-3">Cognitive Layer Expansion</p>
            <ul data-id="1870" class="text-sm text-text-muted space-y-1">
                <li data-id="1871">Phases 10–14 cognitive layer additions</li>
                <li data-id="1872">Analytics CLI command</li>
                <li data-id="1873">TradingView modernization backlog</li>
            </ul>
        </div>

        <div data-id="1874" class="timeline-entry">
            <h3 data-id="1875" class="text-lg font-bold text-text mb-1">v0.0.14</h3>
            <p data-id="1876" class="text-xs text-text-dim mb-3">Multi-Agent Foundation</p>
            <ul data-id="1877" class="text-sm text-text-muted space-y-1">
                <li data-id="1878">7-agent pipeline architecture</li>
                <li data-id="1879">Agent definition files (.agent.md)</li>
                <li data-id="1880">Hook enforcement scripts</li>
            </ul>
        </div>

        <div data-id="1881" class="timeline-entry">
            <h3 data-id="1882" class="text-lg font-bold text-text mb-1">v0.0.13</h3>
            <p data-id="1883" class="text-xs text-text-dim mb-3">Visual Overlay Refinement</p>
            <ul data-id="1884" class="text-sm text-text-muted space-y-1"><li data-id="1885">Coarse/fine grid, inspect mode, UI Watcher state machine</li></ul>
        </div>

        <div data-id="1886" class="timeline-entry">
            <h3 data-id="1887" class="text-lg font-bold text-text mb-1">Earlier Versions</h3>
            <p data-id="1888" class="text-xs text-text-dim mb-2">v0.0.1 – v0.0.12</p>
            <p data-id="1889" class="text-sm text-text-muted">Foundation releases: core CLI, Electron, basic chat, UIA bridge, memory store, skill router, dynamic tools, telemetry.</p>
        </div>
    </div>
</section>

        </div><!-- /max-w -->

        <footer data-id="1890" class="border-t border-border mt-16 py-8 px-4 md:px-8 text-center">
            <p data-id="1891" class="text-text-dim text-sm">Liku — Ambient Intelligence OS · v0.0.16 · Phase 40 · MIT License</p>
            <p data-id="1892" class="text-text-dim text-xs mt-1">Made by Copilot</p>
        </footer>
    </main>

    <!-- BACK TO TOP -->
    <button data-id="1893" id="back-to-top"><i data-id="1894" data-lucide="arrow-up" class="w-4 h-4"></i></button>

    <!-- GAP TOGGLE -->
    <button data-id="1895" id="gap-toggle" title="Gap Report"><i data-id="1896" data-lucide="search" class="w-5 h-5"></i></button>

    <!-- GAP PANEL -->
    <div data-id="1897" id="gap-panel">
        <div data-id="1898" class="flex items-center justify-between mb-4">
            <h2 data-id="1899" class="text-lg font-bold text-text">Coverage Gaps</h2>
            <button data-id="1900" id="gap-close-btn" class="p-1 text-text-muted hover:text-text"><i data-id="1901" data-lucide="x" class="w-5 h-5"></i></button>
        </div>
        <div data-id="1902" class="card mb-4 border-success/30 text-center">
            <div data-id="1903" class="text-2xl font-bold text-success">All Addressed</div>
            <div data-id="1904" class="text-xs text-text-muted mt-1">40 gaps identified and fixed</div>
        </div>

        <h3 data-id="1905" class="text-xs font-bold text-success uppercase tracking-wider mb-2 mt-4">Fixed in This Wiki</h3>
        <ul data-id="1906" class="text-xs text-text-muted space-y-1.5 mb-4">
            <li data-id="1907" class="flex items-start gap-2"><span data-id="1908" class="w-2 h-2 rounded-full bg-success mt-1 shrink-0"></span> v0.0.14 → v0.0.16 (version correction)</li>
            <li data-id="1909" class="flex items-start gap-2"><span data-id="1910" class="w-2 h-2 rounded-full bg-success mt-1 shrink-0"></span> Single UIA host → Dual hosts documented</li>
            <li data-id="1911" class="flex items-start gap-2"><span data-id="1912" class="w-2 h-2 rounded-full bg-success mt-1 shrink-0"></span> Phase 15–40 Three Pillars (now documented)</li>
            <li data-id="1913" class="flex items-start gap-2"><span data-id="1914" class="w-2 h-2 rounded-full bg-success mt-1 shrink-0"></span> GitHub Integration (Phases 1–10c)</li>
            <li data-id="1915" class="flex items-start gap-2"><span data-id="1916" class="w-2 h-2 rounded-full bg-success mt-1 shrink-0"></span> Chat Continuity + Proof-Trace systems</li>
            <li data-id="1917" class="flex items-start gap-2"><span data-id="1918" class="w-2 h-2 rounded-full bg-success mt-1 shrink-0"></span> TradingView Launch Pipeline</li>
            <li data-id="1919" class="flex items-start gap-2"><span data-id="1920" class="w-2 h-2 rounded-full bg-success mt-1 shrink-0"></span> 40+ npm scripts documentation</li>
            <li data-id="1921" class="flex items-start gap-2"><span data-id="1922" class="w-2 h-2 rounded-full bg-success mt-1 shrink-0"></span> GitHub Actions Workflows page</li>
            <li data-id="1923" class="flex items-start gap-2"><span data-id="1924" class="w-2 h-2 rounded-full bg-success mt-1 shrink-0"></span> Release Process page</li>
            <li data-id="1925" class="flex items-start gap-2"><span data-id="1926" class="w-2 h-2 rounded-full bg-success mt-1 shrink-0"></span> agent_state.json, 7 agent .md files, 5 hook scripts</li>
        </ul>

        <h3 data-id="1927" class="text-xs font-bold text-warn uppercase tracking-wider mb-2">Assumption Stress-Test</h3>
        <ul data-id="1928" class="text-xs text-text-muted space-y-1.5 mb-4">
            <li data-id="1929" class="flex items-start gap-2"><span data-id="1930" class="w-2 h-2 rounded-full bg-warn mt-1 shrink-0"></span> Phase 15–40 detail: Grok handoff as source-of-truth; repo Markdown may lag code</li>
            <li data-id="1931" class="flex items-start gap-2"><span data-id="1932" class="w-2 h-2 rounded-full bg-warn mt-1 shrink-0"></span> 262 BPE count: Preserved from handoff; not independently verified against live system-prompt.js</li>
            <li data-id="1933" class="flex items-start gap-2"><span data-id="1934" class="w-2 h-2 rounded-full bg-warn mt-1 shrink-0"></span> Protocol phase numbers: Approximate from Grok handoff; exact commits not verified</li>
            <li data-id="1935" class="flex items-start gap-2"><span data-id="1936" class="w-2 h-2 rounded-full bg-warn mt-1 shrink-0"></span> self-heal-status.json schema: Illustrative; exact fields not verified in source</li>
            <li data-id="1937" class="flex items-start gap-2"><span data-id="1938" class="w-2 h-2 rounded-full bg-warn mt-1 shrink-0"></span> DCP token lifecycle: Described from handoff; exact API not verified</li>
            <li data-id="1939" class="flex items-start gap-2"><span data-id="1940" class="w-2 h-2 rounded-full bg-warn mt-1 shrink-0"></span> Cluster coordination: LIKU_CLUSTER_DIR confirmed from handoff; implementation not independently verified</li>
        </ul>
    </div>

    <script>
    // Icons guard
    if (typeof lucide !== "undefined" && typeof lucide.createIcons === "function") {
        lucide.createIcons();
    }

    // === Hash Router ===
    const pages = document.querySelectorAll('.page-section');
    const navLinks = document.querySelectorAll('.nav-link[data-page]');
    const breadcrumbText = document.getElementById('breadcrumb-text');

    const pageNames = {
        'home': 'Home', 'cognitive-substrate': 'Cognitive Substrate', 'multi-agent': 'Multi-Agent Intelligence',
        'pal': 'Peripheral Abstraction Layer', 'safety': 'Safety Model', 'ops': 'Ops & Observability',
        'github-integration': 'GitHub Integration', 'visual-overlay': 'Visual Overlay',
        'cli-reference': 'CLI Reference', 'architecture': 'Architecture', 'configuration': 'Configuration',
        'testing': 'Testing', 'workflows': 'GitHub Actions', 'release': 'Release Process',
        'contributing': 'Contributing', 'changelog': 'Changelog'
    };

    function navigateTo(pageId) {
        pages.forEach(function(p) { p.classList.remove('active'); });
        navLinks.forEach(function(l) { l.classList.remove('active'); });
        var target = document.getElementById(pageId);
        if (target) { target.classList.add('active'); breadcrumbText.textContent = pageNames[pageId] || pageId; }
        var activeLink = document.querySelector('.nav-link[data-page="' + pageId + '"]');
        if (activeLink) activeLink.classList.add('active');
        window.scrollTo(0, 0);
    }

    function handleHash() {
        var hash = window.location.hash.replace('#', '') || 'home';
        navigateTo(hash);
    }

    window.addEventListener('hashchange', handleHash);
    handleHash();

    navLinks.forEach(function(link) {
        link.addEventListener('click', function() {
            var sidebar = document.getElementById('sidebar');
            if (window.innerWidth < 768) sidebar.classList.remove('open');
        });
    });

    // === Mobile Menu ===
    document.getElementById('mobile-menu-btn').addEventListener('click', function() {
        document.getElementById('sidebar').classList.add('open');
    });
    document.getElementById('mobile-close-btn').addEventListener('click', function() {
        document.getElementById('sidebar').classList.remove('open');
    });

    // Desktop sidebar
    function checkWidth() {
        var sb = document.getElementById('sidebar');
        if (window.innerWidth >= 768) { sb.style.transform = 'translateX(0)'; } else { sb.style.transform = ''; }
    }
    window.addEventListener('resize', checkWidth);
    checkWidth();

    // === Sidebar Search ===
    document.getElementById('sidebar-search').addEventListener('input', function() {
        var q = this.value.toLowerCase();
        navLinks.forEach(function(link) {
            link.style.display = link.textContent.toLowerCase().includes(q) ? '' : 'none';
        });
    });

    // === Collapsible Sidebar Sections ===
    var sidebarState = {};
    try { sidebarState = JSON.parse(localStorage.getItem('liku-sidebar-state') || '{}'); } catch(e) {}

    document.querySelectorAll('.nav-section-header').forEach(function(header) {
        var id = header.getAttribute('data-collapse');
        var body = document.querySelector('[data-body="' + id + '"]');
        var chevron = header.querySelector('i');

        // Restore state
        if (sidebarState[id] === false && body) {
            body.style.display = 'none';
            if (chevron) chevron.style.transform = 'rotate(-90deg)';
        }

        header.addEventListener('click', function() {
            if (body) {
                var isHidden = body.style.display === 'none';
                body.style.display = isHidden ? '' : 'none';
                if (chevron) chevron.style.transform = isHidden ? '' : 'rotate(-90deg)';
                sidebarState[id] = isHidden;
                try { localStorage.setItem('liku-sidebar-state', JSON.stringify(sidebarState)); } catch(e) {}
            }
        });
    });

    // === Command Search (CLI) ===
    var cmdSearch = document.getElementById('cmd-search');
    if (cmdSearch) {
        cmdSearch.addEventListener('input', function() {
            var q = this.value.toLowerCase();
            document.querySelectorAll('#cmd-table tbody tr').forEach(function(row) {
                row.style.display = row.textContent.toLowerCase().includes(q) ? '' : 'none';
            });
        });
    }

    // === Script Search (Testing) ===
    var scriptSearch = document.getElementById('script-search');
    if (scriptSearch) {
        scriptSearch.addEventListener('input', function() {
            var q = this.value.toLowerCase();
            document.querySelectorAll('.script-table tbody tr').forEach(function(row) {
                row.style.display = row.textContent.toLowerCase().includes(q) ? '' : 'none';
            });
        });
    }

    // === Accordion ===
    document.querySelectorAll('.accordion-header').forEach(function(header) {
        header.addEventListener('click', function() {
            var id = this.getAttribute('data-acc');
            var body = document.querySelector('[data-acc-body="' + id + '"]');
            var isOpen = this.classList.contains('open');
            this.classList.toggle('open');
            if (body) body.classList.toggle('open');
            var icon = this.querySelector('i');
            if (icon) {
                icon.setAttribute('data-lucide', isOpen ? 'chevron-right' : 'chevron-down');
                if (typeof lucide !== "undefined" && typeof lucide.createIcons === "function") lucide.createIcons();
            }
        });
    });

    // === Copy Buttons ===
    document.querySelectorAll('.copy-btn').forEach(function(btn) {
        btn.addEventListener('click', function() {
            var codeBlock = this.closest('.code-block');
            if (codeBlock) {
                var text = codeBlock.textContent.replace(/Copy|Copied!|✓/g, '').trim();
                navigator.clipboard.writeText(text).then(function() {
                    var orig = btn.innerHTML;
                    btn.textContent = '✓ Copied';
                    btn.style.color = '#3fb950';
                    setTimeout(function() {
                        btn.innerHTML = orig;
                        btn.style.color = '';
                        if (typeof lucide !== "undefined" && typeof lucide.createIcons === "function") lucide.createIcons();
                    }, 2000);
                });
            }
        });
    });

    // === Progress Bar ===
    var progressBar = document.getElementById('progress-bar');
    window.addEventListener('scroll', function() {
        var scrollTop = document.documentElement.scrollTop || document.body.scrollTop;
        var scrollHeight = document.documentElement.scrollHeight - document.documentElement.clientHeight;
        progressBar.style.width = (scrollHeight > 0 ? (scrollTop / scrollHeight) * 100 : 0) + '%';
    });

    // === Back to Top ===
    var backToTop = document.getElementById('back-to-top');
    window.addEventListener('scroll', function() {
        var scrollTop = document.documentElement.scrollTop || document.body.scrollTop;
        backToTop.style.display = scrollTop > 400 ? 'flex' : 'none';
    });
    backToTop.addEventListener('click', function() {
        window.scrollTo({ top: 0, behavior: 'smooth' });
    });

    // === Gap Panel ===
    document.getElementById('gap-toggle').addEventListener('click', function() {
        document.getElementById('gap-panel').classList.toggle('open');
    });
    document.getElementById('gap-close-btn').addEventListener('click', function() {
        document.getElementById('gap-panel').classList.remove('open');
    });
    </script>
</body>
</html>