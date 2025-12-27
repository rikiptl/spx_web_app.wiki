
<html>
<body>
<!--StartFragment--><p data-start="138" data-end="243">It documents <strong data-start="151" data-end="186">everything you’ve already built</strong>, without changing design or logic, and clearly explains:</p>
<p data-start="245" data-end="387">• Architecture<br data-start="259" data-end="262">
• API endpoints<br data-start="277" data-end="280">
• UI pages<br data-start="290" data-end="293">
• Max-Change logic<br data-start="311" data-end="314">
• Chart support<br data-start="329" data-end="332">
• Deployment<br data-start="344" data-end="347">
• Known limitations<br data-start="366" data-end="369">
• Future roadmap</p>
<hr data-start="389" data-end="392">
<h1 data-start="394" data-end="428">📊 GEX Dashboard – Documentation</h1>
<h2 data-start="430" data-end="441">Overview</h2>
<p data-start="443" data-end="541">This project is a <strong data-start="461" data-end="518">real-time GEX (Gamma Exposure) visualization platform</strong> for SPX that combines:</p>
<ul data-start="543" data-end="724">
<li data-start="543" data-end="577">
<p data-start="545" data-end="577">Options-derived market structure</p>
</li>
<li data-start="578" data-end="618">
<p data-start="580" data-end="618">Strike-level OI &amp; volume visualization</p>
</li>
<li data-start="619" data-end="641">
<p data-start="621" data-end="641">Max-change detection</p>
</li>
<li data-start="642" data-end="665">
<p data-start="644" data-end="665">Landscape (flow) view</p>
</li>
<li data-start="666" data-end="682">
<p data-start="668" data-end="682">Dashboard view</p>
</li>
<li data-start="683" data-end="724">
<p data-start="685" data-end="724">Chart view with TradingView integration</p>
</li>
</ul>
<p data-start="726" data-end="747">It is designed to be:</p>
<ul data-start="748" data-end="815">
<li data-start="748" data-end="754">
<p data-start="750" data-end="754">Fast</p>
</li>
<li data-start="755" data-end="770">
<p data-start="757" data-end="770">API-efficient</p>
</li>
<li data-start="771" data-end="789">
<p data-start="773" data-end="789">Read-only (safe)</p>
</li>
<li data-start="790" data-end="815">
<p data-start="792" data-end="815">Extendable for AI later</p>
</li>
</ul>
<hr data-start="817" data-end="820">
<h2 data-start="822" data-end="845">📁 Project Structure</h2>
<pre class="overflow-visible! px-0!" data-start="847" data-end="1195"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>ironcondor/
├── gex_web.py              </span><span><span class="hljs-comment"># Backend API (FastAPI)</span></span><span>
├── </span><span><span class="hljs-keyword">static</span></span><span>/
│   ├── index.html          </span><span><span class="hljs-comment"># Dashboard UI</span></span><span>
│   ├── landscape.html      </span><span><span class="hljs-comment"># Strike ladder / flow view</span></span><span>
│   └── chart.html          </span><span><span class="hljs-comment"># TradingView + GEX overlay</span></span><span>
├── </span><span><span class="hljs-keyword">data</span></span><span>/
│   └── cache/              </span><span><span class="hljs-comment"># In-memory / rolling cache</span></span><span>
├── logs/
│   └── gex_mvp.log
└── README.md
</span></span></code></div></div></pre>
<hr data-start="1197" data-end="1200">
<h2 data-start="1202" data-end="1224">🚀 How the App Runs</h2>
<h3 data-start="1226" data-end="1242">Start Server</h3>
<pre class="overflow-visible! px-0!" data-start="1243" data-end="1381"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>fuser -k 8787/tcp || </span><span><span class="hljs-literal">true</span></span><span>
</span><span><span class="hljs-built_in">nohup</span></span><span> python -m uvicorn gex_web:app \
  --host 0.0.0.0 \
  --port 8787 \
  &gt; /tmp/gex_mvp.log 2&gt;&amp;1 &amp;
</span></span></code></div></div></pre>
<h3 data-start="1383" data-end="1399">Access Pages</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Page | URL
-- | --
Dashboard | /static/index.html
Landscape | /landscape
Chart | /chart
API Root | /api/mvp

</div></div>
<hr data-start="4586" data-end="4589">
<h2 data-start="4591" data-end="4614">🧠 Design Philosophy</h2>
<ul data-start="4616" data-end="4739">
<li data-start="4616" data-end="4636">
<p data-start="4618" data-end="4636"><strong data-start="4618" data-end="4636">No predictions</strong></p>
</li>
<li data-start="4637" data-end="4653">
<p data-start="4639" data-end="4653"><strong data-start="4639" data-end="4653">No signals</strong></p>
</li>
<li data-start="4654" data-end="4675">
<p data-start="4656" data-end="4675"><strong data-start="4656" data-end="4675">No trade advice</strong></p>
</li>
<li data-start="4676" data-end="4699">
<p data-start="4678" data-end="4699">Only structure &amp; flow</p>
</li>
<li data-start="4700" data-end="4739">
<p data-start="4702" data-end="4739">Human decision layer stays in control</p>
</li>
</ul>
<hr data-start="4741" data-end="4744">
<h2 data-start="4746" data-end="4759">🛣 Roadmap</h2>
<h3 data-start="4761" data-end="4779">Phase 1 (Done)</h3>
<p data-start="4780" data-end="4852">✔ GEX engine<br data-start="4792" data-end="4795">
✔ Landscape<br data-start="4806" data-end="4809">
✔ Dashboard<br data-start="4820" data-end="4823">
✔ Max change<br data-start="4835" data-end="4838">
✔ Chart page</p>
<h3 data-start="4854" data-end="4875">Phase 2 (Planned)</h3>
<p data-start="4876" data-end="4962">⬜ Unusual volume detection<br data-start="4902" data-end="4905">
⬜ Strike clustering<br data-start="4924" data-end="4927">
⬜ Heatmap overlay<br data-start="4944" data-end="4947">
⬜ Alert rules</p>
<h3 data-start="4964" data-end="4986">Phase 3 (Optional)</h3>
<p data-start="4987" data-end="5055">⬜ AI explanation layer<br data-start="5009" data-end="5012">
⬜ Narrative summary<br data-start="5031" data-end="5034">
⬜ Historical replay</p>
<hr data-start="5057" data-end="5060">
<h2 data-start="5062" data-end="5075">🧩 Summary</h2>
<p data-start="5077" data-end="5102">This system now provides:</p>
<p data-start="5104" data-end="5249">✔ Institutional-style GEX visibility<br data-start="5140" data-end="5143">
✔ Strike-level pressure mapping<br data-start="5174" data-end="5177">
✔ Real-time flow shifts<br data-start="5200" data-end="5203">
✔ Clean, fast UI<br data-start="5219" data-end="5222">
✔ Expandable architecture</p>
<p data-start="5251" data-end="5334">You now have a <strong data-start="5266" data-end="5313">foundation comparable to GEXBot / SpotGamma</strong> — with full control.</p>
<!--EndFragment-->
</body>
</html>