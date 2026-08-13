# Copy-Paste Patterns for Claude-Powered Artifacts

All patterns extracted from a working multi-region market-intelligence batch runner (Aug 2026). Drop in as-is.

## 1. Timeout + retry API call (search-enabled)

```javascript
async function callAPI(systemPrompt, userMsg, attempt) {
  attempt = attempt || 1;
  var timeoutMs = attempt === 1 ? 90000 : 75000;
  var controller = new AbortController();
  var timer = setTimeout(function(){ controller.abort(); }, timeoutMs);
  try {
    var res = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      signal: controller.signal,
      body: JSON.stringify({
        model: "claude-sonnet-4-6",
        max_tokens: 4000,
        tools: [{ type: "web_search_20250305", name: "web_search", max_uses: 2 }],
        system: systemPrompt,
        messages: [{ role: "user", content: userMsg }]
      })
    });
    clearTimeout(timer);
    var data = await res.json();
    if (data.error) throw new Error(data.error.message);
    var blocks = (data.content || []).filter(function(b){ return b.type === "text" && b.text && b.text.trim(); });
    // parse from the END — search responses put the answer in the last text block
    for (var i = blocks.length - 1; i >= 0; i--) {
      var p = tryParseSignals(blocks[i].text);
      if (p) return p;
    }
    return [];
  } catch(e) {
    clearTimeout(timer);
    if (attempt < 2) { await new Promise(function(r){ setTimeout(r, 2000); }); return callAPI(systemPrompt, userMsg, 2); }
    if (e.name === "AbortError") throw new Error("timed out after " + Math.round(timeoutMs/1000) + "s");
    throw e;
  }
}
```

Remove `tools` for plain calls. For short no-search calls (summaries), use a 30s timeout and no retry.

## 2. Defensive JSON extraction with salvage fallback

Handles: markdown fences, leading prose, truncated output, one bad object in an array.

```javascript
function tryParseSignals(text) {
  var start = text.indexOf("{");
  if (start === -1) return null;
  var depth = 0, end = -1;
  for (var i = start; i < text.length; i++) {
    if (text[i] === "{") depth++;
    else if (text[i] === "}") { depth--; if (depth === 0) { end = i; break; } }
  }
  var js = text.slice(start, end !== -1 ? end + 1 : undefined);
  try {
    var p = JSON.parse(js);
    return p && p.signals ? p.signals : null;   // rename "signals" to your array key
  } catch(_) {
    // salvage: parse array objects one at a time
    var ai = js.indexOf('"signals"'), br = ai !== -1 ? js.indexOf("[", ai) : -1;
    if (br === -1) return null;
    var arr = js.slice(br), out = [], d = 0, inO = false, oS = -1;
    for (var j = 0; j < arr.length; j++) {
      if (arr[j] === "{") { if (d === 0) { oS = j; inO = true; } d++; }
      else if (arr[j] === "}") { d--; if (d === 0 && inO) { try { out.push(JSON.parse(arr.slice(oS, j+1))); } catch(_2){} inO = false; } }
      else if (arr[j] === "]" && d === 0) break;
    }
    return out.length ? out : null;
  }
}
```

## 3. System prompt skeleton for structured extraction

```
You are a [ROLE] for [ORG]. Find [WHAT].
CAPABILITIES / SCOPE: [what qualifies]
INCLUDE: [...]
EXCLUDE: [...]
SEARCH STRATEGY: Run 1 targeted web search. Use [specific entity names] where possible.
QUALITY BAR: every item needs [named source, verifiable URL]. Zero items is acceptable.
CRITICAL: ENTIRE response must be raw JSON only. No prose, no markdown. Start with { end with }.
JSON: {"signals":[{ ...one full example object with every field... }]}
[enums for constrained fields]
Max 3 items.
```

Key lessons baked in: "zero is acceptable" prevents fabrication; a full example object beats a schema description; hard caps keep responses under max_tokens.

## 4. Sequential batch loop with skip-and-continue

```javascript
for (var ri = 0; ri < RUN_LIST.length; ri++) {
  var run = RUN_LIST[ri];
  setCurrent(run.label);
  setOverall(Math.round(ri / RUN_LIST.length * 100));
  log("--- Run " + (ri+1) + "/" + RUN_LIST.length + ": " + run.label + " ---", "info");

  var collected = [];
  for (var bi = 0; bi < run.batches.length; bi++) {
    try {
      var items = await callAPI(sysPrompt, makeUserMsg(run.batches[bi]));
      log("  " + items.length + " item(s)", "success");
      collected.push.apply(collected, items);
    } catch(e) { log("  Skipped: " + e.message, "warn"); }   // never rethrow
    await new Promise(function(r){ setTimeout(r, 600); });     // pacing
  }

  // dedupe by normalized title prefix
  var seen = new Set();
  var final = collected.filter(function(s){
    var k = (s.title || "").toLowerCase().slice(0, 40);
    if (seen.has(k)) return false; seen.add(k); return true;
  });

  // build + store doc in React state
  setDocStore(function(ds){ return ds.concat([{ filename: fname, html: docHtml }]); });

  if (ri < RUN_LIST.length - 1) await new Promise(function(r){ setTimeout(r, 3000); });
}
```

## 5. Timestamped log + elapsed timer

```javascript
var log = useCallback(function(msg, level) {
  var color = level==="error"?"#dc2626":level==="success"?"#16a34a":level==="warn"?"#b45309":level==="info"?"#0369a1":"#6b7280";
  setLogs(function(ll){ return ll.concat([{msg:msg, color:color, t:new Date().toLocaleTimeString()}]); });
}, []);

useEffect(function() {
  if (runState !== "running") return;
  setElapsed(0);
  var iv = setInterval(function(){ setElapsed(function(s){ return s+1; }); }, 1000);
  return function(){ clearInterval(iv); };
}, [runState]);
```

Render the log monospace, dark background, max-height with overflow scroll. Warn-level (orange) lines = skipped calls; that is the rate-limit signature.

## 6. Word doc export (HTML-as-.doc)

```javascript
function buildDocHtml(title, subtitle, bodyHtml) {
  return "<html xmlns:o='urn:schemas-microsoft-com:office:office' xmlns:w='urn:schemas-microsoft-com:office:word' xmlns='http://www.w3.org/TR/REC-html40'>"
    + "<head><meta charset='utf-8'/><style>body{font-family:Calibri,Arial,sans-serif;font-size:11pt;margin:40px;line-height:1.5;}</style></head><body>"
    + "<h1 style='color:#1B3D6F;margin-bottom:4px;'>" + title + "</h1>"
    + "<p style='color:#6b7280;font-size:10pt;margin-top:0;'>" + subtitle + "</p>"
    + "<hr style='border:none;border-top:3px solid #1B3D6F;margin:12px 0 18px;'/>"
    + bodyHtml + "</body></html>";
}
```

Save with a `.doc` extension and prepend a BOM (`"\ufeff"`) when writing the file content. Word opens it directly. Inline styles only — Word ignores classes.

Bug to avoid (present in the original): if the doc builder takes a mode/label parameter, actually interpolate it into the header — don't hardcode one mode's label.

## 7. Multi-file ZIP download (JSZip from CDN)

```javascript
async function downloadZip(docStore, zipName) {
  return new Promise(function(resolve, reject) {
    if (!docStore || !docStore.length) { reject(new Error("No docs")); return; }
    var script = document.createElement("script");
    script.src = "https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js";
    script.onload = function() {
      try {
        var zip = new window.JSZip();
        docStore.forEach(function(d){ zip.file(d.filename, "\ufeff" + d.html, {binary:false}); });
        zip.generateAsync({type:"blob"}).then(function(blob) {
          var url = URL.createObjectURL(blob);
          var a = document.createElement("a");
          a.href = url; a.download = zipName; a.target = "_blank"; a.rel = "noopener";
          document.body.appendChild(a);
          setTimeout(function(){ a.click(); }, 100);
          setTimeout(function(){ document.body.removeChild(a); URL.revokeObjectURL(url); resolve(true); }, 1500);
        });
      } catch(e) { reject(e); }
    };
    script.onerror = function(){ reject(new Error("Failed to load JSZip")); };
    document.head.appendChild(script);
  });
}
```

Only cdnjs.cloudflare.com is importable in artifacts. Load libraries lazily at click time, not at mount.

## 8. Optional executive-summary call (no search)

Second-pass call that condenses collected items into 2–3 prose paragraphs. Feed it the top N item titles + summaries inline in the user message. 30s AbortController, max_tokens 500, return "" on any failure — the summary is nice-to-have, never run-blocking.

## 9. UI state machine

`runState: "idle" | "running" | "complete" | "error"` drives everything:
- idle → Start button + call-count/quota estimate
- running → progress bar + current-run label + elapsed seconds + log
- complete → green panel + ZIP button front and center + "do not reload before downloading" implicit via placement
- error → log shows fatal line; Reset button clears all state

Reset must clear: logs, results, docStore, overall, current, elapsed, errors.
