---
layout: single
title: "Sostieni"
ref: sostieni
permalink: /sostieni/
---

<p class="cf-intro">Questo sito è un progetto indipendente. Se vuoi sostenerlo, lasciaci i tuoi dati: ti scriviamo noi con le istruzioni per farlo in modo semplice, con bonifico, PayPal o crypto.</p>

<style>
.page__title{text-align:center}
.cf-wrap{max-width:520px;margin-left:auto;margin-right:auto}
.page__content p.cf-intro,p.cf-intro{display:block;width:100%;max-width:none;margin:0 0 1.5rem;text-align:center !important}
.cf-form{padding:0;border:0;background:none}
.cf-form .cf-campo{margin:0 0 1.1rem}
.cf-form label{display:block;width:100%;margin:0 0 .4rem;font-weight:600;text-align:left}
.cf-form input[type=text],.cf-form input[type=email],.cf-form input[type=number],.cf-form select,.cf-form textarea{display:block;width:100%;box-sizing:border-box;margin:0;padding:.75rem .9rem;font:inherit;font-size:1rem;line-height:1.4;color:inherit;background:#fff;border:1px solid rgba(0,0,0,.2);border-radius:8px}
.cf-form textarea{min-height:6rem;resize:vertical}
.cf-form input:focus,.cf-form select:focus,.cf-form textarea:focus{outline:2px solid var(--t-accent,#0e7490);outline-offset:1px}
.cf-form .cf-btn{display:block;width:100%;margin:1.5rem 0 0;padding:1rem 1.5rem;border:0;border-radius:8px;background:var(--t-accent,#0e7490);color:#fff;font-size:1.05rem;font-weight:700;cursor:pointer;transition:transform .15s ease,filter .15s ease}
.cf-form .cf-btn:hover{transform:translateY(-2px);filter:brightness(1.08)}
.cf-form .cf-btn:disabled{opacity:.65;cursor:progress;transform:none}
@media (prefers-reduced-motion:reduce){.cf-form .cf-btn{transition:none}.cf-form .cf-btn:hover{transform:none}}
.cf-nota{margin:.8rem 0 0;font-size:.85rem;opacity:.7;text-align:center}
#cf-esito{position:fixed;top:1rem;left:50%;transform:translate(-50%,-150%);z-index:99999;max-width:min(92vw,480px);padding:.9rem 1.3rem;border-radius:10px;background:var(--t-accent,#0e7490);color:#fff;font-weight:600;text-align:center;box-shadow:0 8px 24px rgba(0,0,0,.25);opacity:0;pointer-events:none;transition:transform .3s ease,opacity .3s ease}
#cf-esito.cf-visibile{transform:translate(-50%,0);opacity:1}
#cf-esito.cf-errore{background:#b00020}
</style>

{%- if site.contact_endpoint and site.contact_endpoint != "" -%}
<div class="cf-wrap">
<form id="cf-form" class="cf-form" novalidate>
  <div class="cf-campo"><label for="cf-nome">Come ti chiami?</label><input type="text" id="cf-nome" name="nome" maxlength="100" required autocomplete="name"></div>
  <div class="cf-campo"><label for="cf-email">La tua email</label><input type="email" id="cf-email" name="email" maxlength="150" required autocomplete="email"></div>
  <div class="cf-campo"><label for="cf-imp">Importo (€)</label><input type="number" id="cf-imp" name="importo" min="1" max="100000" step="1" required inputmode="numeric" placeholder="10"></div>
  <div class="cf-campo"><label for="cf-freq">Quanto spesso?</label><select id="cf-freq" name="frequenza"><option value="una tantum">Una volta sola</option><option value="mensile">Ogni mese</option><option value="annuale">Ogni anno</option></select></div>
  <div class="cf-campo"><label for="cf-met">Come preferisci?</label><select id="cf-met" name="metodo"><option value="bonifico">Bonifico</option><option value="paypal">PayPal</option><option value="crypto">Crypto</option><option value="altro">Altro / non so</option></select></div>
  <div class="cf-campo"><label for="cf-note">Note (facoltativo)</label><textarea id="cf-note" name="note" rows="3" maxlength="1500" placeholder="Scrivici se hai domande, ad esempio sui lasciti."></textarea></div>
  <div style="position:absolute;left:-9999px;height:0;overflow:hidden" aria-hidden="true"><label for="cf-web">x</label><input type="text" id="cf-web" name="website" tabindex="-1" autocomplete="off"></div>
  <button type="submit" class="cf-btn" id="cf-btn">Voglio sostenere</button>
  <p class="cf-nota">Per ora non incassiamo online: nessun pagamento parte da questa pagina. I tuoi dati servono solo per risponderti.</p>
  <p class="cf-nota">Il sostegno va a questo progetto: non è una donazione a un ente religioso e non è deducibile. Per informazioni sui lasciti testamentali scrivici: ti indichiamo a chi rivolgerti (notaio o ente destinatario).</p>
  <p id="cf-esito" role="status" aria-live="polite"></p>
</form>
</div>

<script>
(function () {
  var form = document.getElementById('cf-form'), esito = document.getElementById('cf-esito'), btn = document.getElementById('cf-btn');
  var ENDPOINT = {{ site.contact_endpoint | default: "" | jsonify }};
  var M = {"val": "Compila nome, email e importo.", "wait": "Invio in corso...", "ver": "Verifica non riuscita. Riprova.", "ok": "Ricevuto, grazie! Ti scriviamo presto all'email che ci hai lasciato.", "inv": "Invio non riuscito. Riprova tra poco.", "net": "Errore di rete. Riprova."};
  var t0 = Date.now(), tm = null;
  function mostra(m, ok, fisso) {
    esito.textContent = m; esito.className = 'cf-visibile' + (ok ? '' : ' cf-errore');
    clearTimeout(tm); if (!fisso) tm = setTimeout(function () { esito.className = ''; }, 4000);
  }
  /* ALTCHA: il worker firma una sfida, il browser trova n tale che SHA-256(salt+n) = challenge */
  var pre = null, preT = 0;
  function hex(b) { return Array.prototype.map.call(new Uint8Array(b), function (x) { return ('0' + x.toString(16)).slice(-2); }).join(''); }
  async function altcha() {
    var sep = ENDPOINT.indexOf('?') < 0 ? '?' : '&';
    var c = await (await fetch(ENDPOINT + sep + 'challenge=1')).json();
    if (!c.challenge) throw new Error('altcha');
    var enc = new TextEncoder();
    for (var n = 0; n <= c.maxnumber; n++) {
      if (hex(await crypto.subtle.digest('SHA-256', enc.encode(c.salt + n))) === c.challenge) {
        return btoa(JSON.stringify({ algorithm: c.algorithm, challenge: c.challenge, number: n, salt: c.salt, signature: c.signature }));
      }
    }
    throw new Error('altcha');
  }
  function prepara() { preT = Date.now(); pre = altcha().catch(function () { return ''; }); }
  prepara();
  function token() {
    if (!pre || Date.now() - preT > 480000) prepara();
    return pre.then(function (v) { if (v) return v; prepara(); return pre; });
  }
  form.addEventListener('submit', function (ev) {
    ev.preventDefault();
    if (!form.checkValidity()) { mostra(M.val, false); return; }
    btn.disabled = true; mostra(M.wait, true, true);
    token().then(function (tk) {
      if (!tk) { mostra(M.ver, false); btn.disabled = false; return; }
      var d = new URLSearchParams();
      d.set('nome', form.nome.value); d.set('email', form.email.value); d.set('website', form.website.value);
      /* il messaggio riassume la scelta: e' l'unico campo "libero" che il worker inoltra via email */
      var msg = 'SOSTEGNO - importo: ' + form.importo.value + ' EUR | frequenza: ' + form.frequenza.value +
                ' | metodo: ' + form.metodo.value + (form.note.value.trim() ? '\n\nNote: ' + form.note.value.trim() : '');
      d.set('messaggio', msg);
      d.set('altcha', tk); d.set('t', String(t0)); d.set('tipo', 'sostegno-web');
      d.set('sito', location.hostname); d.set('pagina', location.pathname);
      return fetch(ENDPOINT, { method: 'POST', body: d }).then(function (r) { return r.json(); }).then(function (j) {
        if (j.status === 'ok') { form.reset(); mostra(M.ok, true); } else { mostra(M.inv, false); }
        prepara(); btn.disabled = false; t0 = Date.now();
      });
    }).catch(function () { mostra(M.net, false); prepara(); btn.disabled = false; });
  });
})();
</script>
{%- endif -%}
