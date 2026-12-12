/*
 * Greenhouse Job Matcher - paste into the browser console (F12 > Console).
 *
 * Works on:
 *   - my.greenhouse.io job SEARCH pages (the job-seeker portal)
 *   - company boards: boards.greenhouse.io/<company> and job-boards.greenhouse.io/<company>
 *
 * It reads the jobs, scores each one against the PROFILE in the CONFIG section below,
 * and shows a ranked panel on the page (clickable links) plus a table in the console.
 * Results are also saved in window.__jobMatches.
 *
 * It never logs in, applies, or sends your profile anywhere. Network requests go only to
 * Greenhouse's public job-board API or to pages on the site you are already viewing.
 * Read the code before pasting anything into your console.
 */
(async () => {
  'use strict';

  if (window.top !== window.self) {
    console.warn(`[JobMatch] You are running inside an embedded frame (${location.hostname}). In the Console, set the context dropdown (top-left, next to the eye icon) to "top", then paste again.`);
    return;
  }

  // ===== CONFIG START =====
  // Everything between CONFIG START and CONFIG END is the part you edit.
  // The defaults are an example profile (entry-level ML / data / AI roles in India).
  const CONFIG = {
    TOP_N: 20,                    // how many results to show
    MIN_SCORE: 25,                // hide anything below this
    BOARD_FALLBACK_MAX: 30,       // company boards: max job pages read if the job-feed API is blocked
    DETAIL_MAX: 30,               // my.greenhouse.io: full descriptions fetched for the best title matches
  };

  // [label, weight, regex]. Built only from skills listed on the resume.
  const SKILLS = [
    ['Python', 3, 'python'],
    ['PyTorch', 4, 'pytorch'],
    ['TensorFlow/Keras', 2, 'tensorflow|keras'],
    ['scikit-learn', 2, 'scikit[- ]?learn|sklearn'],
    ['XGBoost', 1, 'xgboost'],
    ['Machine Learning', 4, 'machine learning|\\bml\\b'],
    ['Deep Learning', 3, 'deep learning|neural network'],
    ['NLP', 3, '\\bnlp\\b|natural language'],
    ['LLMs', 4, '\\bllms?\\b|large language model'],
    ['GenAI', 3, 'generative ai|genai|gen ai'],
    ['RAG', 4, '\\brag\\b|retrieval[- ]augmented'],
    ['Embeddings', 2, 'embeddings?'],
    ['Vector search', 2, 'faiss|vector (db|database|store|search)|semantic search|pinecone|weaviate|chroma'],
    ['Fine-tuning/LoRA', 3, 'fine[- ]?tun|\\blora\\b|qlora|\\bpeft\\b'],
    ['LangChain', 2, 'langchain|llamaindex|llama[- ]index'],
    ['Prompt engineering', 2, 'prompt engineering|prompting'],
    ['Reinforcement Learning', 3, 'reinforcement learning|\\brl\\b|\\brlhf\\b'],
    ['Computer Vision', 3, 'computer vision|opencv|\\byolo|object detection|image (classification|recognition)'],
    ['Federated Learning', 2, 'federated'],
    ['SQL', 2, '\\bsql\\b|postgres|sqlite|mysql'],
    ['pandas/NumPy', 2, 'pandas|numpy'],
    ['C++', 1, 'c\\+\\+'],
    ['Git', 1, '\\bgit\\b|github'],
    ['Evaluation', 2, 'model evaluation|evaluation metrics|\\bevals?\\b|a/b test'],
    ['Statistics', 1.5, 'statistic'],
    ['ETL/pipelines', 1, '\\betl\\b|data pipeline'],
  ].map(([label, w, src]) => ({ label, w, re: new RegExp(src, 'i') }));

  // Common JD requirements that are NOT on the resume. They reduce the score a little
  // and show up as "missing". (If you genuinely have one, add it to SKILLS and your resume.)
  const GAPS = [
    ['Java', 1, '\\bjava\\b'], ['Scala', 1, '\\bscala\\b'], ['Go', 1, '\\bgolang\\b|\\bgo\\b (developer|programming|language)'],
    ['Rust', 1, '\\brust\\b'], ['Kubernetes', 1, 'kubernetes|\\bk8s\\b'], ['Docker', 0.5, 'docker'],
    ['AWS', 1, '\\baws\\b|amazon web services|sagemaker'], ['GCP', 1, '\\bgcp\\b|google cloud|vertex ai'],
    ['Azure', 1, 'azure'], ['Spark', 1, '\\bspark\\b|pyspark|databricks'], ['Airflow', 1, 'airflow'],
    ['Kafka', 1, 'kafka'], ['MLOps', 1, 'mlops|mlflow|kubeflow'], ['Tableau/Power BI', 1, 'tableau|power ?bi'],
    ['CUDA', 1, '\\bcuda\\b'], ['Distributed training', 1, 'distributed training|deepspeed|\\bray\\b'],
    ['Hugging Face', 1, 'hugging ?face'], ['TypeScript/React', 1, 'typescript|\\breact\\b'],
  ].map(([label, w, src]) => ({ label, w, re: new RegExp(src, 'i') }));

  const TITLE_STRONG = [
    /machine learning|\bml\b/, /\bai\b|artificial intelligence/, /data scien/, /applied scien/,
    /research (engineer|scientist|intern|associate)/, /\bnlp\b|natural language/, /\bllm\b|genai|generative/,
    /computer vision/, /deep learning/,
  ];
  const TITLE_MEDIUM = [/data (analyst|engineer)/, /software (engineer|developer)|\bsde\b|\bswe\b/, /analytics|business intelligence|\bbi\b/, /python/, /backend/];
  const TITLE_NEGATIVE = /\b(sales|marketing|recruit\w*|talent|account (executive|manager)|customer (success|support)|finance|legal|counsel|hr|people ops|designer|writer|accountant|payroll|procurement)\b/;

  const SENIOR_TITLE = /\b(senior|sr\.?|staff|principal|lead|manager|head|director|vp|architect|distinguished)\b/;
  const ENTRY_TITLE = /\b(intern|internship|new grad|graduate|entry[- ]level|junior|jr\.?|trainee|fresher|early career|campus|apprentice)\b/;
  const ENTRY_TEXT = /\b(new grad(uate)?s?|recent graduates?|fresh graduates?|freshers?|entry[- ]level|early[- ]career|internship|interns?|junior|trainee|campus hire)\b/;

  // --- experience parsing ---
  const NUMW = { one: 1, two: 2, three: 3, four: 4, five: 5, six: 6, seven: 7, eight: 8, nine: 9, ten: 10, twelve: 12, fifteen: 15 };
  const toNum = (x) => (/^\d+$/.test(x) ? +x : NUMW[x.toLowerCase()]);
  const NUM = '(\\d{1,2}|one|two|three|four|five|six|seven|eight|nine|ten|twelve|fifteen)';
  // groups: 1 = "up to", 2 = min, 3 = "+", 4 = max (range), 5 = "+" after range
  const YEARS_RE = new RegExp('\\b(up to\\s+)?(?:(?:a )?(?:minimum|min\\.?|at least)\\s+(?:of\\s+)?)?' + NUM +
    '\\s*(\\+|plus)?\\s*(?:(?:-|\\u2013|\\u2014|to)\\s*' + NUM + '\\s*(\\+)?)?\\s*(?:years?|yrs?)\\b', 'gi');
  const EXP_HISTORY = /founded|since \d{4}|for (over|more than|the (last|past)) |in business|years ago|years old|over the (last|past)|history of|decades|established in|vest|equity|warranty|probation|notice period|visa|valid for|funding/;
  const EXP_CONTEXT = /experience|\bexp\b|background|expertise|hands[- ]on|professional|industry|working|work(ed)? (with|in)|building|developing|developer|engineering|programming|software|machine learning|\bml\b|\bai\b|research|analytics|relevant|proven|practical|minimum|at least|\bmin\b/;
  const SOFT_NEAR = /prefer|nice to have|a plus|bonus|ideally|desirable|good to have|advantage|optional/;
  const SOFT_HDR = ['preferred qualifications', 'preferred skills', 'preferred experience', 'nice to have', 'bonus points', 'good to have', 'desirable', 'bonus:'];
  const HARD_HDR = ['minimum qualifications', 'basic qualifications', 'required qualifications', 'required skills', 'requirements', 'what you bring', 'must have', "what you'll need", 'what you will need', 'who you are'];

  const LOC_HOME = /bengaluru|bangalore|pune|mumbai|delhi|gurgaon|gurugram|noida|\bncr\b|bhubaneswar/;
  const LOC_INDIA_OTHER = /hyderabad|chennai|kolkata|ahmedabad|jaipur|india/;
  const NON_INDIA = /\b(us|usa|u\.s\.|united states|uk|united kingdom|europe|emea|canada|germany|france|australia|singapore|latam|americas|north america|apac)\b/;

  const DEAL_BREAKERS = ['security clearance', 'u.s. citizen', 'us citizen', 'must be located in the united states'];
  const PHD_REQUIRED = /ph\.?d\.?[^.\n]{0,30}(required|must)|(required|must)[^.\n]{0,30}ph\.?d/;
  // ===== CONFIG END =====

  // ===== SCORING START =====
  // Finds every "N years" mention, drops ones that are not about candidate experience
  // (company history, vesting, contracts) or are only "preferred", then uses the strictest requirement.
  function parseExperience(text) {
    const hard = [], soft = [];
    YEARS_RE.lastIndex = 0;
    let m;
    while ((m = YEARS_RE.exec(text))) {
      if (m[1]) continue; // "up to 3 years"
      const min = toNum(m[2]);
      const max = m[4] ? toNum(m[4]) : null;
      if (min == null || min > 20) continue;
      const i = m.index, e = i + m[0].length;
      // keyword checks look only at the same sentence/bullet as the match
      const sb = text.slice(Math.max(0, i - 60), i), sa = text.slice(e, e + 60);
      const sent = sb.slice(Math.max(sb.lastIndexOf('. '), sb.lastIndexOf('\u2022'), sb.lastIndexOf(';')) + 1) + ' ' + m[0] + ' ' + sa.split(/\. |\u2022|;/)[0];
      if (EXP_HISTORY.test(sent)) continue;
      if (!EXP_CONTEXT.test(text.slice(Math.max(0, i - 60), e + 70))) continue;
      const head = text.slice(0, i);
      const softIdx = Math.max(...SOFT_HDR.map((h) => head.lastIndexOf(h)));
      const hardIdx = Math.max(...HARD_HDR.map((h) => head.lastIndexOf(h)));
      const isSoft = softIdx > hardIdx || SOFT_NEAR.test(sent);
      const cand = { min, max, plus: !!(m[3] || m[5]), evidence: text.slice(Math.max(0, i - 35), e + 45).replace(/\s+/g, ' ').trim() };
      (isSoft ? soft : hard).push(cand);
    }
    const strictest = (arr) => arr.sort((x, y) => y.min - x.min)[0];
    if (hard.length) return { ...strictest(hard), soft: false };
    if (soft.length) return { ...strictest(soft), soft: true };
    return null;
  }
  const expLabel = (e) => (!e ? 'not stated' : `${e.min}${e.max != null ? '-' + e.max : e.plus ? '+' : ''} yrs${e.soft ? ' (preferred)' : ''}`);

  function locationScore(locRaw, remoteFlag, flags) {
    const loc = (locRaw || '').toLowerCase();
    const remote = remoteFlag || /remote|work from home|anywhere/.test(loc);
    if (LOC_HOME.test(loc)) return 10;
    if (remote) {
      if (/india/.test(loc) || !NON_INDIA.test(loc)) return 8;
      flags.push('Remote, may not be open to India');
      return 2;
    }
    if (LOC_INDIA_OTHER.test(loc)) return 5;
    if (!loc.trim()) return 4;
    flags.push('Location: ' + locRaw);
    return 0;
  }

  function scoreJob(job) {
    const title = (job.title || '').toLowerCase();
    const text = (title + ' \n ' + (job.description || '')).toLowerCase();
    const flags = [];

    // 1) Title fit (max 35)
    let t = 0;
    const strong = TITLE_STRONG.filter((r) => r.test(title)).length;
    if (strong) t = Math.min(35, 28 + 4 * (strong - 1));
    else if (TITLE_MEDIUM.some((r) => r.test(title))) t = 14;
    if (TITLE_NEGATIVE.test(title)) { t -= 25; flags.push('Non-tech title'); }

    // 2) Skill overlap (max 40)
    let mw = 0, xw = 0;
    const matched = [], missing = [];
    for (const s of SKILLS) if (s.re.test(text)) { mw += s.w; matched.push(s); }
    for (const g of GAPS) if (g.re.test(text)) { xw += g.w; missing.push(g.label); }
    matched.sort((a, b) => b.w - a.w);
    const ratio = mw + xw === 0 ? 0 : mw / (mw + 0.5 * xw);
    const coverage = Math.min(1, mw / 12);
    const skills = 40 * (0.6 * ratio + 0.4 * coverage);
    if (t === 14 && mw >= 12) t = 22; // generic title but clearly an ML role

    // 3) Seniority fit (max 15)
    const exp = parseExperience(text);
    let yrs = job.minYears != null ? job.minYears : (exp && !exp.soft ? exp.min : null);
    const lvl = /\b(iv|iii)\b/.test(title) ? 4 : /\bii\b/.test(title) ? 2 : null; // "Engineer III"
    if (lvl != null) yrs = Math.max(yrs == null ? 0 : yrs, lvl);
    const entry = ENTRY_TITLE.test(title) || ENTRY_TEXT.test(text.slice(0, 800));
    let sen;
    if (yrs == null) sen = entry ? 15 : 10;
    else sen = yrs <= 1 ? 15 : yrs === 2 ? 11 : yrs === 3 ? 5 : yrs === 4 ? 2 : 0;
    if (yrs != null && yrs >= 3) flags.push(yrs + '+ yrs required');
    if (SENIOR_TITLE.test(title)) { sen = 0; flags.push('Senior-level title'); }

    // 4) Location (max 10)
    const loc = locationScore(job.location, job.remote, flags);

    // 5) Penalties
    let pen = 0;
    for (const d of DEAL_BREAKERS) if (text.includes(d)) { pen += 25; flags.push('Deal-breaker: ' + d); break; }
    if (PHD_REQUIRED.test(text)) { pen += 15; flags.push('PhD required'); }

    let score = Math.max(0, Math.min(100, Math.round(t + skills + sen + loc - pen)));
    if (SENIOR_TITLE.test(title) || (yrs != null && yrs >= 5)) score = Math.min(score, 35); // not realistic for a fresher
    else if (yrs === 4) score = Math.min(score, 55);
    else if (yrs === 3) score = Math.min(score, 70);
    return { score, exp: job.minYears != null ? job.minYears + ' yrs (listed)' : expLabel(exp), expEvidence: exp ? exp.evidence : '', matched: matched.map((s) => s.label), missing, flags,
             parts: { title: Math.round(t), skills: Math.round(skills), seniority: sen, location: loc, penalty: pen } };
  }
  // ===== SCORING END =====

  // ---------- helpers ----------
  const log = (...a) => console.log('%c[JobMatch]', 'color:#0a7', ...a);
  const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
  const jitter = ([a, b]) => a + Math.random() * (b - a);
  const pretty = (slug) => slug.replace(/[-_]+/g, ' ').replace(/\b\w/g, (c) => c.toUpperCase());

  function htmlToText(html) {
    if (!html) return '';
    const doc = new DOMParser().parseFromString(html, 'text/html');
    doc.querySelectorAll('script,style').forEach((n) => n.remove());
    doc.body.querySelectorAll('p,li,div,br,h1,h2,h3,h4,h5,h6,tr').forEach((n) => n.after(' '));
    return (doc.body.textContent || '').replace(/\s+/g, ' ').trim();
  }
  async function getJSON(url) {
    const r = await fetch(url);
    if (!r.ok) throw new Error(url + ' -> HTTP ' + r.status);
    return r.json();
  }
  async function getText(url) {
    const r = await fetch(url, { credentials: 'same-origin', headers: { Accept: 'text/html,application/xhtml+xml' } });
    if (!r.ok) throw new Error(url + ' -> HTTP ' + r.status);
    return r.text();
  }

  // ---------- collectors ----------
  async function fromGreenhouse() {
    const slug = new URLSearchParams(location.search).get('for') || location.pathname.split('/').filter(Boolean)[0];
    if (!slug) throw new Error('Open a company board first, e.g. job-boards.greenhouse.io/<company>');
    const data = await getJSON(`https://boards-api.greenhouse.io/v1/boards/${slug}/jobs?content=true`);
    return data.jobs.map((j) => ({
      title: j.title, company: pretty(slug), location: (j.location && j.location.name) || '',
      url: j.absolute_url, description: htmlToText(htmlToText(j.content)),
    }));
  }

  // Pulls title/description/location out of a fetched job page: JSON-LD first, then
  // Inertia/React page data (data-page attribute), then plain visible text.
  function extractFromHtml(html) {
    const doc = new DOMParser().parseFromString(html, 'text/html');
    const out = { title: '', desc: '', loc: '', company: '' };
    doc.querySelectorAll('script[type="application/ld+json"]').forEach((sc) => {
      try {
        const arr = [].concat(JSON.parse(sc.textContent));
        const jp = arr.flatMap((x) => x['@graph'] || x).find((x) => x && x['@type'] === 'JobPosting');
        if (!jp) return;
        out.title = jp.title || out.title; out.desc = htmlToText(jp.description);
        const addr = [].concat(jp.jobLocation || [])[0];
        out.loc = (addr && addr.address && [addr.address.addressLocality, addr.address.addressCountry].filter(Boolean).join(', ')) || '';
        if (jp.jobLocationType === 'TELECOMMUTE') out.loc += ' Remote';
        if (jp.hiringOrganization && jp.hiringOrganization.name) out.company = jp.hiringOrganization.name;
      } catch (e) { /* ignore bad JSON-LD */ }
    });
    if (!out.desc) {
      const dp = doc.querySelector('[data-page]');
      if (dp) {
        try {
          const strs = [];
          (function walk(v) { if (typeof v === 'string') strs.push(v); else if (v && typeof v === 'object') Object.values(v).forEach(walk); })(JSON.parse(dp.getAttribute('data-page')));
          out.desc = htmlToText(htmlToText(strs.filter((x) => x.length > 40 && /\s/.test(x)).join(' . ')));
        } catch (e) { /* ignore */ }
      }
    }
    if (!out.desc) {
      doc.querySelectorAll('script,style,nav,header,footer').forEach((n) => n.remove());
      out.desc = (doc.body.textContent || '').replace(/\s+/g, ' ').trim();
    }
    return out;
  }

  // my.greenhouse.io (job-seeker portal): read the job cards on screen, then fetch full
  // descriptions (same-origin, allowed by the page's security policy) for the best title matches.
  async function fromGreenhouseSeeker() {
    const re = /^\/jobs\/([^/]+)\/(\d+)/;
    const found = new Map();
    document.querySelectorAll('a[href*="/jobs/"]').forEach((a) => {
      const m = re.exec(a.pathname);
      if (!m || found.has(m[2])) return;
      let card = a.closest('li, article, tr, [class*="card" i]') || a.parentElement || a;
      let lines = (card.innerText || card.textContent || '').split('\n').map((x) => x.trim()).filter(Boolean);
      if (lines.length > 15) { card = a; lines = (a.innerText || a.textContent || '').split('\n').map((x) => x.trim()).filter(Boolean); }
      const title = (a.innerText || a.textContent || '').split('\n')[0].trim() || lines[0] || '';
      if (!title) return;
      const locLines = lines.filter((l) => l !== title && l.length < 80 && /,|remote|hybrid|india|onsite/i.test(l));
      found.set(m[2], { title, company: pretty(m[1]), location: locLines.join('; '), url: a.origin + a.pathname, description: lines.join(' '), _path: a.pathname });
    });
    if (!found.size) throw new Error('No job cards found. Open the job SEARCH page on my.greenhouse.io (not the dashboard), apply your filters, scroll to load results, then run again.');
    const jobs = [...found.values()];
    const ranked = jobs.map((j) => [scoreJob(j).score, j]).sort((x, y) => y[0] - x[0]).slice(0, CONFIG.DETAIL_MAX);
    log(`Found ${jobs.length} jobs on screen; reading full descriptions for the best ${ranked.length}...`);
    let i = 0;
    for (const [, j] of ranked) {
      try {
        const x = await extractFromHtml(await getText(location.origin + j._path));
        if (x.desc) j.description = x.desc + ' ' + j.description;
        if (x.loc && !j.location) j.location = x.loc;
      } catch (e) { /* keep card text only */ }
      log(`${++i}/${ranked.length} ${j.title}`);
      await sleep(jitter([400, 900]));
    }
    return jobs;
  }

  async function fromBoardLinks() {
    const re = /\/jobs\/\d+/;
    const seen = new Set();
    const links = [...document.querySelectorAll('a[href]')].filter((a) => {
      const t = a.innerText.trim();
      if (a.origin !== location.origin || !re.test(a.pathname) || t.length < 6 || t.length > 140) return false;
      const key = a.origin + a.pathname;
      if (seen.has(key) || key === location.origin + location.pathname) return false;
      seen.add(key);
      return true;
    }).slice(0, CONFIG.BOARD_FALLBACK_MAX);
    if (!links.length) throw new Error('Could not find job links on this page.');
    log(`Fallback: reading ${links.length} job pages from this site...`);
    const jobs = [];
    for (const a of links) {
      try {
        const x = extractFromHtml(await getText(a.href));
        jobs.push({ title: x.title || a.innerText.split('\n')[0].trim(), company: x.company || location.hostname.replace(/^www\./, ''), location: x.loc, url: a.href, description: x.desc });
      } catch (e) { /* skip page */ }
      await sleep(250);
    }
    return jobs;
  }

  // ---------- output ----------
  function toCSV(rows) {
    const q = (v) => '"' + String(v == null ? '' : v).replace(/"/g, '""') + '"';
    return ['Score,Title,Company,Location,Experience,Matched,Missing,Flags,URL', ...rows.map((r) =>
      [r.score, r.title, r.company, r.location, r.exp, r.matched.join('; '), r.missing.join('; '), r.flags.join('; '), r.url].map(q).join(','))].join('\n');
  }

  function showPanel(rows) {
    const el = (tag, css, text) => { const n = document.createElement(tag); if (css) n.style.cssText = css; if (text) n.textContent = text; return n; };
    const old = document.getElementById('__jobmatch'); if (old) old.remove();
    const box = el('div', 'position:fixed;top:12px;right:12px;width:430px;max-height:88vh;overflow:auto;z-index:2147483647;background:#fff;color:#111;font:13px/1.4 system-ui,sans-serif;border:1px solid #bbb;border-radius:10px;box-shadow:0 8px 30px rgba(0,0,0,.3);padding:10px');
    box.id = '__jobmatch';
    const bar = el('div', 'display:flex;gap:8px;align-items:center;margin-bottom:8px');
    bar.appendChild(el('b', 'flex:1;font-size:14px', `Top matches (${rows.length})`));
    const btn = (label, fn) => { const b = el('button', 'cursor:pointer;border:1px solid #999;border-radius:6px;background:#f3f3f3;padding:2px 8px', label); b.onclick = fn; return b; };
    bar.appendChild(btn('Copy CSV', async (e) => { try { await navigator.clipboard.writeText(toCSV(rows)); e.target.textContent = 'Copied'; } catch (x) { e.target.textContent = 'Copy failed'; } }));
    bar.appendChild(btn('Close', () => box.remove()));
    box.appendChild(bar);
    rows.forEach((r, i) => {
      const card = el('div', 'padding:8px 0;border-top:1px solid #e5e5e5');
      const head = el('div', 'display:flex;gap:8px;align-items:flex-start');
      const color = r.score >= 70 ? '#1a7f37' : r.score >= 50 ? '#b7791f' : '#777';
      head.appendChild(el('span', `background:${color};color:#fff;border-radius:6px;padding:1px 7px;font-weight:700`, String(r.score)));
      const a = el('a', 'color:#0b57d0;font-weight:600;text-decoration:none', `${i + 1}. ${r.title}`);
      a.href = r.url; a.target = '_blank'; a.rel = 'noopener';
      head.appendChild(a);
      card.appendChild(head);
      card.appendChild(el('div', 'color:#555', [r.company, r.location].filter(Boolean).join(' | ')));
      card.appendChild(el('div', 'color:#555', 'Experience: ' + r.exp + (r.expEvidence ? '  ["...' + r.expEvidence + '..."]' : '')));
      if (r.matched.length) card.appendChild(el('div', 'color:#1a7f37', 'Matches: ' + r.matched.slice(0, 7).join(', ')));
      if (r.missing.length) card.appendChild(el('div', 'color:#b3261e', 'Missing: ' + r.missing.slice(0, 5).join(', ')));
      if (r.flags.length) card.appendChild(el('div', 'color:#b7791f', 'Check: ' + r.flags.join(' | ')));
      box.appendChild(card);
    });
    document.body.appendChild(box);
  }

  // ---------- main ----------
  const host = location.hostname;
  if (!/greenhouse\.io$/.test(host)) {
    console.warn('[JobMatch] This version only works on Greenhouse pages (my.greenhouse.io or a company board on boards/job-boards.greenhouse.io).');
    return;
  }
  log('Reading jobs on', host, '...');
  let jobs = [];
  try {
    jobs = host === 'my.greenhouse.io' ? await fromGreenhouseSeeker() : await fromGreenhouse();
  } catch (e) {
    console.warn('[JobMatch] Primary method failed:', e.message);
    if (host !== 'my.greenhouse.io') {
      if (/Failed to fetch/.test(e.message)) console.warn("[JobMatch] The site's security policy blocks the job-feed request; reading the page's job links instead.");
      try { jobs = await fromBoardLinks(); } catch (e2) { console.warn('[JobMatch] Fallback failed:', e2.message); }
    }
  }
  if (!jobs.length) { console.warn('[JobMatch] No jobs found on this page.'); return; }

  const rows = jobs.map((j) => ({ ...j, ...scoreJob(j) }))
    .filter((r) => r.score >= CONFIG.MIN_SCORE)
    .sort((a, b) => b.score - a.score)
    .slice(0, CONFIG.TOP_N);

  window.__jobMatches = rows;
  log(`Scored ${jobs.length} jobs; showing ${rows.length}. Full list: window.__jobMatches`);
  console.table(rows.map((r, i) => ({
    '#': i + 1, Score: r.score, Title: r.title, Company: r.company, Location: r.location, Exp: r.exp,
    Matches: r.matched.slice(0, 5).join(', '), Missing: r.missing.slice(0, 3).join(', '), Link: r.url,
  })));
  if (rows.length) showPanel(rows); else console.warn('[JobMatch] Nothing scored above MIN_SCORE. Lower CONFIG.MIN_SCORE to see more.');
})();
