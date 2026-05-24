<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Edge Profile Pry — Guide &amp; Database Reference</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600&family=Public+Sans:wght@400;500;600&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0d1628; --bg2:#0f1c33; --panel:#13203a;
    --panel-solid:#142139; --border:#24324d; --border-soft:#1d2940;
    --text:#e4ecf7; --muted:#90a1bd; --dim:#6b7c98;
    --white:#f3f7fc; --ink:#c7d4e6;
    --accent:#3b82f6; --accent-bright:#60a5fa; --accent-deep:#2563eb;
    --accent-soft:rgba(59,130,246,.13); --accent-line:rgba(96,165,250,.35);
    --warn:#f6c768; --warn-soft:rgba(246,199,104,.10);
    --mono:"JetBrains Mono",ui-monospace,Consolas,monospace;
    --sans:"Public Sans",system-ui,sans-serif;
    --display:"Fraunces",Georgia,serif;
  }
  *{box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{
    margin:0; font-family:var(--sans); color:var(--text); line-height:1.62;
    background:
      radial-gradient(1100px 600px at 82% -8%, rgba(37,99,235,.16), transparent 60%),
      radial-gradient(900px 500px at 0% 0%, rgba(59,130,246,.07), transparent 55%),
      var(--bg);
    -webkit-font-smoothing:antialiased;
  }
  a{color:var(--accent-bright); text-decoration:none}
  a:hover{text-decoration:underline; text-underline-offset:3px}

  .wrap{display:grid; grid-template-columns:262px minmax(0,1fr); gap:0; max-width:1180px; margin:0 auto}

  /* ---- sidebar ---- */
  .toc{position:sticky; top:0; align-self:start; height:100vh; overflow-y:auto;
       padding:34px 22px 40px; border-right:1px solid var(--border-soft)}
  .brand{display:flex; align-items:center; gap:12px; margin-bottom:6px}
  .brand svg{flex:none; filter:drop-shadow(0 4px 12px rgba(37,99,235,.4))}
  .brand .name{font-family:var(--display); font-weight:600; font-size:1.16rem; color:var(--white); line-height:1.1}
  .brand .ver{font-family:var(--mono); font-size:.62rem; color:var(--dim); letter-spacing:.06em}
  .toc nav{margin-top:24px; display:flex; flex-direction:column; gap:1px}
  .toc nav a{color:var(--muted); font-size:.83rem; padding:6px 11px; border-radius:7px;
             border-left:2px solid transparent; transition:.15s}
  .toc nav a:hover{color:var(--text); background:rgba(255,255,255,.03); text-decoration:none}
  .toc nav a.sub{padding-left:24px; font-size:.78rem; color:var(--dim)}
  .toc nav a.active{color:var(--accent-bright); background:var(--accent-soft); border-left-color:var(--accent)}
  .toc .grp{font-family:var(--mono); font-size:.6rem; letter-spacing:.16em; text-transform:uppercase;
            color:var(--dim); margin:18px 11px 7px}

  /* ---- main ---- */
  main{padding:34px 50px 120px; min-width:0}
  section{scroll-margin-top:24px; margin-bottom:30px}
  .hero{padding:18px 0 26px; border-bottom:1px solid var(--border-soft); margin-bottom:34px}
  .hero h1{font-family:var(--display); font-weight:600; font-size:2.7rem; line-height:1.02;
           margin:0 0 14px; color:var(--white); letter-spacing:-.01em}
  .hero p{font-size:1.06rem; color:var(--ink); max-width:64ch; margin:0}
  .hero .lede-tag{font-family:var(--mono); font-size:.7rem; letter-spacing:.22em; text-transform:uppercase;
                  color:var(--accent-bright); margin-bottom:18px}

  h2{font-family:var(--display); font-weight:600; font-size:1.62rem; color:var(--white);
     margin:0 0 4px; letter-spacing:-.01em}
  .h2-rule{display:flex; align-items:baseline; gap:14px; margin:46px 0 18px;
           padding-bottom:11px; border-bottom:1px solid var(--border)}
  .h2-rule .num{font-family:var(--mono); font-size:.8rem; color:var(--accent); font-weight:500}
  h3{font-family:var(--sans); font-weight:600; font-size:1.04rem; color:var(--white); margin:26px 0 6px}
  p{margin:0 0 13px}
  .muted{color:var(--muted)}
  strong{color:var(--white); font-weight:600}

  code,kbd,.mono{font-family:var(--mono)}
  code{font-size:.84em; background:rgba(96,165,250,.10); color:#bcd4f5;
       padding:.12em .42em; border-radius:5px; border:1px solid rgba(96,165,250,.14)}
  kbd{font-family:var(--mono); font-size:.76em; background:#1a2740; color:var(--white);
      border:1px solid #31415f; border-bottom-width:2px; border-radius:6px; padding:.16em .5em;
      white-space:nowrap}

  ul{margin:0 0 14px; padding-left:0; list-style:none}
  ul li{position:relative; padding-left:20px; margin-bottom:7px}
  ul li::before{content:""; position:absolute; left:3px; top:.62em; width:6px; height:6px;
                border-radius:50%; background:var(--accent); opacity:.7}

  /* feature cards */
  .cards{display:grid; grid-template-columns:repeat(auto-fit,minmax(230px,1fr)); gap:14px; margin:8px 0 14px}
  .card{background:linear-gradient(180deg,var(--panel),var(--panel-solid));
        border:1px solid var(--border); border-radius:13px; padding:17px 18px}
  .card h4{margin:0 0 5px; font-size:.97rem; color:var(--white); display:flex; align-items:center; gap:8px}
  .card h4 .dot{width:7px;height:7px;border-radius:50%;background:var(--accent);flex:none}
  .card p{font-size:.85rem; color:var(--muted); margin:0}
  .card .kb{margin-top:9px}

  /* callouts */
  .note{border-radius:12px; padding:15px 18px; margin:16px 0; font-size:.9rem;
        border:1px solid var(--accent-line); background:var(--accent-soft)}
  .note.warn{border-color:rgba(246,199,104,.4); background:var(--warn-soft)}
  .note .tag{font-family:var(--mono); font-size:.62rem; letter-spacing:.16em; text-transform:uppercase;
             color:var(--accent-bright); display:block; margin-bottom:5px}
  .note.warn .tag{color:var(--warn)}
  .note p{margin:0}

  /* DB reference */
  .db{background:linear-gradient(180deg,var(--panel),var(--panel-solid));
      border:1px solid var(--border); border-radius:14px; padding:0; margin:16px 0; overflow:hidden}
  .db-head{display:flex; flex-wrap:wrap; align-items:center; gap:10px 14px; padding:16px 20px;
           border-bottom:1px solid var(--border-soft); background:rgba(255,255,255,.015)}
  .db-head .fname{font-family:var(--mono); font-weight:700; color:var(--white); font-size:.96rem}
  .db-head .loc{font-family:var(--mono); font-size:.68rem; color:var(--dim);
                border:1px solid var(--border); border-radius:20px; padding:2px 9px}
  .db-head .loc.net{color:var(--accent-bright); border-color:var(--accent-line)}
  .db-desc{padding:13px 20px 4px; color:var(--ink); font-size:.9rem}
  table{width:100%; border-collapse:collapse; font-size:.85rem}
  table th{text-align:left; font-family:var(--mono); font-weight:500; font-size:.64rem;
           letter-spacing:.13em; text-transform:uppercase; color:var(--dim);
           padding:10px 20px; border-bottom:1px solid var(--border-soft)}
  table td{padding:9px 20px; border-bottom:1px solid var(--border-soft); vertical-align:top}
  table tr:last-child td{border-bottom:none}
  table td.t{font-family:var(--mono); color:var(--accent-bright); white-space:nowrap; font-size:.82rem}
  table td.d{color:var(--muted)}
  table tr:hover td{background:rgba(96,165,250,.04)}

  .foot{margin-top:60px; padding-top:22px; border-top:1px solid var(--border-soft);
        color:var(--dim); font-size:.8rem}

  /* load animation */
  .reveal{opacity:0; transform:translateY(10px); animation:rise .6s cubic-bezier(.2,.7,.3,1) forwards}
  @keyframes rise{to{opacity:1; transform:none}}

  @media (max-width:860px){
    .wrap{grid-template-columns:1fr}
    .toc{position:static; height:auto; border-right:none; border-bottom:1px solid var(--border-soft)}
    .toc nav{display:none}
    main{padding:26px 22px 90px}
    .hero h1{font-size:2.1rem}
  }
</style>
</head>
<body>
<div class="wrap">

  <aside class="toc">
    <div class="brand">
      <svg width="40" height="40" viewBox="0 0 100 100" aria-hidden="true">
        <rect x="3" y="3" width="94" height="94" rx="22" fill="#0f1c33" stroke="#2b3a57"/>
        <ellipse cx="50" cy="42" rx="30" ry="10" fill="#2563eb"/>
        <ellipse cx="50" cy="42" rx="17" ry="5.5" fill="#60a5fa"/>
        <path d="M20 42 V68 a30 10 0 0 0 60 0 V42" fill="none" stroke="#eef4fb" stroke-width="3"/>
        <ellipse cx="48" cy="30" rx="30" ry="10" fill="#f3f7fc" transform="rotate(-11 48 30)"/>
      </svg>
      <div>
        <div class="name">Edge&nbsp;Profile&nbsp;Pry</div>
        <div class="ver">GUIDE · v1.0</div>
      </div>
    </div>

    <nav id="nav">
      <span class="grp">Using the app</span>
      <a href="#start">Getting started</a>
      <a href="#safety">The work-on-copy model</a>
      <a href="#interface">The interface</a>
      <a href="#editing">Editing data</a>
      <a href="#tools">Tools</a>
      <a href="#export">Exporting</a>
      <span class="grp">Reference</span>
      <a href="#reading">Reading the values</a>
      <a href="#databases">The databases</a>
      <a href="#db-webdata" class="sub">Web Data</a>
      <a href="#db-login" class="sub">Login Data</a>
      <a href="#db-history" class="sub">History</a>
      <a href="#db-cookies" class="sub">Cookies</a>
      <a href="#db-favicons" class="sub">Favicons</a>
      <a href="#db-misc" class="sub">Top Sites &amp; others</a>
      <a href="#db-network" class="sub">Network policies</a>
      <a href="#caveats">Caveats</a>
    </nav>
  </aside>

  <main>
    <header class="hero reveal">
      <div class="lede-tag">User guide &amp; database reference</div>
      <h1>Prying open an Edge profile</h1>
      <p>Edge Profile Pry opens the SQLite databases that Microsoft Edge (and other Chromium
      browsers) keep inside a user profile, decrypts what it can, and lets you read or edit
      the contents safely. This guide covers how to drive the app, then explains what each
      database and its tables actually hold.</p>
    </header>

    <!-- ===================== USING ===================== -->
    <section id="start">
      <div class="h2-rule"><span class="num">01</span><h2>Getting started</h2></div>
      <p>There are two ways to open a database, both under the <strong>File</strong> menu:</p>
      <ul>
        <li><strong>Open from Edge profile…</strong> <kbd>Ctrl</kbd>+<kbd>O</kbd> — the main route.
        It scans every Edge channel (stable, Beta, Dev, Canary), lists each profile and the known
        databases inside it, and opens the one you pick. If no profiles are found it shows the
        exact folders it searched.</li>
        <li><strong>Open file…</strong> <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> — for any
        SQLite file by path, including a copy you've set aside or a database from another browser.</li>
      </ul>
      <p>Recently opened files are listed under <strong>File → Recent files</strong>. Each open
      database gets its own tab, and you can drag-and-drop a file onto the window to open it.</p>
    </section>

    <section id="safety">
      <div class="h2-rule"><span class="num">02</span><h2>The work-on-copy model</h2></div>
      <p>By default Pry never touches the live profile. When you open a database it copies the
      file to a temporary working location and opens <em>that</em>. You read and edit the copy;
      the browser's real file is untouched.</p>
      <div class="note">
        <span class="tag">How writing back works</span>
        <p>Edits are saved to the working copy. To push changes onto the live file, use
        <strong>Copy back to live</strong> — which first writes a <code>.bak</code> of the
        original next to it. Close Edge before copying back, or the file may be locked.</p>
      </div>
      <p>This is why you can experiment freely: nothing reaches the profile until you explicitly
      copy back. The toggle <strong>Tools → Work on copy</strong> controls the behaviour if you
      ever want to open a file in place.</p>
    </section>

    <section id="interface">
      <div class="h2-rule"><span class="num">03</span><h2>The interface</h2></div>
      <p>Each document tab has two views.</p>
      <h3>Data tab</h3>
      <p>The table list sits on the left; pick a table to load its rows into the grid. Above the
      grid, the <strong>filter</strong> box narrows rows to those containing your text. The
      <strong>schema</strong> expander shows the table's <code>CREATE</code> statement.</p>
      <ul>
        <li><strong>Column rendering</strong> — right-click a column header to change how it's
        shown: decode a BLOB, render an integer as a timestamp, interpret a sync
        <code>model_type</code>, or treat a value as plain numeric. Your choices, plus column
        width and order, are remembered per table.</li>
        <li><strong>Cell editing</strong> — double-click a cell to edit. <strong>Save changes</strong>
        writes edits to the working copy in one transaction; <strong>Reload</strong> discards
        unsaved edits.</li>
      </ul>
      <h3>SQL tab</h3>
      <p>Run arbitrary SQL against the working copy. Read queries always work; statements that
      write are blocked unless <strong>Danger mode</strong> is on (a deliberate guard against an
      accidental <code>UPDATE</code> or <code>DELETE</code>).</p>
      <h3>BLOB viewer</h3>
      <p>Double-click a BLOB cell to open it in a viewer with five lenses on the same bytes:</p>
      <div class="cards">
        <div class="card"><h4><span class="dot"></span>Decrypted</h4><p>Runs the bytes through Edge's
          encryption (v10/v11 AES-GCM) and shows the plaintext, where a key is available.</p></div>
        <div class="card"><h4><span class="dot"></span>Protobuf</h4><p>Walks the bytes as a protocol-buffer
          message — used heavily by sync metadata.</p></div>
        <div class="card"><h4><span class="dot"></span>JSON</h4><p>Pretty-prints the value if it parses as JSON.</p></div>
        <div class="card"><h4><span class="dot"></span>Text</h4><p>UTF-8 / Latin-1 decode for human-readable strings.</p></div>
        <div class="card"><h4><span class="dot"></span>Hex</h4><p>The raw byte dump, always available as a fallback.</p></div>
      </div>
    </section>

    <section id="editing">
      <div class="h2-rule"><span class="num">04</span><h2>Editing data</h2></div>
      <ul>
        <li><strong>Ordinary tables</strong> are targeted by their hidden <code>rowid</code>, so
        edits, inserts and deletes always land on the right row.</li>
        <li><strong>WITHOUT ROWID tables</strong> (such as <code>autofill</code>) have no
        <code>rowid</code>; Pry matches rows on their declared primary key instead, using each
        row's original key values — so even editing a key column targets the right row. If you
        change a key to one that already exists, the save fails and the whole transaction rolls
        back.</li>
      </ul>
      <div class="note warn">
        <span class="tag">Safety net</span>
        <p>There's no per-cell undo once <strong>Save changes</strong> runs. The
        <code>.bak</code> created by <strong>Copy back to live</strong> is the file-level
        rollback. Keep it until you're sure.</p>
      </div>
    </section>

    <section id="tools">
      <div class="h2-rule"><span class="num">05</span><h2>Tools</h2></div>
      <div class="cards">
        <div class="card"><h4><span class="dot"></span>Search all tables</h4>
          <p>Substring search across every table in every open file (or just the active one),
          case-sensitive and whole-cell options. Double-click a hit to jump to that file, table
          and row.</p><div class="kb"><kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd></div></div>
        <div class="card"><h4><span class="dot"></span>Timeline</h4>
          <p>Scans every table for timestamp-like columns, auto-detects the epoch, and merges
          everything into one chronological list — "what happened on this date" across visits,
          downloads, logins, cookies and more.</p></div>
        <div class="card"><h4><span class="dot"></span>Cookie viewer</h4>
          <p>A purpose-built read of the <code>cookies</code> table: decrypts values inline,
          renders expiry and flags legibly, and can copy a value or reconstruct a
          <code>Set-Cookie</code> header.</p></div>
        <div class="card"><h4><span class="dot"></span>Sync inspector</h4>
          <p>Parses the protobuf sync-metadata blobs into readable fields, so you can see what
          Chromium tracks for syncing each record.</p></div>
      </div>
    </section>

    <section id="export">
      <div class="h2-rule"><span class="num">06</span><h2>Exporting</h2></div>
      <p>Any loaded table or query result can be exported to <strong>CSV</strong>,
      <strong>JSON</strong>, or <strong>SQL</strong> <code>INSERT</code> statements. JSON values
      are pretty-printed; BLOBs are emitted in a portable form.</p>
    </section>

    <!-- ===================== REFERENCE ===================== -->
    <section id="reading">
      <div class="h2-rule"><span class="num">07</span><h2>Reading the values</h2></div>
      <p>A few conventions run through almost every Chromium database. Knowing them makes the raw
      tables readable.</p>
      <h3>Timestamps</h3>
      <p>Most columns ending in <code>_utc</code> or <code>_time</code> use <strong>WebKit time</strong>:
      microseconds since <code>1601-01-01 00:00 UTC</code> — not the Unix epoch. A few columns
      elsewhere use Unix seconds or milliseconds. The grid's timestamp rendering and the Timeline
      tool detect the right epoch by magnitude, so you rarely convert by hand.</p>
      <h3>Encryption</h3>
      <p>Passwords, cookie values, stored tokens and card numbers aren't in plaintext. They're
      AES-256-GCM blobs whose key is unwrapped from the profile's <code>Local State</code> via
      Windows DPAPI. Pry decrypts the common <code>v10</code>/<code>v11</code> forms. The newer
      <code>v20</code> "App-Bound" form can't be decrypted without elevated OS cooperation, and is
      flagged rather than mis-decoded.</p>
      <h3>Protobuf &amp; sync metadata</h3>
      <p>Tables ending in <code>_sync_metadata</code>, and many <code>meta</code>-style blobs,
      store serialized protocol buffers rather than text. Use the BLOB viewer's Protobuf lens or
      the Sync Inspector to read them.</p>
      <div class="note">
        <span class="tag">Schema varies</span>
        <p>Exact table and column names drift between Chromium versions and Edge releases. The
        descriptions below name the stable, long-lived tables; your profile may have extra ones,
        renamed columns, or a different <code>meta.version</code>.</p>
      </div>
    </section>

    <section id="databases">
      <div class="h2-rule"><span class="num">08</span><h2>The databases</h2></div>
      <p>A profile is a folder (e.g. <code>…\User Data\Default\</code>). Most databases sit in its
      root; a few network-related ones live in the <code>Network\</code> subfolder. Below, each
      file is described with the tables worth knowing.</p>

      <!-- Web Data -->
      <div class="db" id="db-webdata">
        <div class="db-head"><span class="fname">Web Data</span><span class="loc">profile root</span></div>
        <div class="db-desc">Form autofill, saved addresses and payment cards, search engines, and
          service tokens — everything behind Edge's autofill and the address bar's keyword search.</div>
        <table>
          <thead><tr><th>Table</th><th>What it holds</th></tr></thead>
          <tbody>
            <tr><td class="t">autofill</td><td class="d">Text you've typed into form fields, as name/value pairs with a use count and first/last-used dates. A WITHOUT ROWID table keyed on (name, value).</td></tr>
            <tr><td class="t">addresses</td><td class="d">Saved autofill profiles — names, street addresses, phone, email. Older schemas split these across <code>autofill_profiles</code> and companion tables.</td></tr>
            <tr><td class="t">credit_cards</td><td class="d">Locally saved payment cards. The card number is stored encrypted; expiry and nickname are visible.</td></tr>
            <tr><td class="t">masked_credit_cards, server_card_metadata</td><td class="d">Metadata for cards held in your account (server-side); the full number is not stored locally.</td></tr>
            <tr><td class="t">keywords</td><td class="d">Search engines and address-bar keyword shortcuts — name, keyword, search URL, favicon, last-used.</td></tr>
            <tr><td class="t">token_service</td><td class="d">Encrypted OAuth/service tokens for signed-in services.</td></tr>
            <tr><td class="t">*_sync_metadata, meta</td><td class="d">Protobuf sync state and the schema version.</td></tr>
          </tbody>
        </table>
      </div>

      <!-- Login Data -->
      <div class="db" id="db-login">
        <div class="db-head"><span class="fname">Login Data</span><span class="loc">profile root</span></div>
        <div class="db-desc">Saved site passwords and the password manager's bookkeeping. The
          password values are encrypted.</div>
        <table>
          <thead><tr><th>Table</th><th>What it holds</th></tr></thead>
          <tbody>
            <tr><td class="t">logins</td><td class="d">One row per saved credential: origin and form URLs, username, encrypted password, signon realm, created/last-used dates, use count, and whether the site was blocklisted for saving.</td></tr>
            <tr><td class="t">insecure_credentials</td><td class="d">Credentials flagged as leaked, phished, weak, or reused by the safety check.</td></tr>
            <tr><td class="t">password_notes</td><td class="d">Free-text notes attached to a saved credential.</td></tr>
            <tr><td class="t">stats, meta</td><td class="d">Per-site usage statistics and schema version.</td></tr>
          </tbody>
        </table>
      </div>

      <!-- History -->
      <div class="db" id="db-history">
        <div class="db-head"><span class="fname">History</span><span class="loc">profile root</span></div>
        <div class="db-desc">Browsing history, downloads, and address-bar search terms. Often the
          largest database in a profile.</div>
        <table>
          <thead><tr><th>Table</th><th>What it holds</th></tr></thead>
          <tbody>
            <tr><td class="t">urls</td><td class="d">Every distinct URL visited — title, total visit count, how many times it was typed directly, and last-visit time.</td></tr>
            <tr><td class="t">visits</td><td class="d">Individual visit events: which URL, when, which visit it came from, the transition type (typed, link, reload, form-submit…) as a bit-field, and dwell duration.</td></tr>
            <tr><td class="t">keyword_search_terms</td><td class="d">The actual terms you searched via the address bar, linked to the search URL.</td></tr>
            <tr><td class="t">downloads</td><td class="d">Downloaded files — target path, source URL, start/end time, bytes received/total, state, danger type, and MIME type.</td></tr>
            <tr><td class="t">downloads_url_chains</td><td class="d">The redirect chain each download came through.</td></tr>
            <tr><td class="t">segments, segment_usage</td><td class="d">Scoring data behind "most-visited" suggestions.</td></tr>
          </tbody>
        </table>
      </div>

      <!-- Cookies -->
      <div class="db" id="db-cookies">
        <div class="db-head"><span class="fname">Cookies</span><span class="loc net">Network\ subfolder</span></div>
        <div class="db-desc">Every stored cookie. Best read through <strong>Tools → Cookie viewer</strong>,
          which decrypts and formats the contents.</div>
        <table>
          <thead><tr><th>Table / column</th><th>What it holds</th></tr></thead>
          <tbody>
            <tr><td class="t">cookies</td><td class="d">One row per cookie: <code>host_key</code>, <code>name</code>, <code>path</code>, expiry and last-access times, and flags for secure / httponly / samesite / priority / source port.</td></tr>
            <tr><td class="t">encrypted_value</td><td class="d">The cookie's value, encrypted (the plaintext <code>value</code> column is normally empty). Pry decrypts it.</td></tr>
            <tr><td class="t">meta.version</td><td class="d">When ≥ 24 (Edge/Chrome 130+), each decrypted value is prefixed with a 32-byte hash of the host that must be stripped — Pry handles this automatically.</td></tr>
          </tbody>
        </table>
      </div>

      <!-- Favicons -->
      <div class="db" id="db-favicons">
        <div class="db-head"><span class="fname">Favicons</span><span class="loc">profile root</span></div>
        <div class="db-desc">The small site icons shown on tabs, bookmarks and history.</div>
        <table>
          <thead><tr><th>Table</th><th>What it holds</th></tr></thead>
          <tbody>
            <tr><td class="t">favicons</td><td class="d">One row per icon source — the icon's own URL and type.</td></tr>
            <tr><td class="t">favicon_bitmaps</td><td class="d">The actual image bytes (PNG) at each size, with width/height and last-updated time. View via the BLOB viewer.</td></tr>
            <tr><td class="t">icon_mapping</td><td class="d">Links page URLs to the icon they use.</td></tr>
          </tbody>
        </table>
      </div>

      <!-- Misc -->
      <div class="db" id="db-misc">
        <div class="db-head"><span class="fname">Top Sites · Shortcuts · Network Action Predictor</span><span class="loc">profile root</span></div>
        <div class="db-desc">Smaller databases behind the new-tab grid and address-bar prediction.</div>
        <table>
          <thead><tr><th>File / table</th><th>What it holds</th></tr></thead>
          <tbody>
            <tr><td class="t">Top Sites → top_sites</td><td class="d">The most-visited sites shown on the new-tab page, with a rank.</td></tr>
            <tr><td class="t">Shortcuts → omni_box_shortcuts</td><td class="d">Learned address-bar autocompletions — what you typed, what you chose, and how often.</td></tr>
            <tr><td class="t">Network Action Predictor</td><td class="d">Statistics linking partial address-bar text to the URL you usually pick, used to pre-connect or prefetch.</td></tr>
          </tbody>
        </table>
      </div>

      <!-- Network -->
      <div class="db" id="db-network">
        <div class="db-head"><span class="fname">Reporting and NEL · Trust Tokens</span><span class="loc net">Network\ subfolder</span></div>
        <div class="db-desc">Network-policy and anti-fraud state maintained by the network stack.</div>
        <table>
          <thead><tr><th>File / table</th><th>What it holds</th></tr></thead>
          <tbody>
            <tr><td class="t">Reporting and NEL → reporting_endpoints</td><td class="d">Endpoints sites registered to receive browser-generated reports.</td></tr>
            <tr><td class="t">Reporting and NEL → nel_policies</td><td class="d">Network Error Logging policies — which origins asked the browser to report network failures, and how often.</td></tr>
            <tr><td class="t">Trust Tokens → trust_tokens</td><td class="d">Private State Tokens (formerly Trust Tokens) per issuer — anti-fraud tokens proving "a real browser was here" without identifying you.</td></tr>
          </tbody>
        </table>
      </div>

      <p class="muted" style="font-size:.85rem">Profiles also contain non-SQLite files Pry doesn't
      open — <code>Bookmarks</code>, <code>Preferences</code> and <code>Secure Preferences</code>
      are JSON — plus many small auxiliary databases that vary by version.</p>
    </section>

    <section id="caveats">
      <div class="h2-rule"><span class="num">09</span><h2>Caveats</h2></div>
      <ul>
        <li><strong>v20 / App-Bound encryption</strong> can't be decrypted without elevated OS
        cooperation. Pry detects and labels these rather than guessing.</li>
        <li><strong>Locked files</strong> — if Edge is running it may hold a lock. The work-on-copy
        model usually reads fine anyway, but close Edge before copying back.</li>
        <li><strong>Decryption is per-user</strong> — DPAPI only unwraps the key when Pry runs as
        the same Windows user who owns the profile. Another user's profile won't decrypt.</li>
        <li><strong>Schema drift</strong> — treat the table notes here as a guide, not a contract;
        names and columns change across releases.</li>
      </ul>
      <div class="note warn">
        <span class="tag">Use responsibly</span>
        <p>This tool reads passwords, cookies and history. Only inspect profiles you own and have
        the right to access.</p>
      </div>
    </section>

    <div class="foot">Edge Profile Pry · user guide &amp; database reference · v1.0</div>
  </main>
</div>

<script>
  // scrollspy: highlight the current section in the contents rail
  const links = [...document.querySelectorAll('#nav a')];
  const map = new Map(links.map(a => [a.getAttribute('href').slice(1), a]));
  const obs = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        links.forEach(l => l.classList.remove('active'));
        const a = map.get(e.target.id);
        if (a) a.classList.add('active');
      }
    });
  }, { rootMargin: '0px 0px -75% 0px', threshold: 0 });
  document.querySelectorAll('section[id]').forEach(s => obs.observe(s));

  // stagger the section reveals
  document.querySelectorAll('main section').forEach((s, i) => {
    s.classList.add('reveal');
    s.style.animationDelay = (0.04 * i + 0.05) + 's';
  });
</script>
</body>
</html>