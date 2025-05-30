<html>
<body>
<!--StartFragment--><html><head></head><body><p>Sure! Here's a concise <strong>Wiki-style summary</strong> of our discussion on <strong><code inline="">readline()</code> behavior and signal handling in interactive vs non-interactive modes</strong>:</p>
<hr>
<h1>📚 <code inline="">readline()</code>, Signal Handling, and <code inline="">isatty()</code> in Shells</h1>
<h2>🧭 Overview</h2>
<p>When building a shell (e.g. <code inline="">minishell</code>), it's critical to distinguish between <strong>interactive</strong> and <strong>non-interactive</strong> modes to ensure correct behavior when reading input and handling signals like <code inline="">Ctrl-C</code>, <code inline="">Ctrl-D</code>, and <code inline="">Ctrl-\</code>.</p>
<hr>
<h2>🧩 Interactive vs Non-Interactive Mode</h2>

Mode | Description | Detected via
-- | -- | --
Interactive | Shell is run from a terminal. User types commands live. | isatty(STDIN_FILENO) == 1
Non-Interactive | Shell receives input from a file or pipe (e.g. echo "ls" \| ./shell) | isatty(STDIN_FILENO) == 0


<hr>
<h2>✅ Best Practices</h2>
<h3>✅ Signal Handling</h3>
<pre><code class="language-c">signal(SIGINT, handler);
signal(SIGQUIT, SIG_IGN);
</code></pre>
<p>Install these <strong>always</strong>, even in non-interactive mode — they’re harmless if unused.</p>
<h3>✅ Prompt Handling</h3>
<pre><code class="language-c">if (isatty(STDIN_FILENO))
    line = readline("quack&gt; ");
else
    line = readline(NULL); // Or use getline() for simplicity
</code></pre>
<p>Or fallback entirely:</p>
<pre><code class="language-c">if (!isatty(STDIN_FILENO))
    getline(&amp;line, &amp;len, stdin);
</code></pre>
<h3>✅ In Signal Handlers</h3>
<p>Use only one global <code inline="">volatile sig_atomic_t</code> variable to track signals. Don’t access malloc’d structures or complex global state in the handler.</p>
<hr>
<h2>🧪 Testing Interactive vs Non-Interactive</h2>
<h3>🟢 Interactive:</h3>
<pre><code class="language-bash">./minishell
</code></pre>
<h3>🔴 Non-Interactive:</h3>
<pre><code class="language-bash">echo "ls" | ./minishell
./minishell &lt; script.txt
./minishell 2&gt;stderr.log
</code></pre>
<h3>Debug tip:</h3>
<p>Add logs before and after <code inline="">readline()</code>:</p>
<pre><code class="language-c">printf("before\n");
line = readline("quack&gt; ");
printf("after\n");
</code></pre>
<hr>
<h2>✅ Conclusion</h2>
<p>Using <code inline="">isatty(STDIN_FILENO)</code> isn't required for <strong>correctness</strong> of signal handling, but it's important for:</p>
<ul>
<li>
<p><strong>Prompt control</strong></p>
</li>
<li>
<p><strong>Preventing bugs in <code inline="">readline()</code></strong></p>
</li>
<li>
<p><strong>Maintaining proper user experience</strong></p>
</li>
</ul>
<p>Always distinguish between modes for best behavior in both <strong>terminal use</strong> and <strong>scripted execution</strong>.</p>
<hr>
<p>Let me know if you'd like this in Markdown, HTML, or as a <code inline="">.md</code> file!</p></body></html><!--EndFragment-->
</body>
</html>