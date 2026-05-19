<html><head></head><body><h1>Cache System</h1><p>This page describes how caching works in <code inline="">cfmate</code>.</p><hr><h2>Overview</h2><p><code inline="">cfmate</code> stores fetched problems locally to avoid repeated network requests.</p><p>Cached problems are reused automatically across commands such as:</p><ul><li><p><code inline="">cf get</code></p></li><li><p><code inline="">cf run</code></p></li><li><p><code inline="">cf create</code></p></li></ul><hr><h2>Cache Location</h2><p>Cache is stored in a <code inline="">.cf_cache/</code> directory.</p><h3>Default behavior</h3><p>When running commands like:</p><pre><code class="language-bash">cf get 1829A
cf run 1829A.py
</code></pre><p>Cache is created in the current working directory:</p><pre><code class="language-text">.cf_cache/
  ├── 1829A.json
  ├── 2227D.json
</code></pre><hr><h3>With <code inline="">cf create</code></h3><p>When using:</p><pre><code class="language-bash">cf create 2227A py
</code></pre><p>Cache is stored inside the contest folder:</p><pre><code class="language-text">contest2227/
  ├── 2227A.py
  └── .cf_cache/
      └── 2227A.json
</code></pre><hr><h2>Cache Format</h2><p>Each problem is stored as a JSON file:</p><pre><code class="language-json">{
  "id": "1829A",
  "title": "Problem Title",
  "url": "https://codeforces.com/contest/1829/problem/A",
  "statement": "...",
  "input_format": "...",
  "output_format": "...",
  "time_limit": "...",
  "memory_limit": "...",
  "sample_tests": [
    {
      "input": "...",
      "expected_output": "..."
    }
  ]
}
</code></pre><hr><h2>Cache Behavior</h2>
<table>
  <thead>
    <tr>
      <th>Scenario</th>
      <th>Behavior</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Not cached</td>
      <td>Fetch from Codeforces and save</td>
    </tr>
    <tr>
      <td>Cached</td>
      <td>Load from local JSON</td>
    </tr>
    <tr>
      <td>Corrupted cache</td>
      <td>Ignore and re-fetch</td>
    </tr>
    <tr>
      <td><code>--no-cache</code> used</td>
      <td>Skip cache and overwrite</td>
    </tr>
  </tbody>
</table>

<hr><h2>Cache Usage in Commands</h2><h3><code inline="">cf get</code></h3><ul><li><p>Uses cache if available</p></li><li><p>Fetches and stores if not</p></li></ul><hr><h3><code inline="">cf run</code></h3><ul><li><p>Loads problem from cache</p></li><li><p>Fetches automatically if missing</p></li></ul><hr><h3><code inline="">cf create</code></h3><ul><li><p>Optionally fetches problem into cache</p></li><li><p>Stores cache inside contest folder</p></li></ul><hr><h2>Managing Cache</h2><h3>List cached problems</h3><pre><code class="language-bash">cf cache list
</code></pre><hr><h3>Remove a specific problem</h3><pre><code class="language-bash">cf cache clear 1829A
</code></pre><hr><h3>Clear all cached problems</h3><pre><code class="language-bash">cf cache clear
</code></pre><hr><h2>Notes</h2><ul><li><p>Cache is local to the directory where commands are run</p></li><li><p>Cache improves performance and reduces network usage</p></li><li><p>Internet is required only for the first fetch</p></li><li><p>Cache files are safe to delete at any time</p></li></ul></body></html>