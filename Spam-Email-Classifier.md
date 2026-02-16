<html>
<body>
<!--StartFragment--><h1 data-start="383" data-end="436">📧 Spam Email Classifier (Flask + FIND-S Algorithm)</h1>
<h2 data-start="438" data-end="452">📌 Overview</h2>
<p data-start="454" data-end="676">The <strong data-start="458" data-end="483">Spam Email Classifier</strong> is a simple web-based machine learning application built using <strong data-start="547" data-end="563">Python Flask</strong> and the <strong data-start="572" data-end="592">FIND-S algorithm</strong>.<br data-start="593" data-end="596">
It predicts whether an email is <strong data-start="628" data-end="636">Spam</strong> or <strong data-start="640" data-end="652">Not Spam</strong> based on four features:</p>
<img width="1909" height="1199" alt="image" src="https://github.com/user-attachments/assets/bd8e28a8-c655-418f-9745-6b12632f9e8d" />

<ul data-start="678" data-end="755">
<li data-start="678" data-end="699">
<p data-start="680" data-end="699">Promotional Words</p>
</li>
<li data-start="700" data-end="720">
<p data-start="702" data-end="720">Suspicious Links</p>
</li>
<li data-start="721" data-end="737">
<p data-start="723" data-end="737">Known Sender</p>
</li>
<li data-start="738" data-end="755">
<p data-start="740" data-end="755">All Caps Text</p>
</li>
</ul>
<p data-start="757" data-end="881">The system uses a small training dataset (<code data-start="799" data-end="811">emails.csv</code>) and learns a hypothesis using the FIND-S concept learning algorithm.</p>
<hr data-start="883" data-end="886">
<h2 data-start="888" data-end="902">🚀 Features</h2>
<ul data-start="904" data-end="1196">
<li data-start="904" data-end="953">
<p data-start="906" data-end="953">Web-based user interface using Flask and HTML</p>
</li>
<li data-start="954" data-end="1000">
<p data-start="956" data-end="1000">Uses FIND-S algorithm for concept learning</p>
</li>
<li data-start="1001" data-end="1039">
<p data-start="1003" data-end="1039">Takes user input through dropdowns</p>
</li>
<li data-start="1040" data-end="1087">
<p data-start="1042" data-end="1087">Predicts <strong data-start="1051" data-end="1059">Spam</strong> or <strong data-start="1063" data-end="1075">Not Spam</strong> instantly</p>
</li>
<li data-start="1088" data-end="1135">
<p data-start="1090" data-end="1135">Simple, lightweight, and easy to understand</p>
</li>
<li data-start="1136" data-end="1196">
<p data-start="1138" data-end="1196">Good for learning <strong data-start="1156" data-end="1196">Machine Learning + Flask integration</strong></p>
</li>
</ul>
<hr data-start="1198" data-end="1201">
<h2 data-start="1203" data-end="1240">🧠 Machine Learning Algorithm Used</h2>
<h3 data-start="1242" data-end="1262">FIND-S Algorithm</h3>
<p data-start="1264" data-end="1312">FIND-S is a <strong data-start="1276" data-end="1306">concept learning algorithm</strong> that:</p>
<ul data-start="1314" data-end="1550">
<li data-start="1314" data-end="1380">
<p data-start="1316" data-end="1380">Learns the <strong data-start="1327" data-end="1355">most specific hypothesis</strong> from positive examples</p>
</li>
<li data-start="1381" data-end="1410">
<p data-start="1383" data-end="1410">Ignores negative examples</p>
</li>
<li data-start="1411" data-end="1482">
<p data-start="1413" data-end="1482">Updates the hypothesis only when it finds a positive (Spam) example</p>
</li>
<li data-start="1483" data-end="1550">
<p data-start="1485" data-end="1490">Uses:</p>
<ul data-start="1493" data-end="1550">
<li data-start="1493" data-end="1511">
<p data-start="1495" data-end="1511"><code data-start="1495" data-end="1498">Ø</code> for no value</p>
</li>
<li data-start="1514" data-end="1550">
<p data-start="1516" data-end="1550"><code data-start="1516" data-end="1519">?</code> for any value (generalization)</p>
</li>
</ul>
</li>
</ul>
<p data-start="1552" data-end="1568">In this project:</p>
<ul data-start="1569" data-end="1697">
<li data-start="1569" data-end="1634">
<p data-start="1571" data-end="1634">Only emails labeled <strong data-start="1591" data-end="1599">Spam</strong> are used to train the hypothesis</p>
</li>
<li data-start="1635" data-end="1697">
<p data-start="1637" data-end="1697">The learned hypothesis is then used to classify new inputs</p>
</li>
</ul>
<hr data-start="1699" data-end="1702">
<h2 data-start="1704" data-end="1727">📂 Project Structure</h2>
<pre class="overflow-visible! px-0!" data-start="1729" data-end="1997"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Spam-Email-Classifier/
│
├── app.py            </span><span><span class="hljs-meta"># Flask application</span></span><span>
├── finds.py          </span><span><span class="hljs-meta"># FIND-S algorithm implementation</span></span><span>
├── emails.csv        </span><span><span class="hljs-meta"># Training dataset</span></span><span>
├── templates/
│   └── index.html    </span><span><span class="hljs-meta"># Frontend UI</span></span><span>
└── </span><span><span class="hljs-keyword">static</span></span><span>/           </span><span><span class="hljs-meta"># CSS / assets (<span class="hljs-keyword">if</span></span></span><span> any)
</span></span></code></div></div></pre>
<hr data-start="1999" data-end="2002">
<h2 data-start="2004" data-end="2045">🗃️ Dataset Description (<code data-start="2032" data-end="2044">emails.csv</code>)</h2>
<p data-start="2047" data-end="2090">The dataset contains the following columns:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Column Name | Description
-- | --
Email | Email ID
PromotionalWords | Yes / No
SuspiciousLinks | Yes / No
KnownSender | Yes / No
AllCaps | Yes / No
Class | Spam / Not Spam

</div></div>
<h3 data-start="2589" data-end="2605">Sample Data:</h3>
<pre class="overflow-visible! px-0!" data-start="2607" data-end="2710"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>E1,Yes,Yes,</span><span><span class="hljs-keyword">No</span></span><span>,Yes,Spam
E2,Yes,</span><span><span class="hljs-keyword">No</span></span><span>,</span><span><span class="hljs-keyword">No</span></span><span>,Yes,Spam
E3,</span><span><span class="hljs-keyword">No</span></span><span>,</span><span><span class="hljs-keyword">No</span></span><span>,Yes,</span><span><span class="hljs-keyword">No</span></span><span>,</span><span><span class="hljs-keyword">Not</span></span><span> Spam
E4,</span><span><span class="hljs-keyword">No</span></span><span>,Yes,Yes,</span><span><span class="hljs-keyword">No</span></span><span>,</span><span><span class="hljs-keyword">Not</span></span><span> Spam
</span></span></code></div></div></pre>
<hr data-start="2712" data-end="2715">
<h2 data-start="2717" data-end="2743">⚙️ How the System Works</h2>
<ol data-start="2745" data-end="3099">
<li data-start="2745" data-end="2808">
<p data-start="2748" data-end="2808">The Flask app starts and trains the model using <code data-start="2796" data-end="2808">emails.csv</code></p>
</li>
<li data-start="2809" data-end="2859">
<p data-start="2812" data-end="2859">The FIND-S algorithm generates a <strong data-start="2845" data-end="2859">hypothesis</strong></p>
</li>
<li data-start="2860" data-end="2982">
<p data-start="2863" data-end="2905">The user selects values from the web form:</p>
<ul data-start="2909" data-end="2982">
<li data-start="2909" data-end="2928">
<p data-start="2911" data-end="2928">Promotional Words</p>
</li>
<li data-start="2932" data-end="2950">
<p data-start="2934" data-end="2950">Suspicious Links</p>
</li>
<li data-start="2954" data-end="2968">
<p data-start="2956" data-end="2968">Known Sender</p>
</li>
<li data-start="2972" data-end="2982">
<p data-start="2974" data-end="2982">All Caps</p>
</li>
</ul>
</li>
<li data-start="2983" data-end="3035">
<p data-start="2986" data-end="3035">The input is compared with the learned hypothesis</p>
</li>
<li data-start="3036" data-end="3099">
<p data-start="3039" data-end="3058">The system outputs:</p>
<ul data-start="3062" data-end="3099">
<li data-start="3062" data-end="3079">
<p data-start="3064" data-end="3079">✅ <strong data-start="3066" data-end="3074">Spam</strong> or</p>
</li>
<li data-start="3083" data-end="3099">
<p data-start="3085" data-end="3099">❌ <strong data-start="3087" data-end="3099">Not Spam</strong></p>
</li>
</ul>
</li>
</ol>
<hr data-start="3101" data-end="3104">
<h2 data-start="3106" data-end="3126">🖥️ Web Interface</h2>
<p data-start="3128" data-end="3151">The UI allows users to:</p>
<ul data-start="3153" data-end="3266">
<li data-start="3153" data-end="3192">
<p data-start="3155" data-end="3192">Select options using dropdown menus</p>
</li>
<li data-start="3193" data-end="3221">
<p data-start="3195" data-end="3221">Click <strong data-start="3201" data-end="3212">Predict</strong> button</p>
</li>
<li data-start="3222" data-end="3266">
<p data-start="3224" data-end="3266">Instantly see the result (Spam / Not Spam)</p>
</li>
</ul>
<p data-start="3268" data-end="3297">The interface is built using:</p>
<ul data-start="3298" data-end="3337">
<li data-start="3298" data-end="3304">
<p data-start="3300" data-end="3304">HTML</p>
</li>
<li data-start="3305" data-end="3310">
<p data-start="3307" data-end="3310">CSS</p>
</li>
<li data-start="3311" data-end="3337">
<p data-start="3313" data-end="3337">Flask Templates (Jinja2)</p>
</li>
</ul>
<hr data-start="3339" data-end="3342">
<h2 data-start="3344" data-end="3363">🧩 Backend Logic</h2>
<h3 data-start="3365" data-end="3406">1. Training the Model (<code data-start="3392" data-end="3405">train_finds</code>)</h3>
<ul data-start="3408" data-end="3622">
<li data-start="3408" data-end="3443">
<p data-start="3410" data-end="3443">Reads the CSV file using Pandas</p>
</li>
<li data-start="3444" data-end="3474">
<p data-start="3446" data-end="3474">Removes the <code data-start="3458" data-end="3465">Email</code> column</p>
</li>
<li data-start="3475" data-end="3514">
<p data-start="3477" data-end="3514">Initializes the hypothesis with <code data-start="3509" data-end="3512">Ø</code></p>
</li>
<li data-start="3515" data-end="3573">
<p data-start="3517" data-end="3573">Updates hypothesis only for rows with <strong data-start="3555" data-end="3571">Class = Spam</strong></p>
</li>
<li data-start="3574" data-end="3622">
<p data-start="3576" data-end="3622">Generalizes attributes using <code data-start="3605" data-end="3608">?</code> when needed</p>
</li>
</ul>
<h3 data-start="3624" data-end="3653">2. Prediction (<code data-start="3643" data-end="3652">predict</code>)</h3>
<ul data-start="3655" data-end="3771">
<li data-start="3655" data-end="3698">
<p data-start="3657" data-end="3698">Compares user input with the hypothesis</p>
</li>
<li data-start="3699" data-end="3745">
<p data-start="3701" data-end="3745">If any attribute mismatches → <strong data-start="3731" data-end="3743">Not Spam</strong></p>
</li>
<li data-start="3746" data-end="3771">
<p data-start="3748" data-end="3771">If all match → <strong data-start="3763" data-end="3771">Spam</strong></p></li></ul><!--EndFragment-->
</body>
</html>
