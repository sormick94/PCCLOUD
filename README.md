# sormick Cloud: a mini-PC (desktop, drives, editor, notes…) in your browser, plugged into YOUR WebDAV drives

**sormick Cloud** is a "mini Windows" that opens in a browser (PC, tablet, phone, TV). It contains nothing but code: **your files stay with you**, in the WebDAV drive(s) of your choice (Nextcloud, NAS, hosting provider, rclone…). No account with me, no server of mine, no ads.

The site is 100% static: you publish it for free (for example on GitHub Pages). Only an optional small "relay" (free, at Cloudflare) is used to reach some WebDAV servers that refuse browsers. Everything is explained below, step by step.

*(Note: this is the English version of the post. A French version exists in `REDDIT-FR-sormick-cloud.md`. The relay code in section 3 is identical in both; its code comments are in French and are harmless.)*

---

## 1. What the desktop contains

**The desktop**
- Desktop with icons, movable and maximizable windows, taskbar, Start menu, **My apps**, a web-shortcut **App Store**, wallpaper of your choice.
- **Several users** in the same browser, each with their own password and settings.
- Sign-in by **password** or by **passkey**: Windows Hello, Touch ID / Face ID, phone fingerprint, security key. One key per device.
- **16 languages**: French, English, Portuguese, Spanish, Italian, Polish, Russian, German, Chinese, Japanese, Mongolian, Tetum, Hindi, Indonesian, Arabic (right-to-left), Swahili.
- Works on **phones, tablets, PCs, large screens and TVs** (remote control / keyboard, remote-control pointer, adjustable display size, PIN on TV, on-screen keyboard with predictive text).
- **Drive status at a glance**: a small extra bar at the top of the screen (PC, tablet, TV and phone) shows, with one cloud icon per drive, in real time, every connected WebDAV drive: green = answering, orange = exchange in progress, red = problem. Click for details and a "Test now" button.

**Your files (WebDAV)**
- **Cloud storage**: explorer with upload, download, rename, move, delete, several drives at once, **encrypted backup of your profile** in your cloud.
- **Streaming** playback (no full download) of videos and music stored in the cloud.
- **Locked folders = hidden**: password-protect folders of your drives (for example your desktop backup folders): a locked folder becomes invisible (explorer, pickers) but the desktop and its apps keep using it normally; the password makes it visible again (hiding inside the app; other WebDAV software can see the folder).

**Built-in applications**
- **Music player** (cover art and lyrics embedded in MP3s) and **video player** (.srt / .vtt / .ass subtitles, OpenSubtitles search in 105 languages, favorites, movie covers).
- **Document viewer**: Word, Excel, PowerPoint, OpenDocument, PDF (even scanned), TXT, Markdown, CSV…
- **Image viewer**: zoom, rotation, slideshow, full screen.
- **Rich text editor**: lists, tables, colors; opens and saves TXT, Markdown, HTML, RTF, **Word (.docx)**, OpenDocument and **PDF**; printing. Works with Arabic, Hebrew, Chinese, Japanese, Hindi… (right-to-left / left-to-right buttons, input methods supported).
- **Kaléido**: drawing and photo-editing workshop (layers, selections, filters, export PNG / JPEG / WebP / PDF…).
- **Sticky notes**: lots of them, some pinned to the desktop.
- **Sormick Radio** and **Sormick TV** (M3U IPTV lists), **screen recorder**, tabbed **browser**, **AI** (access window).
- **Sormick Chat** and **Konekt**: **private** messaging and social network that use only your WebDAV cloud as their "server" (invitation by code).
- **Cast** to TV / Chromecast.
- **Pense-Bête** ("reminder"): tasks and notes with folders, calendar, reminders, very rich editor (images, pasted Excel tables, **Excel-style formulas with an advanced function search**, diagrams, code, callouts…), **encrypted** and saved **identically on two WebDAV drives** (if one goes down the other carries on, and it catches up on its own when it returns). Password and passkey specific to Pense-Bête.
- **LLM client** (multi-provider AI, bring your own key): ask Gemini, Groq, OpenRouter, Claude, GPT… without leaving the desktop, **free providers first**, and question your **PDF / Word / Excel / TXT** files (from your computer or your WebDAV drive). Installable **PWA**, **random music** (~100 tracks) and a readable phone taskbar.

**Privacy**
- No central server: your WebDAV credentials are **encrypted in your profile**, on your device.
- The relay is yours (your Cloudflare account), lockable with a secret token.

---

## 2. Connect a WebDAV drive (3 fields)

Open **Cloud storage** (or "WebDAV drives" in the taskbar), then **Add a WebDAV drive**, and fill in:

| Field | Example |
|---|---|
| Server address | `https://cloud.mydomain.com/remote.php/dav/files/anna/` |
| User | `anna` |
| Password | **preferably an "app password"** (see below) |

The app tests the connection, stores it **encrypted** and opens the explorer. You never type it again.

**Tips**
- Use an **app password** when the provider offers one (Nextcloud: *Settings → Security → Create an app password*). If the password leaks, you revoke it without changing your own.
- The address must be **https://** and **reachable from the Internet** (the relay, which lives in the cloud, cannot reach a NAS that is only accessible at your home).
- If the connection fails with a message like "the server refuses direct access (CORS)", that is normal for many hosts: you need the **relay** (section 3), set up once.
- Your files are on **rclone**? Expose them as WebDAV (`rclone serve webdav your-remote: --addr :8443 --user NAME --pass PASSWORD` behind a public https address) and add that address like any WebDAV drive. For SFTP it is the same idea: a browser cannot speak SFTP, so expose it as WebDAV.
- Address formats vary by provider (Nextcloud / ownCloud, Koofr, pCloud, Box, Yandex, Synology / QNAP NAS, etc.): **search for "WebDAV" in your provider's help** for the exact address.

---

## 3. The Cloudflare relay (5 minutes, free): for servers that refuse browsers

**Why?** A browser is not allowed to read a third-party WebDAV server that does not send headers called "CORS". The relay makes the request in place of the browser and adds those headers. You create it **once**, and it is yours.

**Step by step**

1. Create a free account at **cloudflare.com** (dash.cloudflare.com/sign-up).
2. In the menu: **Workers & Pages** → **Create** → **Create Worker**. Give it a name (for example `my-relay`) → **Deploy**.
3. Click **Edit code**. **Delete all** the sample code and **paste the complete code below**.
4. In the line `const SITE = 'https://YOUR-NAME.github.io';`, replace the address with **the address of YOUR sormick Cloud site** (the one in the address bar when it is open, **without** a trailing "/"). It is the only line to change. Click **Deploy**.
5. **Lock it with a token (recommended)**: in sormick Cloud, **Cloud storage → Relay…** → **Generate a token** → **Copy the token**. In Cloudflare: your Worker → **Settings → Variables and Secrets → Add** → type **Secret**, name **`RELAY_TOKEN`**, value = the token → **Deploy**. Without it, any page of your site could use your relay; with it, the token is also required.
6. Copy your Worker's address (it looks like `https://my-relay.your-account.workers.dev`). In sormick Cloud, **Cloud storage → Relay…**: paste the address and the token → **Test** (you should read "Relay reachable and locked") → **Save**.

That's all: afterwards, when a drive refuses direct access, the app **switches to the relay by itself** and remembers it. In Pense-Bête the same "Relay" box exists in the setup wizard (address + token + **Test the relay** button).

### The code to paste into Cloudflare (Worker)

    /* sormick Cloud — relais WebDAV (Cloudflare Workers, offre gratuite).
     *
     * POURQUOI : un navigateur ne peut pas lire un serveur WebDAV tiers si ce serveur n'envoie pas d'en-têtes CORS.
     * Ce relais fait la requête à la place du navigateur (un serveur n'a pas cette limite) et ajoute les en-têtes CORS.
     * Vous le déployez UNE fois ; ni vos utilisateurs ni les fournisseurs WebDAV n'ont de réglage à faire.
     *
     * SÉCURITÉ :
     *  - répond uniquement aux pages venant de SITE (avec ou sans « www. ») (en-tête Origin) ;
     *  - si vous définissez le secret RELAY_TOKEN (Settings → Variables and Secrets → Secret), exige en plus ce jeton (en-tête X-Relay-Token) :
     *    sans lui, personne ne peut utiliser votre relais, même en connaissant son adresse ;
     *  - ne relaie que vers des adresses https:// publiques (pas d'IP, pas de localhost, pas de réseau privé) ;
     *  - ne transmet que les en-têtes WebDAV utiles ; aucun cookie ; supprime WWW-Authenticate (pas de fenêtre de connexion du navigateur) ;
     *  - ne stocke ni ne journalise rien : l'en-tête Authorization est transmis tel quel au serveur WebDAV, c'est tout.
     *
     * DIFFUSION (Cast) : avec le secret RELAY_TOKEN défini, le relais sait aussi fabriquer un LIEN TEMPORAIRE pour un fichier de votre cloud
     *    (une télévision / un Chromecast ne peut pas envoyer de mot de passe). Le lien est chiffré avec RELAY_TOKEN (votre identifiant WebDAV n'y figure jamais en clair),
     *    limité à 1 fichier et expire (6 h par défaut, 12 h au maximum). Quiconque possède le lien peut lire CE fichier jusqu'à son expiration ; il ne donne accès à rien d'autre.
     *
     * MISE EN PLACE (5 minutes) : voir README, section « Relais ». Il suffit de coller ce fichier dans un Worker et de cliquer « Deploy ».
     */
    const SITE = 'https://VOTRE-NOM.github.io';   // ← l'adresse de VOTRE site sormick Cloud (sans « / » final)

    const METHODS = new Set(['GET', 'HEAD', 'PUT', 'DELETE', 'PROPFIND', 'PROPPATCH', 'MKCOL', 'MOVE', 'COPY', 'OPTIONS']);
    const PASS = ['authorization', 'depth', 'range', 'content-type', 'destination', 'overwrite', 'if-match', 'if-none-match', 'if-modified-since', 'if-range', 'if-unmodified-since', 'lock-token', 'if', 'timeout'];
    const KEEP = ['content-type', 'content-length', 'content-range', 'accept-ranges', 'etag', 'last-modified', 'dav', 'allow', 'location', 'content-disposition', 'cache-control'];
    const EXPOSE = 'Content-Length, Content-Range, Accept-Ranges, Content-Type, ETag, Last-Modified, DAV, Allow, Location, X-Relay-Error, X-Relay-Up';

    const b64u = { enc: u => btoa(String.fromCharCode(...u)).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, ''), dec: t => Uint8Array.from(atob(t.replace(/-/g, '+').replace(/_/g, '/')), c => c.charCodeAt(0)) };
    const castKey = async env => crypto.subtle.importKey('raw', await crypto.subtle.digest('SHA-256', new TextEncoder().encode('sormick-cast-v1|' + env.RELAY_TOKEN)), 'AES-GCM', false, ['encrypt', 'decrypt']);
    const MIME = { mp4: 'video/mp4', m4v: 'video/mp4', webm: 'video/webm', mkv: 'video/x-matroska', mov: 'video/quicktime', mp3: 'audio/mpeg', m4a: 'audio/mp4', aac: 'audio/aac', flac: 'audio/flac', ogg: 'audio/ogg', oga: 'audio/ogg', opus: 'audio/ogg', wav: 'audio/wav' };
    const CAST_DEF = 6 * 3600, CAST_MAX = 12 * 3600;   // secondes
    const publicHost = h => {
      if (!h || h.includes(':') || /^\d+(\.\d+){0,3}$/.test(h) || /^0x/i.test(h)) return false;                 // IP (v4/v6/entiers) : refusé
      if (h === 'localhost' || !h.includes('.') || /\.(local|lan|home|internal|localhost|workers\.dev)$/i.test(h)) return false;
      return true;
    };

    const same = (a, b) => { let d = a.length ^ b.length; for (let i = 0; i < b.length; i++) d |= (a.charCodeAt(i) || 0) ^ b.charCodeAt(i); return d === 0; };   // comparaison à durée constante

    /* Requête vers le serveur WebDAV ; redirections suivies à la main (chacune revérifiée) ; l'identifiant n'est jamais envoyé à un autre hôte */
    async function hop(target, method, h, body, bodyless, local) {
      let up, cur = target;
      try {
        for (let i = 0; ; i++) {
          up = await fetch(cur, { method, headers: h, body, redirect: 'manual', duplex: 'half' });
          const loc = up.headers.get('location');
          if (up.status >= 300 && up.status < 400 && loc && i < 5 && bodyless) {
            const nx = new URL(loc, cur);
            if (nx.protocol !== 'https:' || (!local && !publicHost(nx.hostname))) return { err: [502, 'blocked', 'Redirection refusée.'] };
            if (nx.host !== cur.host) { h.delete('authorization'); }
            cur = nx; continue;
          }
          break;
        }
      } catch { return { err: [502, 'unreachable', 'Le relais n’a pas pu joindre le serveur WebDAV.'] }; }
      return { up, cur };
    }
    /* Lien de diffusion : lecture seule d'UN fichier, sans en-tête Origin (la télévision n'en envoie pas), jusqu'à expiration */
    async function castServe(request, env, tok, local) {
      const cc = { 'Access-Control-Allow-Origin': '*', 'Access-Control-Allow-Methods': 'GET, HEAD, OPTIONS', 'Access-Control-Allow-Headers': 'Range, Content-Type, Accept-Encoding, If-Range', 'Access-Control-Expose-Headers': EXPOSE, 'Access-Control-Max-Age': '86400', 'X-Robots-Tag': 'noindex' };
      const no = (st, t) => new Response(t, { status: st, headers: { ...cc, 'Content-Type': 'text/plain; charset=utf-8', 'Cache-Control': 'no-store' } });
      if (request.method === 'OPTIONS') return new Response(null, { status: 204, headers: cc });
      if (request.method !== 'GET' && request.method !== 'HEAD') return no(405, 'Méthode non prise en charge.');
      if (!env.RELAY_TOKEN) return no(501, 'Diffusion non activée sur ce relais.');
      let p; try { const raw = b64u.dec(tok); p = JSON.parse(new TextDecoder().decode(await crypto.subtle.decrypt({ name: 'AES-GCM', iv: raw.slice(0, 12) }, await castKey(env), raw.slice(12)))); } catch { return no(403, 'Lien invalide.'); }
      if (!(p && p.e > Date.now())) return no(410, 'Lien expiré.');
      let target; try { target = new URL(p.u); } catch { return no(403, 'Lien invalide.'); }
      if (target.protocol !== 'https:' || target.username || target.password || (!local && !publicHost(target.hostname))) return no(403, 'Adresse refusée.');
      const h = new Headers(); for (const k of ['range', 'if-range']) { const v = request.headers.get(k); if (v) h.set(k, v); }
      if (p.a) h.set('Authorization', String(p.a));
      h.set('User-Agent', 'Mozilla/5.0 (compatible; sormick-cloud-relay)');
      const r = await hop(target, 'GET', h, undefined, true, local);   // HEAD aussi en GET (tous les serveurs ne savent pas répondre à HEAD) : le corps est abandonné
      if (r.err) return no(r.err[0], r.err[2]);
      const { up, cur } = r, out = new Headers(cc);
      for (const k of KEEP) { const v = up.headers.get(k); if (v) out.set(k, v); }
      out.delete('content-disposition'); out.set('Cache-Control', 'private, no-store');
      if ((up.status === 200 || up.status === 206) && !out.has('accept-ranges')) out.set('Accept-Ranges', 'bytes');
      const ext = (decodeURIComponent(new URL(request.url).pathname.split('/').pop() || '').match(/\.([A-Za-z0-9]{2,5})$/) || cur.pathname.match(/\.([A-Za-z0-9]{2,5})$/) || [])[1];
      const ct = out.get('content-type') || '';
      if ((!ct || /octet-stream/i.test(ct)) && ext && MIME[ext.toLowerCase()]) out.set('Content-Type', MIME[ext.toLowerCase()]);
      if (up.status === 401 || up.status === 403) return no(502, 'Le cloud a refusé l’accès (identifiants).');
      if (request.method === 'HEAD') { try { await up.body.cancel(); } catch { /* rien à abandonner */ } return new Response(null, { status: up.status, headers: out }); }
      return new Response([101, 204, 205, 304].includes(up.status) ? null : up.body, { status: up.status, headers: out });
    }

    // Le même site avec ou sans « www. » (domaine personnalisé) : les deux adresses sont acceptées (sinon une TV ou un téléphone ouvrant www.… serait refusé, sans message clair).
    const altHost = s => { try { const u = new URL(s), h = u.hostname, n = h.split('.').length; return n === 2 ? u.protocol + '//www.' + h : (h.startsWith('www.') && n === 3 ? u.protocol + '//' + h.slice(4) : ''); } catch { return ''; } };

    export default {
      async fetch(request, env = {}) {
        const allowed = new Set([SITE, altHost(SITE), ...String(env.ALLOWED_ORIGINS || '').split(',').map(s => s.trim()).filter(Boolean)]);
        const origin = request.headers.get('Origin') || '';
        const cors = ok => ({
          'Access-Control-Allow-Origin': ok ? origin : SITE, 'Vary': 'Origin',
          'Access-Control-Allow-Methods': [...METHODS].join(', '),
          'Access-Control-Allow-Headers': 'X-Relay-Token, X-Relay-Mode, Authorization, Depth, Range, Content-Type, Destination, Overwrite, If-Match, If-None-Match, If-Modified-Since, If-Range, Lock-Token, If, Timeout',
          'Access-Control-Expose-Headers': EXPOSE + ', X-Relay-Ok, X-Relay-Cast', 'Access-Control-Max-Age': '86400'
        });
        const fail = (status, code, text) => new Response(text, { status, headers: { ...cors(allowed.has(origin)), 'X-Relay-Error': code, 'Content-Type': 'text/plain; charset=utf-8' } });

        const url = new URL(request.url);
        const cm = /^\/cast\/([\w-]+)(?:\/|$)/.exec(url.pathname);
        if (cm) return castServe(request, env, cm[1], env.ALLOW_LOCAL === '1');   // lien de diffusion (voir plus haut) : sans Origin ni jeton, le lien lui-même est l'autorisation
        if (request.method === 'GET' && !url.searchParams.has('u') && !origin)       // page d'état, ouverte à la main dans un onglet
          return new Response('Relais sormick Cloud : en service.\n', { headers: { 'Content-Type': 'text/plain; charset=utf-8' } });
        if (!allowed.has(origin)) return fail(403, 'origin', 'Site non autorisé.');
        if (request.method === 'OPTIONS') return new Response(null, { status: 204, headers: cors(true) });   // contrôle CORS : répondu ici, sans toucher au serveur WebDAV
        if (!METHODS.has(request.method)) return fail(405, 'method', 'Méthode non prise en charge.');
        if (env.RELAY_TOKEN && !same(request.headers.get('X-Relay-Token') || '', String(env.RELAY_TOKEN))) return fail(401, 'token', 'Jeton du relais manquant ou incorrect.');
        if (url.pathname === '/turn') {   // serveurs relais d’appel (TURN Cloudflare) : permet les appels Konekt en 4G/5G ; demande les secrets TURN_KEY_ID et TURN_KEY_API_TOKEN du relais
          if (request.method !== 'GET') return fail(405, 'method', 'Méthode non prise en charge.');
          if (!env.TURN_KEY_ID || !env.TURN_KEY_API_TOKEN) return fail(501, 'turnkey', 'Appels en réseau mobile : définissez les secrets TURN_KEY_ID et TURN_KEY_API_TOKEN du relais.');
          try {
            const r = await fetch('https://rtc.live.cloudflare.com/v1/turn/keys/' + encodeURIComponent(String(env.TURN_KEY_ID)) + '/credentials/generate-ice-servers', {
              method: 'POST', headers: { 'Authorization': 'Bearer ' + env.TURN_KEY_API_TOKEN, 'Content-Type': 'application/json' }, body: JSON.stringify({ ttl: 86400 })
            });
            if (!r.ok) return fail(502, 'turn', 'Cloudflare a refusé la demande TURN (' + r.status + ').');
            const j = await r.json();
            const iceServers = (Array.isArray(j.iceServers) ? j.iceServers : [j.iceServers]).filter(Boolean).map(s => ({ ...s, urls: [].concat(s.urls || []).filter(u => !/:53(\?|$)/.test(u)) })).filter(s => s.urls.length);
            return new Response(JSON.stringify({ iceServers }), { headers: { ...cors(true), 'Content-Type': 'application/json', 'Cache-Control': 'no-store' } });
          } catch { return fail(502, 'turn', 'Service TURN injoignable.'); }
        }
        if (url.searchParams.has('ping')) return new Response('ok', { headers: { ...cors(true), 'X-Relay-Ok': '1', ...(env.RELAY_TOKEN ? { 'X-Relay-Cast': '1' } : {}), 'Content-Type': 'text/plain; charset=utf-8' } });   // test depuis l'application

        let target; try { target = new URL(url.searchParams.get('u') || ''); } catch { return fail(400, 'url', 'Adresse invalide.'); }
        const local = env.ALLOW_LOCAL === '1';   // réservé aux tests automatiques
        if (target.protocol !== 'https:' || target.username || target.password || (!local && !publicHost(target.hostname))) return fail(400, 'blocked', 'Adresse refusée : seules les adresses https:// publiques sont relayées.');
        if (target.host === url.host) return fail(400, 'blocked', 'Boucle refusée.');
        if (url.searchParams.has('cast')) {   // fabrique le lien temporaire de diffusion pour CE fichier (GET, avec l'en-tête Authorization du cloud)
          if (request.method !== 'GET') return fail(405, 'method', 'Méthode non prise en charge.');
          if (!env.RELAY_TOKEN) return fail(501, 'castkey', 'Pour diffuser des fichiers du cloud, définissez le secret RELAY_TOKEN du relais.');
          const ttl = Math.min(CAST_MAX, Math.max(300, parseInt(url.searchParams.get('ttl'), 10) || CAST_DEF));
          const name = (url.searchParams.get('n') || 'media').replace(/[^\w.\- ]+/g, '_').slice(-80) || 'media';
          const iv = crypto.getRandomValues(new Uint8Array(12));
          const ct = new Uint8Array(await crypto.subtle.encrypt({ name: 'AES-GCM', iv }, await castKey(env), new TextEncoder().encode(JSON.stringify({ u: target.href, a: request.headers.get('Authorization') || '', e: Date.now() + ttl * 1000 }))));
          const raw = new Uint8Array(12 + ct.length); raw.set(iv); raw.set(ct, 12);
          return new Response(JSON.stringify({ url: url.origin + '/cast/' + b64u.enc(raw) + '/' + encodeURIComponent(name), ttl }), { headers: { ...cors(true), 'Content-Type': 'application/json' } });
        }

        const h = new Headers(); for (const k of PASS) { const v = request.headers.get(k); if (v) h.set(k, v); }
        h.set('User-Agent', request.headers.get('User-Agent') || 'Mozilla/5.0 (compatible; sormick-cloud-relay)');   // même identité que le navigateur (certains serveurs répondent « vide » aux inconnus)
        const mode = (request.headers.get('X-Relay-Mode') || '').split(',');   // essais du Diagnostic uniquement : imitent un autre client WebDAV
        if (mode.includes('ref')) h.set('Referer', target.origin + '/');
        if (mode.includes('noct')) h.delete('content-type');
        if (mode.includes('ua')) h.set('User-Agent', 'rclone/v1.76.0');
        if (mode.includes('ae')) h.set('Accept-Encoding', 'identity');   // essai : réponse non compressée (certains serveurs coupent la connexion sur une grosse réponse compressée)
        const bodyless = ['GET', 'HEAD', 'PROPFIND', 'OPTIONS', 'DELETE', 'MKCOL'].includes(request.method) && !request.headers.get('content-length');
        const r = await hop(target, request.method, h, ['GET', 'HEAD'].includes(request.method) ? undefined : request.body, bodyless, local);
        if (r.err) return fail(r.err[0], r.err[1], r.err[2]);
        const { up, cur } = r;

        const out = new Headers(cors(true));
        for (const k of KEEP) { const v = up.headers.get(k); if (v) out.set(k, v); }
        if (up.status === 401 || up.status === 403) out.set('X-Relay-Auth', '1');
        out.set('X-Relay-Up', 'v3 / ' + up.status + ' / ' + cur.host);   // aide au diagnostic : ce que le serveur WebDAV a répondu au relais
        return new Response([101, 204, 205, 304].includes(up.status) ? null : up.body, { status: up.status, headers: out });
      }
    };

*(The block above is indented by 4 spaces: on Reddit it displays as a code block. If you copy it from Reddit you get the code without the 4 leading spaces, which does not matter.)*

---

## 4. What the relay does (and does not do), honestly

- It only answers pages from **your** site (`Origin` header) and, with the `RELAY_TOKEN` secret, only those that present the right token.
- It only relays to **public https://** addresses (no IPs, no `localhost`, no private network). It stores and logs nothing in its code.
- **Important limit:** your WebDAV credentials and your files **pass through the relay** (over https to it and from it). It is in **your** Cloudflare account, but you have to trust it. So use an **app password**.
- Cloudflare has quotas on the free plan (a number of requests per day): check the current limits on their site before heavy use (video streaming, large transfers).
- Some hosts block Cloudflare's addresses; in that case the connection fails even with the relay.
- For Pense-Bête: everything is encrypted in your browser **before** sending; the relay and the drives only see files with opaque names. If you lose the password **and** the recovery key, nobody (not even me) can read your notes again.

## 5. FAQ

**Do I need to know how to program?** No: a Cloudflare account, copy-paste the code, change **one** line, add **one** secret.

**My WebDAV server already has CORS configured, do I need the relay?** No, the app tries direct access first.

**Does the relay cost anything?** Cloudflare's free plan is enough for personal use (see their current limits).

**SFTP?** Not supported: a browser cannot open an SFTP connection. Expose the same folder as WebDAV (SFTPGo, rclone…).

**Where is the site published?** You publish it yourself (for example GitHub Pages): the repository contains only code, no personal data.

*Happy installing! Tell me in a comment which step you get stuck on and I will improve the guide.*

---

## 6. Mini-tutorial: Pense-Bête in 5 minutes

Pense-Bête is sormick Cloud's notebook for notes and tasks: calendar, folders, rich editor, attachments, reminders. **Everything is encrypted in your browser before being sent to YOUR WebDAV drives**: nobody else (not even the site's host) can read your notes.

It opens in two ways:
- from the desktop (the **Pense-Bête** app);
- on its own, as an independent app: `https://YOUR-NAME.github.io/sormick-cloud/Pense-Bete/` (installable on phone, tablet or PC: browser menu → "Install app").

### 1. First start (3 steps)

1. **Add 1 or 2 WebDAV drives.** For each: a name, the `https://…` address, the user and an **app password** (not your main password if your provider offers one). With 2 drives your notes are copied to both: if one goes down, the other takes over and the first catches up on its own when it returns.
   - Already set up in the desktop? In the desktop's Pense-Bête, open **Settings → Other devices**. Three ways to link another device, none of which needs you to retype anything:
     - **Save a link file (.PB)**: a small file that opens in no text editor. On the other device, open `/Pense-Bete/` → "Find my Pense-Bête" → **Load a .PB file**. The file is read without ever showing its content.
     - **Copy a link code** (`PB1.…`): text you can paste on the other device.
     - **Open Pense-Bête outside the desktop**: a button / URL that opens the stand-alone Pense-Bête in its own tab.
2. **Choose the folder** where the encrypted data will be stored ("Choose the folder on the drive…" button): a folder or sub-folder, on each drive.
3. **Create your Pense-Bête password** (distinct from the desktop's) and, if your device allows it, a **passkey** (fingerprint, face, security key) to sign back in with one gesture. **Write down the recovery key** shown at the end: without it and the password, nothing can be recovered.

### 2. How the link code / .PB file works

- It contains what the new device needs: your WebDAV drives (address, user, password), the relay (address + token) and the vault folder. It does **not** contain your Pense-Bête password or your notes.
- It is **encrypted** (AES-GCM, key derived from a passphrase with PBKDF2). The `.PB` file is in a binary format, unreadable in Notepad; the passphrase is asked when you load it (or an optional file password).
- When you load it, the content is used internally and **never displayed**: no code to copy or read. You still need your Pense-Bête password afterwards to open the vault.
- Without a file password, a `.PB` is unreadable to the eye but **not secret** (it carries a built-in key): treat it like a key, don't leave it lying around, and delete it after use. Add a file password for real protection.

### 3. "Access to the server": direct, relay or automatic

In each drive's card, the **Access to the server** setting lets you mix both worlds:

- **Automatic** (default): direct attempt, then via the relay if the server refuses browsers (CORS error).
- **Direct, no relay**: for a server that accepts browsers, for example **your own rclone** or a well-configured Nextcloud. Nothing goes through a third party, and if the drive is down it is never redirected to the relay.
- **Always via the relay**: for a provider that refuses browsers. You need a Cloudflare relay (see the main guide): address and token in Settings → Relay.

The relay can only reach public https addresses (not a server on your local network). It sees your WebDAV credentials while forwarding requests, but your files are already encrypted before they reach it.

### 4. The two clouds (drive status)

At the top, **one cloud per drive**: A (filled cloud, round badge) and B (outline cloud, square badge).

- **Green**: everything is saved on this drive.
- **Orange** (spinning icon): saving or syncing in progress (it turns orange as soon as you type).
- **Red** (alert icon): problem with this drive. Tap the cloud to read the message. Your data stays encrypted on the device and goes out as soon as the drive is back.

The desktop shows the same status for **all** its connected WebDAV drives, at the top right of the screen.

### 5. Day to day

- **New** (yellow + button): note, task, folder, or "From a template". Right-click (or long press) an item for all actions.
- **Calendar**: click a day to see its notes and tasks; "Today" gathers everything waiting for you (the list scrolls).
- **Search** (`/` key): words, "exact phrase", `-word` to exclude. The calendar button next to it filters by **day, week, month, year** or between two dates, by modification date, creation date, or the note's day / the task's due date. Quick entry: `meeting date:2026-11`.
- **Editor**: images, tables (paste from Excel or Word), code in many languages, diagrams, drawing, callouts, collapsible sections, columns, table of contents, footnotes, links between notes (`[[`), embedded site, voice dictation, Markdown mode. **Other writing systems**: right-to-left (Arabic, Hebrew, Persian) and left-to-right buttons; Chinese, Japanese, Korean, Hindi and other input methods work.
- **Excel-like calculations (for beginners)**: the **🧮 Calculation** button in the toolbar opens an assistant. A **search bar** lists every action (Add, Subtract, Multiply, Divide, Percentage, Total, Average, Count if…) and every function (SUM, COUNTIF, IF…). Click one: a **box** explains very simply what it is for and how to write it, with a worked example (`=5/2`, `=SUM(A1:A10)`, `=COUNTIF(A1:A20;"Paid")`) and a plain-words sentence. Outside a table it is a calculator; inside a table, fill the boxes (or click cells) and the result shows before you apply it. Errors are explained in plain words. You can also type `=…` directly in a cell (French or English function names).
- **Copy for another application** (right-click menu): text, images and tables are kept when you paste into Word, an e-mail, etc.
- **Export** (+ button → Export): you **tick exactly the notes and tasks** you want, and the formats (Word, PDF via print, HTML, text, Markdown…), plus Excel tables (.csv) and an **.ics calendar to import into Outlook, Google Calendar or Apple Calendar**. Careful: an export is no longer encrypted, keep it somewhere safe.

### 6. Protect and clean up

- **Locked folders = hidden folders** (right-click a folder → *Lock this folder*, or Settings → Locked folders): the folder becomes **invisible** (list, search, calendar) but Pense-Bête and the desktop keep using it normally (sync, backups, reminders). To see it again: **Show hidden folders** button and the password; they hide again after 10 minutes (or with the **Hide again** button). This is hiding inside the app (your data is encrypted anyway; other WebDAV software can see the folder). "Remove the lock" (permanent) is a separate action.
- **Sign-in**: on a trusted device, your password **or passkey** is enough, no need for "Find my Pense-Bête": a new tab, a reload or the standalone `/Pense-Bete/` page show the sign-in screen (password or passkey) directly as soon as the device already knows your Pense-Bête. If no passkey exists, type your password and the button under the field creates one. The **Open standalone Pense-Bête** button (next to "Create my Pense-Bête" in the desktop window) opens the `/Pense-Bete/` page.
- **Auto-lock**: Pense-Bête only locks itself after the inactivity time set in Settings, never while you are using it.
- **Trusted device** (Settings → Traces on this device): this device keeps an encrypted copy of your data and drives, so your password or passkey is enough. For a device that is yours alone; changing the option removes the trust and erases the local copy.
- **Red zone** (Settings): erase your entire Pense-Bête (drives + this device). It asks for your password **and** the link code (or .PB file) **and** typing "EFFACER". It cannot be undone.

### 7. Good to know (honestly)

- Forgotten password **and** lost recovery key = data permanently unreadable. That is the price of end-to-end encryption.
- A drive sees the number of files, their size, their dates and the path of the chosen folder, but never titles or content.
- Reminders only ring if the app is open.
- Voice dictation sends your voice to your browser's provider; your notes themselves stay encrypted.
- Passkeys need a compatible browser and device ("PRF" extension). Otherwise the password always works.
- The app cannot erase your browser's history or cache: on a shared computer, use "Lock" and a private session.
- The calendar is local (years 1900 to 2200): there is no subscription to external calendars.
- Formulas: the first row of the table counts as row 1; merged cells are only approximated.

### 8. Desktop profiles: same principle

To move your **desktop profiles** (accounts, with their drives, relay and tokens) to another device: *My account → Export all my profiles*.

- You get an **`.SPR` file** (binary, unreadable in Notepad) and a **`PR1.…` code** with a Copy button.
- On the other device, on the sign-in screen: **Import a profile** (`.SPR` file, loaded without showing its content) or **Import a profiles code**.
- Three protections: each profile stays encrypted by its password; the whole is encrypted by the **export password** (asked on import); the file can also have a **file password** (optional, recommended).
- Without a file password, the `.SPR` is unreadable to the eye but **not secret**: treat it like a key and delete it after use. Old `.json` exports can still be imported.
