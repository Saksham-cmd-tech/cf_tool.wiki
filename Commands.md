<html><head></head><body><h1>Commands</h1><p>This page documents all available <code inline="">cfmate</code> CLI commands and their usage.</p><hr><h2>Overview</h2><p><code inline="">cfmate</code> provides the following commands:</p><ul><li><p><code inline="">cf get</code> — fetch and display a problem</p></li><li><p><code inline="">cf run</code> — run a solution against sample tests</p></li><li><p><code inline="">cf create</code> — create contest folders and solution files</p></li><li><p><code inline="">cf cache</code> — manage cached problems</p></li></ul><hr><h2><code inline="">cf get</code></h2><p>Fetch and display a Codeforces problem.</p><h3>Usage</h3><pre><code class="language-bash">cf get &lt;problem_id&gt;
</code></pre><h3>Examples</h3><pre><code class="language-bash">cf get 1829A
cf get 2227D --no-cache
</code></pre><h3>Options</h3><ul><li><p><code inline="">--no-cache</code><br>Skip cache and fetch the problem again from Codeforces.</p></li></ul><h3>Behavior</h3><ul><li><p>If the problem is cached → loads instantly</p></li><li><p>If not cached → fetches from Codeforces and stores locally</p></li><li><p>Displays:</p><ul><li><p>problem title</p></li><li><p>statement</p></li><li><p>input/output format</p></li><li><p>sample test cases</p></li></ul></li></ul><hr><h2><code inline="">cf run</code></h2><p>Run a solution file against sample test cases.</p><h3>Usage</h3><pre><code class="language-bash">cf run &lt;file&gt; [options]
</code></pre><h3>Examples</h3><pre><code class="language-bash">cf run solution.py --problem 1829A
cf run 1829A.py
cf run 2227D.cpp
</code></pre><h3>Options</h3><ul><li><p><code inline="">--problem</code>, <code inline="">-p</code><br>Specify problem ID manually</p></li><li><p><code inline="">--time-limit &lt;ms&gt;</code><br>Override execution time limit (milliseconds)</p></li></ul><h3>Behavior</h3><ul><li><p>Determines problem ID:</p><ul><li><p>from <code inline="">--problem</code>, or</p></li><li><p>inferred from filename (e.g. <code inline="">1829A.py</code>)</p></li></ul></li><li><p>Loads problem from cache (or fetches if missing)</p></li><li><p>Runs all sample test cases</p></li><li><p>Compares output with expected output</p></li><li><p>Displays:</p><ul><li><p>pass/fail status</p></li><li><p>differences (if failed)</p></li></ul></li></ul><h3>Exit Codes</h3><ul><li><p><code inline="">0</code> → all tests passed</p></li><li><p><code inline="">1</code> → one or more tests failed</p></li></ul><hr><h2><code inline="">cf create</code></h2><p>Create contest folders and/or solution files.</p><h3>Usage</h3><pre><code class="language-bash">cf create &lt;target&gt; [lang]
</code></pre><h3>Modes</h3><h4>1. Create contest folder</h4><pre><code class="language-bash">cf create 2227
</code></pre><p>Creates:</p><pre><code class="language-text">contest2227/
</code></pre><hr><h4>2. Create file inside current contest folder</h4><pre><code class="language-bash">cf create A py
</code></pre><p>Requirements:</p><ul><li><p>Must be inside a <code inline="">contest&lt;id&gt;/</code> directory</p></li></ul><p>Creates:</p><pre><code class="language-text">2227A.py
</code></pre><hr><h4>3. Create folder + file</h4><pre><code class="language-bash">cf create 2227A py
</code></pre><p>Creates:</p><pre><code class="language-text">contest2227/
  2227A.py
</code></pre><hr><h3>Language Argument</h3><p>Supported values:</p><pre><code class="language-text">py, cpp, c, java, js, ts, rb, go, rs
</code></pre><p>Aliases are supported:</p><pre><code class="language-text">python → py
c++    → cpp
javascript → js
</code></pre><hr><h3>Behavior</h3><ul><li><p>Creates folder if it does not exist</p></li><li><p>Generates file using language template</p></li><li><p>Saves preferred language after first use</p></li><li><p>Optionally fetches and caches the problem</p></li></ul><hr><h2><code inline="">cf cache</code></h2><p>Manage cached problems.</p><h3>Usage</h3><pre><code class="language-bash">cf cache &lt;command&gt;
</code></pre><hr><h3><code inline="">cf cache list</code></h3><p>List all cached problem IDs.</p><pre><code class="language-bash">cf cache list
</code></pre><hr><h3><code inline="">cf cache clear &lt;problem_id&gt;</code></h3><p>Remove a specific problem from cache.</p><pre><code class="language-bash">cf cache clear 1829A
</code></pre><hr><h3><code inline="">cf cache clear</code></h3><p>Remove all cached problems.</p><pre><code class="language-bash">cf cache clear
</code></pre><hr><h2>Command Behavior Summary</h2>
<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>cf get</code></td>
      <td>Fetch and display problem</td>
    </tr>
    <tr>
      <td><code>cf run</code></td>
      <td>Run solution against sample tests</td>
    </tr>
    <tr>
      <td><code>cf create</code></td>
      <td>Create folders and solution files</td>
    </tr>
    <tr>
      <td><code>cf cache</code></td>
      <td>Manage cached problems</td>
    </tr>
  </tbody>
</table>

<hr><h2>Notes</h2><ul><li><p>Commands operate relative to the current working directory</p></li><li><p>Cache is stored locally in <code inline="">.cf_cache/</code></p></li><li><p>Some commands may require internet access for first use</p></li></ul></body></html>