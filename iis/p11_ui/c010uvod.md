# Motivace

- ***prezentace dat uživateli, interakce s uživatelem***

<br>

<div class="block-center">
  <img src="assets/motivace-architektura.png" alt="Produkční prostředí, back-end, front-end" style="width: 85%">
</div>

---

# Problém

<div class="block-center">
  <img src="assets/tufte-problem.png" alt="Ideas, time, ink, space" style="height: 600px">
</div>

<div style="display: flex; justify-content: space-around; margin-top: 2rem; font-size: 2.6rem; text-align: center;">
  <div><em><strong>velké množství</strong></em><br>dat/informací</div>
  <div><em><strong>malý prostor</strong></em><br>(obrazovka)</div>
  <div><em><strong>omezený čas</strong></em><br>na vnímání a pochopení</div>
</div>

<span class="note"><a href="https://books.google.cz/books?id=qmjNngEACAAJ">Tufte E.: The visual display of quantitative information, 2001</a></span>

---

# Cíl

<div class="img-right">
  <img src="assets/cil-uzivatel.jpg" alt="Uživatel u počítače" style="width: 560px">
</div>

- dokázat uživateli ***poskytnout*** potřebné informace
  - v *dostatečném* množství
  - na *omezeném* prostoru (rozlišení displeje)
  - v *omezeném* čase
  - ve *srozumitelné* formě

<br>

- umožnit uživateli ***zadávat a aktualizovat*** informace
  - *přívětivě* -- rychle, efektivně, bez velké námahy, ...

---

# Informace vs. data

- informace v ***digitální formě***, která může být ***přenášena a zpracovávána*** <span class="grey">[Merriam-Webster]</span>
- hodnoty, údaje, fakta různých datových typů
- reprezentace nějaké skutečnosti

<br>

<div class="block-center">
  <img src="assets/pocasi.png" alt="Předpověď počasí" style="width: 85%">
</div>

<span class="note"><a href="https://www.foreca.com/">https://www.foreca.com/</a></span>

---

# Transformace dat na informace, znalosti a akce

- ***informace:*** data, která mají *význam*
- ***znalosti:*** data, která *pro nás* mají význam

<div class="block-center">
  <img src="assets/data-refinery.png" alt="Data refinery" style="height: 620px">
</div>

<span class="note"><a href="https://books.google.cz/books?id=rCt-FVy8PvcC">Eckerson W., Performance Dashboards, 2006</a></span>

---

# Rychlost interpretace dat

<style>
.reveal .few-table { font-size: 1.6rem; width: 100%; margin: 0; }
.reveal .few-table th, .reveal .few-table td { text-align: right; padding: .15em .55em; }
.reveal .few-table th:first-child { border-right: 2px solid #ccc; }
.reveal .few-table tr.hl { outline: 4px solid #bb1e09; outline-offset: -2px; background-color: white; }
.reveal .few-table tr.hl td, .reveal .few-table tr.hl th { font-weight: bold; }
</style>

<table class="few-table">
  <thead><tr><th>Rok</th><th>led</th><th>úno</th><th>bře</th><th>dub</th><th>kvě</th><th>čvn</th><th>čvc</th><th>srp</th><th>zář</th><th>říj</th><th>lis</th><th>pro</th><th>Průměr</th></tr></thead>
  <tbody>
    <tr><th>1990</th><td>127,4</td><td>128,0</td><td>128,7</td><td>128,9</td><td>129,2</td><td>129,9</td><td>130,4</td><td>131,6</td><td>132,7</td><td>133,5</td><td>133,8</td><td>133,8</td><td>130,7</td></tr>
    <tr><th>1991</th><td>134,6</td><td>134,8</td><td>135,0</td><td>135,2</td><td>135,6</td><td>136,0</td><td>136,2</td><td>136,6</td><td>137,2</td><td>137,4</td><td>137,8</td><td>137,9</td><td>136,2</td></tr>
    <tr><th>1992</th><td>138,1</td><td>138,6</td><td>139,3</td><td>139,5</td><td>139,7</td><td>140,2</td><td>140,5</td><td>140,9</td><td>141,3</td><td>141,8</td><td>142,0</td><td>141,9</td><td>140,3</td></tr>
    <tr><th>1993</th><td>142,6</td><td>143,1</td><td>143,6</td><td>144,0</td><td>144,2</td><td>144,4</td><td>144,4</td><td>144,8</td><td>145,1</td><td>145,7</td><td>145,8</td><td>145,8</td><td>144,5</td></tr>
    <tr><th>1994</th><td>146,2</td><td>146,7</td><td>147,2</td><td>147,4</td><td>147,5</td><td>148,0</td><td>148,4</td><td>149,0</td><td>149,4</td><td>149,5</td><td>149,7</td><td>149,7</td><td>148,2</td></tr>
    <tr><th>1995</th><td>150,3</td><td>150,9</td><td>151,4</td><td>151,9</td><td>152,2</td><td>152,5</td><td>152,5</td><td>152,9</td><td>153,2</td><td>153,7</td><td>153,6</td><td>153,5</td><td>152,4</td></tr>
    <tr class="hl"><th>1996</th><td>154,4</td><td>154,9</td><td>155,7</td><td>156,3</td><td>156,6</td><td>156,7</td><td>157,0</td><td>157,3</td><td>157,8</td><td>158,3</td><td>158,6</td><td>158,6</td><td>156,9</td></tr>
    <tr><th>1997</th><td>159,1</td><td>159,6</td><td>160,0</td><td>160,2</td><td>160,1</td><td>160,3</td><td>160,5</td><td>160,8</td><td>161,2</td><td>161,6</td><td>161,5</td><td>161,3</td><td>160,5</td></tr>
    <tr><th>1998</th><td>161,6</td><td>161,9</td><td>162,2</td><td>162,5</td><td>162,8</td><td>163,0</td><td>163,2</td><td>163,4</td><td>163,6</td><td>164,0</td><td>164,0</td><td>163,9</td><td>163,0</td></tr>
    <tr><th>1999</th><td>164,3</td><td>164,5</td><td>165,0</td><td>166,2</td><td>166,2</td><td>166,2</td><td>166,7</td><td>167,1</td><td>167,9</td><td>168,2</td><td>168,3</td><td>168,3</td><td>166,6</td></tr>
    <tr><th>2000</th><td>168,8</td><td>169,8</td><td>171,2</td><td>171,3</td><td>171,5</td><td>172,4</td><td>172,8</td><td>172,8</td><td>173,7</td><td>174,0</td><td>174,1</td><td>174,0</td><td>172,2</td></tr>
    <tr><th>2001</th><td>175,1</td><td>175,8</td><td>176,2</td><td>176,9</td><td>177,7</td><td>178,0</td><td>177,5</td><td>177,5</td><td>178,3</td><td>177,7</td><td>177,4</td><td>176,7</td><td>177,1</td></tr>
    <tr><th>2002</th><td>177,1</td><td>177,8</td><td>178,8</td><td>179,8</td><td>179,8</td><td>179,9</td><td>180,1</td><td>180,7</td><td>181,0</td><td>181,3</td><td>181,3</td><td>180,9</td><td>179,9</td></tr>
  </tbody>
</table>

<br>

- ***Jaký je vztah mezi vybranými hodnotami?***

<span class="note"><a href="https://books.google.cz/books?id=qWER8Im-WYIC">Few S., Information dashboard design, 2006</a>; data: <a href="https://www.bls.gov/cpi/">index spotřebitelských cen v USA (CPI-U, BLS)</a></span>

---

# Rychlost interpretace dat

<table class="few-table">
  <thead><tr><th>Rok</th><th>led</th><th>úno</th><th>bře</th><th>dub</th><th>kvě</th><th>čvn</th><th>čvc</th><th>srp</th><th>zář</th><th>říj</th><th>lis</th><th>pro</th><th>Průměr</th></tr></thead>
  <tbody>
    <tr class="hl"><th>1996</th><td>154,4</td><td>154,9</td><td>155,7</td><td>156,3</td><td>156,6</td><td>156,7</td><td>157,0</td><td>157,3</td><td>157,8</td><td>158,3</td><td>158,6</td><td>158,6</td><td>156,9</td></tr>
  </tbody>
</table>

<br>

<div class="block-center"><svg width="1840" height="600" viewBox="0 0 1840 600" role="img" aria-label="Vývoj hodnot v roce 1996"><line x1="90" y1="540.0" x2="1800" y2="540.0" stroke="#e4e4e4"/><text x="76" y="549.0" font-size="26" fill="#777" text-anchor="end">154</text><line x1="90" y1="436.0" x2="1800" y2="436.0" stroke="#e4e4e4"/><text x="76" y="445.0" font-size="26" fill="#777" text-anchor="end">155</text><line x1="90" y1="332.0" x2="1800" y2="332.0" stroke="#e4e4e4"/><text x="76" y="341.0" font-size="26" fill="#777" text-anchor="end">156</text><line x1="90" y1="228.0" x2="1800" y2="228.0" stroke="#e4e4e4"/><text x="76" y="237.0" font-size="26" fill="#777" text-anchor="end">157</text><line x1="90" y1="124.0" x2="1800" y2="124.0" stroke="#e4e4e4"/><text x="76" y="133.0" font-size="26" fill="#777" text-anchor="end">158</text><line x1="90" y1="20.0" x2="1800" y2="20.0" stroke="#e4e4e4"/><text x="76" y="29.0" font-size="26" fill="#777" text-anchor="end">159</text><text x="90.0" y="582" font-size="26" fill="#777" text-anchor="middle">led</text><text x="245.5" y="582" font-size="26" fill="#777" text-anchor="middle">úno</text><text x="400.9" y="582" font-size="26" fill="#777" text-anchor="middle">bře</text><text x="556.4" y="582" font-size="26" fill="#777" text-anchor="middle">dub</text><text x="711.8" y="582" font-size="26" fill="#777" text-anchor="middle">kvě</text><text x="867.3" y="582" font-size="26" fill="#777" text-anchor="middle">čvn</text><text x="1022.7" y="582" font-size="26" fill="#777" text-anchor="middle">čvc</text><text x="1178.2" y="582" font-size="26" fill="#777" text-anchor="middle">srp</text><text x="1333.6" y="582" font-size="26" fill="#777" text-anchor="middle">zář</text><text x="1489.1" y="582" font-size="26" fill="#777" text-anchor="middle">říj</text><text x="1644.5" y="582" font-size="26" fill="#777" text-anchor="middle">lis</text><text x="1800.0" y="582" font-size="26" fill="#777" text-anchor="middle">pro</text><line x1="90" y1="540" x2="1800" y2="540" stroke="#999" stroke-width="2"/><polyline points="90.0,498.4 245.5,446.4 400.9,363.2 556.4,300.8 711.8,269.6 867.3,259.2 1022.7,228.0 1178.2,196.8 1333.6,144.8 1489.1,92.8 1644.5,61.6 1800.0,61.6" fill="none" stroke="#bb1e09" stroke-width="6" stroke-linejoin="round" stroke-linecap="round"/></svg></div>

<span class="note"><a href="https://books.google.cz/books?id=qWER8Im-WYIC">Few S., Information dashboard design, 2006</a>; data: <a href="https://www.bls.gov/cpi/">index spotřebitelských cen v USA (CPI-U, BLS)</a></span>

---

# Anscombův kvartet

<style>
.reveal .anscombe-table { font-size: 1.6rem; margin-left: 0; }
.reveal .anscombe-table th, .reveal .anscombe-table td { text-align: center; padding: .2em .7em; }
.reveal .anscombe-table thead tr:first-child th { border-bottom-width: 1px; }
.reveal .anscombe-table td:nth-child(2n) { border-right: 2px solid #ccc; }
.reveal .anscombe-table td:last-child { border-right: none; }
.reveal .anscombe-layout { display: flex; gap: 4rem; align-items: flex-start; }
.reveal .anscombe-plots { display: flex; justify-content: center; gap: 1.5rem; margin-top: 1rem; }
.reveal .anscombe-plots figure { margin: 0; text-align: center; font-size: 2rem; font-weight: bold; }
</style>

<div class="anscombe-layout">
<table class="anscombe-table">
  <thead>
    <tr><th colspan="2">I</th><th colspan="2">II</th><th colspan="2">III</th><th colspan="2">IV</th></tr>
    <tr><th>x</th><th>y</th><th>x</th><th>y</th><th>x</th><th>y</th><th>x</th><th>y</th></tr>
  </thead>
  <tbody>
    <tr><td>10</td><td>8,04</td><td>10</td><td>9,14</td><td>10</td><td>7,46</td><td>8</td><td>6,58</td></tr>
    <tr><td>8</td><td>6,95</td><td>8</td><td>8,14</td><td>8</td><td>6,77</td><td>8</td><td>5,76</td></tr>
    <tr><td>13</td><td>7,58</td><td>13</td><td>8,74</td><td>13</td><td>12,74</td><td>8</td><td>7,71</td></tr>
    <tr><td>9</td><td>8,81</td><td>9</td><td>8,77</td><td>9</td><td>7,11</td><td>8</td><td>8,84</td></tr>
    <tr><td>11</td><td>8,33</td><td>11</td><td>9,26</td><td>11</td><td>7,81</td><td>8</td><td>8,47</td></tr>
    <tr><td>14</td><td>9,96</td><td>14</td><td>8,10</td><td>14</td><td>8,84</td><td>8</td><td>7,04</td></tr>
    <tr><td>6</td><td>7,24</td><td>6</td><td>6,13</td><td>6</td><td>6,08</td><td>8</td><td>5,25</td></tr>
    <tr><td>4</td><td>4,26</td><td>4</td><td>3,10</td><td>4</td><td>5,39</td><td>19</td><td>12,50</td></tr>
    <tr><td>12</td><td>10,84</td><td>12</td><td>9,13</td><td>12</td><td>8,15</td><td>8</td><td>5,56</td></tr>
    <tr><td>7</td><td>4,82</td><td>7</td><td>7,26</td><td>7</td><td>6,42</td><td>8</td><td>7,91</td></tr>
    <tr><td>5</td><td>5,68</td><td>5</td><td>4,74</td><td>5</td><td>5,73</td><td>8</td><td>6,89</td></tr>
  </tbody>
</table>
<div>
<ul>
  <li><em><strong>Liší se tyto datové sady?</strong></em></li>
</ul>
<br>
<ul class="fragment">
  <li>u <em>všech čtyř</em> sad stejné:
    <ul>
      <li>průměr: x̄ = 9, ȳ ≈ 7,50</li>
      <li>rozptyl: s²ₓ = 11, s²ᵧ ≈ 4,12</li>
      <li>korelace: r ≈ 0,82</li>
      <li>regrese: y ≈ 3 + 0,5 x</li>
    </ul>
  </li>
</ul>
</div>
</div>

<span class="note">Anscombe F. J., Graphs in Statistical Analysis, 1973; <a href="https://en.wikipedia.org/wiki/Anscombe%27s_quartet">Anscombe's quartet</a></span>

---

# Anscombův kvartet

<div class="anscombe-plots">
<figure><svg width="400" height="400" viewBox="0 0 400 400" role="img" aria-label="Sada I"><rect x="40" y="40" width="320" height="320" fill="white" stroke="#bbb"/><line x1="75.6" y1="40" x2="75.6" y2="360" stroke="#eee"/><text x="75.6" y="386" font-size="18" fill="#777" text-anchor="middle">4</text><line x1="146.7" y1="40" x2="146.7" y2="360" stroke="#eee"/><text x="146.7" y="386" font-size="18" fill="#777" text-anchor="middle">8</text><line x1="217.8" y1="40" x2="217.8" y2="360" stroke="#eee"/><text x="217.8" y="386" font-size="18" fill="#777" text-anchor="middle">12</text><line x1="288.9" y1="40" x2="288.9" y2="360" stroke="#eee"/><text x="288.9" y="386" font-size="18" fill="#777" text-anchor="middle">16</text><line x1="40" y1="306.7" x2="360" y2="306.7" stroke="#eee"/><text x="32" y="312.7" font-size="18" fill="#777" text-anchor="end">4</text><line x1="40" y1="200.0" x2="360" y2="200.0" stroke="#eee"/><text x="32" y="206.0" font-size="18" fill="#777" text-anchor="end">8</text><line x1="40" y1="93.3" x2="360" y2="93.3" stroke="#eee"/><text x="32" y="99.3" font-size="18" fill="#777" text-anchor="end">12</text><line x1="40.0" y1="306.7" x2="360.0" y2="66.7" stroke="#bb1e09" stroke-width="3"/><circle cx="182.2" cy="198.9" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="146.7" cy="228.0" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="235.6" cy="211.2" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="164.4" cy="178.4" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="200.0" cy="191.2" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="253.3" cy="147.7" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="111.1" cy="220.3" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="75.6" cy="299.7" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="217.8" cy="124.3" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="128.9" cy="284.8" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="93.3" cy="261.9" r="9" fill="#4136e6" fill-opacity=".8"/></svg><figcaption>I</figcaption></figure>
<figure><svg width="400" height="400" viewBox="0 0 400 400" role="img" aria-label="Sada II"><rect x="40" y="40" width="320" height="320" fill="white" stroke="#bbb"/><line x1="75.6" y1="40" x2="75.6" y2="360" stroke="#eee"/><text x="75.6" y="386" font-size="18" fill="#777" text-anchor="middle">4</text><line x1="146.7" y1="40" x2="146.7" y2="360" stroke="#eee"/><text x="146.7" y="386" font-size="18" fill="#777" text-anchor="middle">8</text><line x1="217.8" y1="40" x2="217.8" y2="360" stroke="#eee"/><text x="217.8" y="386" font-size="18" fill="#777" text-anchor="middle">12</text><line x1="288.9" y1="40" x2="288.9" y2="360" stroke="#eee"/><text x="288.9" y="386" font-size="18" fill="#777" text-anchor="middle">16</text><line x1="40" y1="306.7" x2="360" y2="306.7" stroke="#eee"/><text x="32" y="312.7" font-size="18" fill="#777" text-anchor="end">4</text><line x1="40" y1="200.0" x2="360" y2="200.0" stroke="#eee"/><text x="32" y="206.0" font-size="18" fill="#777" text-anchor="end">8</text><line x1="40" y1="93.3" x2="360" y2="93.3" stroke="#eee"/><text x="32" y="99.3" font-size="18" fill="#777" text-anchor="end">12</text><line x1="40.0" y1="306.7" x2="360.0" y2="66.7" stroke="#bb1e09" stroke-width="3"/><circle cx="182.2" cy="169.6" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="146.7" cy="196.3" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="235.6" cy="180.3" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="164.4" cy="179.5" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="200.0" cy="166.4" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="253.3" cy="197.3" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="111.1" cy="249.9" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="75.6" cy="330.7" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="217.8" cy="169.9" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="128.9" cy="219.7" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="93.3" cy="286.9" r="9" fill="#4136e6" fill-opacity=".8"/></svg><figcaption>II</figcaption></figure>
<figure><svg width="400" height="400" viewBox="0 0 400 400" role="img" aria-label="Sada III"><rect x="40" y="40" width="320" height="320" fill="white" stroke="#bbb"/><line x1="75.6" y1="40" x2="75.6" y2="360" stroke="#eee"/><text x="75.6" y="386" font-size="18" fill="#777" text-anchor="middle">4</text><line x1="146.7" y1="40" x2="146.7" y2="360" stroke="#eee"/><text x="146.7" y="386" font-size="18" fill="#777" text-anchor="middle">8</text><line x1="217.8" y1="40" x2="217.8" y2="360" stroke="#eee"/><text x="217.8" y="386" font-size="18" fill="#777" text-anchor="middle">12</text><line x1="288.9" y1="40" x2="288.9" y2="360" stroke="#eee"/><text x="288.9" y="386" font-size="18" fill="#777" text-anchor="middle">16</text><line x1="40" y1="306.7" x2="360" y2="306.7" stroke="#eee"/><text x="32" y="312.7" font-size="18" fill="#777" text-anchor="end">4</text><line x1="40" y1="200.0" x2="360" y2="200.0" stroke="#eee"/><text x="32" y="206.0" font-size="18" fill="#777" text-anchor="end">8</text><line x1="40" y1="93.3" x2="360" y2="93.3" stroke="#eee"/><text x="32" y="99.3" font-size="18" fill="#777" text-anchor="end">12</text><line x1="40.0" y1="306.7" x2="360.0" y2="66.7" stroke="#bb1e09" stroke-width="3"/><circle cx="182.2" cy="214.4" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="146.7" cy="232.8" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="235.6" cy="73.6" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="164.4" cy="223.7" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="200.0" cy="205.1" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="253.3" cy="177.6" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="111.1" cy="251.2" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="75.6" cy="269.6" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="217.8" cy="196.0" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="128.9" cy="242.1" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="93.3" cy="260.5" r="9" fill="#4136e6" fill-opacity=".8"/></svg><figcaption>III</figcaption></figure>
<figure><svg width="400" height="400" viewBox="0 0 400 400" role="img" aria-label="Sada IV"><rect x="40" y="40" width="320" height="320" fill="white" stroke="#bbb"/><line x1="75.6" y1="40" x2="75.6" y2="360" stroke="#eee"/><text x="75.6" y="386" font-size="18" fill="#777" text-anchor="middle">4</text><line x1="146.7" y1="40" x2="146.7" y2="360" stroke="#eee"/><text x="146.7" y="386" font-size="18" fill="#777" text-anchor="middle">8</text><line x1="217.8" y1="40" x2="217.8" y2="360" stroke="#eee"/><text x="217.8" y="386" font-size="18" fill="#777" text-anchor="middle">12</text><line x1="288.9" y1="40" x2="288.9" y2="360" stroke="#eee"/><text x="288.9" y="386" font-size="18" fill="#777" text-anchor="middle">16</text><line x1="40" y1="306.7" x2="360" y2="306.7" stroke="#eee"/><text x="32" y="312.7" font-size="18" fill="#777" text-anchor="end">4</text><line x1="40" y1="200.0" x2="360" y2="200.0" stroke="#eee"/><text x="32" y="206.0" font-size="18" fill="#777" text-anchor="end">8</text><line x1="40" y1="93.3" x2="360" y2="93.3" stroke="#eee"/><text x="32" y="99.3" font-size="18" fill="#777" text-anchor="end">12</text><line x1="40.0" y1="306.7" x2="360.0" y2="66.7" stroke="#bb1e09" stroke-width="3"/><circle cx="146.7" cy="237.9" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="146.7" cy="259.7" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="146.7" cy="207.7" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="146.7" cy="177.6" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="146.7" cy="187.5" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="146.7" cy="225.6" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="146.7" cy="273.3" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="342.2" cy="80.0" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="146.7" cy="265.1" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="146.7" cy="202.4" r="9" fill="#4136e6" fill-opacity=".8"/><circle cx="146.7" cy="229.6" r="9" fill="#4136e6" fill-opacity=".8"/></svg><figcaption>IV</figcaption></figure>
</div>

<br>

- stejné statistické charakteristiky, ***zcela odlišná data***
- graf ukáže *vztah*, *trend* i *odlehlé hodnoty* na první pohled

<span class="note">Anscombe F. J., Graphs in Statistical Analysis, 1973; <a href="https://en.wikipedia.org/wiki/Anscombe%27s_quartet">Anscombe's quartet</a></span>

---

# Historie

<div class="block-center">
  <img src="assets/marey-vlaky.png" alt="Grafikon vlaků Paříž–Lyon podle metody Ch. Ibryho" style="height: 780px">
</div>

<span class="note"><a href="https://commons.wikimedia.org/wiki/File:Ibry%27s_Visual_Train_Schedule.png">Marey E. J., La méthode graphique, 1878</a>; <a href="https://books.google.cz/books?id=GTd5oQEACAAJ">Tufte E., The visual display of quantitative information, 2001</a></span>

---

# Historie

<div class="block-center">
  <img src="assets/minard.png" alt="Minard: Napoleonovo tažení do Ruska" style="width: 90%">
</div>

<span class="note">Minard C. J., Carte figurative, 1869; <a href="https://books.google.cz/books?id=GTd5oQEACAAJ">Tufte E., The visual display of quantitative information, 2001</a></span>

---

# Textová vs. grafická reprezentace

- ***textová*** reprezentace:
  - důraz na *samostatné hodnoty*, které nechceme dávat do vztahu s jinými
  - čteme sekvenčně (***zabere větší čas***)

<br>

- ***grafická*** reprezentace:
  - dokáže zdůraznit *vztahy mezi více hodnotami*
  - vhodné pro zdůraznění *trendů*
  - na malém prostoru je možné zobrazit *velké množství hodnot*
  - vnímáme prostorově (***rychlejší, nicméně nemusí být intuitivní***)

---

<!-- .slide: class="centered" -->

# Co je nejdůležitější?

<br>

<p class="fragment" style="text-align: center; font-size: 150%"><em><strong>Rozumět uživateli!</strong></em></p>

<div class="fragment block-center">
  <img src="assets/meme-zmateni.png" alt="???" style="height: 380px">
</div>
