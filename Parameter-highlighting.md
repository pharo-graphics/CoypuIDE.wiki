
<html><head></head><body><h1>Parameter highlighting (CoypuIDE)</h1>
<p><code>dsp displayParameters</code> opens a window listing all DSP parameters, sorted case-insensitively in 4 columns, with a filter field and colors by parameter type.</p>
<h2>How it works</h2>
<p>The color comes from the parameter name's <strong>suffix</strong>, matched case-insensitively against an ordered list of rules. The first matching rule wins; names matching no rule are dark gray.</p>

Suffix | Meaning | Color
-- | -- | --
trigger | gates, triggers | dark red
freq | frequency | blue
level, gain | amplitude | dark orange (brown)
attack, decay, sustain, release | envelope | dark green
cutoff, q, resonance, envmod | filter | orange
index, ratio | modulation | dark magenta
anything else |   | dark gray


<p>Order matters: <code>freq</code> is checked before <code>q</code>, since <code>freq</code> also ends in <code>q</code>.</p>
<h2>Where it lives</h2>
<ul>
<li>Rules: <code>CoypuParametersElement class &gt;&gt; colorRules</code></li>
<li>Lookup: <code>CoypuParametersElement &gt;&gt; colorFor:</code></li>
<li>Rendering: <code>CoypuParametersElement &gt;&gt; labelFor:</code></li>
</ul>
<h2>Adding a rule</h2>
<p>Add an association to <code>colorRules</code>, placed before any rule whose suffix it ends with:</p>
<pre><code class="language-smalltalk">#( 'detune' 'tuning' ) -&gt; Color brown
</code></pre>
<h2>Gotchas</h2>
<ul>
<li><strong>Use <code>BlTextElement</code>, not <code>ToLabel</code>.</strong> Toplo's theme skin repaints <code>ToLabel</code> text with the theme color and silently drops the rope's foreground attribute. <code>testLabelsAreNotThemed</code> guards this.</li>
<li><strong>No hardcoded dark background.</strong> The text field and themed widgets follow the Toplo (light) theme; a black background made them invisible. Colors are chosen to read on white.</li>
</ul>
<h2>Tests</h2>
<p><code>CoypuParametersElementTest</code> (package <code>CoypuIDE</code>, tag <code>Tests</code>):</p>
<ul>
<li><code>testColorByParamType</code>: suffix to color mapping</li>
<li><code>testLabelsAreNotThemed</code>: labels stay <code>BlTextElement</code></li>
<li><code>testSortedCaseInsensitive</code>, <code>testFilterKeepsMatches</code>, <code>testShowsAllWhenFilterIsEmpty</code></li>
</ul>
<h2>Next</h2>
<ul>
<li>Legend above the columns, generated from <code>colorRules</code>.</li>
</ul></body></html>