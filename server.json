// language: JavaScript, file: server.js, runtime: Node.js 18+
const fs = require('fs');
const path = require('path');
const express = require('express');
const pino = require('pino');
const QRCode = require('qrcode');
const {
    default: makeWASocket,
    useMultiFileAuthState,
    DisconnectReason,
    fetchLatestBaileysVersion,
    jidNormalizedUser,
} = require('@whiskeysockets/baileys');

const PORT = process.env.PORT || 3000;
const AUTH_DIR = process.env.AUTH_DIR || path.join(__dirname, 'auth');
const PROT_FILE = path.join(__dirname, 'protect.json');
const BOT_NAME = 'AIZEN';
const QR_TTL_MS = 60_000;

// ---------- protection store ----------
function loadProt() {
    if (!fs.existsSync(PROT_FILE)) return { groups: {} };
    try {
        const raw = JSON.parse(fs.readFileSync(PROT_FILE, 'utf8'));
        if (!raw || typeof raw !== 'object' || !raw.groups || typeof raw.groups !== 'object') return { groups: {} };
        return raw;
    } catch { return { groups: {} }; }
}
const prot = loadProt();
const saveProt = () => fs.writeFileSync(PROT_FILE, JSON.stringify(prot, null, 2));
const groupProt = jid => {
    if (!prot.groups[jid]) {
        prot.groups[jid] = {
            antilink: false, antibot: false, antispam: false,
            antidelete: false, muted: false,
            welcome: false, welcomeText: 'مرحباً @user في @group',
            bye: false, byeText: 'وداعاً @user',
        };
    }
    return prot.groups[jid];
};
const warnings = {};
const spamTrack = {};
const recentMessages = new Map();

const toNumber = jid => String(jid || '').split('@')[0].split(':')[0].replace(/\D/g, '');

// ---------- helpers ----------
const LINK_RE = /(https?:\/\/|www\.)\S+/i;
const BOT_NAME_RE = /\b(bot|ai|assistant|brat|zarf|aizen)\b/i;
const participantJid = p => p?.id || p?.jid || p?.lid || '';

async function removeMember(groupJid, userJid) {
    try {
        await sock.groupParticipantsUpdate(groupJid, [jidNormalizedUser(userJid)], 'remove');
        return true;
    } catch { return false; }
}
function looksLikeBot(msg) {
    if (BOT_NAME_RE.test(msg.pushName || '')) return true;
    return /:\d+@(s\.whatsapp\.net|lid)$/.test(msg.key.participant || '');
}
function memberHasLinkedDevice(p) {
    const fields = [p?.id, p?.jid, p?.lid, p?.phoneNumber, p?.participant].filter(Boolean);
    return fields.some(f => /:\d+@(s\.whatsapp\.net|lid)$/.test(String(f)));
}
function formatText(tpl, { user, group }) {
    return String(tpl || '').replace(/@user/g, '@' + user).replace(/@group/g, group);
}
function isAdminByMeta(meta, senderJid) {
    const sn = toNumber(senderJid);
    if (!sn) return false;
    const entry = (meta?.participants || []).find(p =>
        toNumber(p.id) === sn || toNumber(p.lid) === sn ||
        toNumber(p.jid) === sn || toNumber(p.phoneNumber) === sn
    );
    return !!(entry && (entry.admin === 'admin' || entry.admin === 'superadmin'));
}

// ---------- state ----------
let sock = null;
let connected = false;
let userJid = null;
let pairingCode = null;
let qrString = null;
let qrImage = null;
let qrTs = 0;
let starting = false;
const startTime = Date.now();

function currentQrImage() {
    if (!qrImage) return null;
    if (Date.now() - qrTs > QR_TTL_MS) { qrImage = null; qrString = null; return null; }
    return qrImage;
}
setInterval(() => {
    if (!connected && qrImage && Date.now() - qrTs > QR_TTL_MS) { qrImage = null; qrString = null; }
}, 10_000);

// ---------- socket ----------
async function startSocket() {
    if (starting) return;
    starting = true;
    try {
        const { state, saveCreds } = await useMultiFileAuthState(AUTH_DIR);
        const { version } = await fetchLatestBaileysVersion();

        sock = makeWASocket({
            version,
            auth: state,
            logger: pino({ level: 'silent' }),
            printQRInTerminal: false,
            browser: [BOT_NAME, 'Chrome', '1.0.0'],
        });

        sock.ev.on('creds.update', saveCreds);

        sock.ev.on('connection.update', async (u) => {
            const { connection, lastDisconnect, qr } = u;
            if (qr) {
                qrString = qr;
                qrTs = Date.now();
                try { qrImage = await QRCode.toDataURL(qr, { margin: 1, width: 340 }); } catch { qrImage = null; }
            }
            if (connection === 'open') {
                connected = true;
                userJid = sock.user?.id || null;
                pairingCode = null; qrString = null; qrImage = null; qrTs = 0;
                console.log(`[${BOT_NAME}] connected as`, userJid);
            }
            if (connection === 'close') {
                connected = false;
                const code = lastDisconnect?.error?.output?.statusCode;
                if (code !== DisconnectReason.loggedOut) {
                    console.log(`[${BOT_NAME}] reconnecting...`);
                    starting = false;
                    setTimeout(() => startSocket(), 2000);
                } else {
                    console.log(`[${BOT_NAME}] logged out — delete ./auth to relink`);
                    starting = false;
                }
            }
        });

        sock.ev.on('group-participants.update', async (ev) => {
            try {
                const { id, participants, action } = ev;
                const meta = await sock.groupMetadata(id);
                const subject = meta?.subject || id;
                const cfg = groupProt(id);
                if (action === 'add') {
                    for (const p of participants) {
                        const jid = jidNormalizedUser(p);
                        if (cfg.welcome) await sock.sendMessage(id, { text: formatText(cfg.welcomeText, { user: toNumber(jid), group: subject }), mentions: [jid] });
                    }
                } else if (action === 'remove') {
                    for (const p of participants) {
                        const jid = jidNormalizedUser(p);
                        if (cfg.bye) await sock.sendMessage(id, { text: formatText(cfg.byeText, { user: toNumber(jid), group: subject }), mentions: [jid] });
                    }
                }
            } catch (e) { console.error('participants:', e.message); }
        });

        sock.ev.on('messages.update', async (updates) => {
            for (const u of updates) {
                try {
                    const stub = u.update?.messageStubType;
                    const isRevoke = stub === 0 || u.update?.message?.protocolMessage?.type === 0;
                    if (!isRevoke) continue;
                    const key = u.key || {};
                    const groupJid = key.remoteJid || '';
                    if (!groupJid.endsWith('@g.us')) continue;
                    const cfg = groupProt(groupJid);
                    if (!cfg.antidelete) continue;
                    const orig = recentMessages.get(key.id);
                    if (!orig) continue;
                    const senderJid = orig.sender || key.participant || key.remoteJid;
                    await sock.sendMessage(groupJid, {
                        text: `antidelete: @${toNumber(senderJid)} deleted: "${orig.text}"`,
                        mentions: [senderJid],
                    });
                } catch {}
            }
        });

        const isGroupAdmin = async (msg) => {
            const here = msg.key.remoteJid;
            if (!here.endsWith('@g.us')) return false;
            try {
                const meta = await sock.groupMetadata(here);
                return isAdminByMeta(meta, msg.key.participant || here);
            } catch { return false; }
        };

        // ---------- protection commands ----------
        const handleProtection = async (text, msg) => {
            const here = msg.key.remoteJid;
            const body = text.trim();
            const parts = body.split(/\s+/);
            const sub = (parts[0] || '').toLowerCase();
            const arg = (parts[1] || '').toLowerCase();

            const words = ['scan', 'status', 'antilink', 'antibot', 'antispam', 'antidelete', 'mute', 'unmute', '7el', 'sed', 'welcome', 'bye', 'warn', 'warnings', 'warns', 'resetwarn'];
            if (!words.includes(sub)) return null;
            if (!here.endsWith('@g.us')) return 'not a group';
            const p = groupProt(here);

            if (sub === 'scan') {
                const meta = await sock.groupMetadata(here);
                const linked = meta.participants.filter(memberHasLinkedDevice).map(participantJid);
                if (!linked.length) return 'no linked-device members';
                const tags = linked.map(j => '@' + toNumber(j)).join(' ');
                await sock.sendMessage(here, { text: `linked (${linked.length}):\n${tags}`, mentions: linked });
                return null;
            }

            if (sub === 'status' || sub === '') {
                return `antilink: ${p.antilink ? 'on' : 'off'}\n` +
                       `antibot: ${p.antibot ? 'on' : 'off'}\n` +
                       `antispam: ${p.antispam ? 'on' : 'off'}\n` +
                       `antidelete: ${p.antidelete ? 'on' : 'off'}\n` +
                       `muted: ${p.muted ? 'on' : 'off'}\n` +
                       `welcome: ${p.welcome ? 'on' : 'off'}\n` +
                       `bye: ${p.bye ? 'on' : 'off'}`;
            }

            if (['antilink', 'antibot', 'antispam', 'antidelete'].includes(sub)) {
                if (arg !== 'on' && arg !== 'off') return `usage: ${sub} on|off`;
                p[sub] = arg === 'on'; saveProt();
                return `${sub}: ${arg}`;
            }

            if (sub === 'mute' || sub === 'unmute') { p.muted = sub === 'mute'; saveProt(); return p.muted ? 'muted' : 'unmuted'; }
            if (sub === '7el') { p.muted = false; saveProt(); return 'opened'; }
            if (sub === 'sed') { p.muted = true; saveProt(); return 'closed'; }

            if (sub === 'welcome') {
                if (arg === 'on' || arg === 'off') { p.welcome = arg === 'on'; saveProt(); return `welcome: ${arg}`; }
                const custom = body.replace(/^welcome\s*/i, '').trim();
                if (custom) { p.welcomeText = custom; saveProt(); return 'welcome set'; }
                return 'usage: welcome on|off | welcome <text>';
            }

            if (sub === 'bye') {
                if (arg === 'on' || arg === 'off') { p.bye = arg === 'on'; saveProt(); return `bye: ${arg}`; }
                const custom = body.replace(/^bye\s*/i, '').trim();
                if (custom) { p.byeText = custom; saveProt(); return 'bye set'; }
                return 'usage: bye on|off | bye <text>';
            }

            if (sub === 'warn') {
                const mention = (msg.message?.extendedTextMessage?.contextInfo?.mentionedJid || [])[0];
                const target = mention || (arg && /^\d{10,}$/.test(arg) ? arg + '@s.whatsapp.net' : null);
                if (!target) return 'usage: warn @user [reason]';
                const num = toNumber(target);
                const reason = body.replace(/^warn\s*/i, '').replace(/\S+\s*/, '').trim() || 'no reason';
                if (!warnings[here]) warnings[here] = {};
                warnings[here][num] = (warnings[here][num] || 0) + 1;
                const w = warnings[here][num];
                if (w >= 3) { await removeMember(here, target); delete warnings[here][num]; return `warn 3/3 — kicked @${num} (${reason})`; }
                return `warning ${w}/3 @${num} (${reason})`;
            }

            if (sub === 'warnings' || sub === 'warns') {
                const list = Object.entries(warnings[here] || {});
                return list.length ? list.map(([n, c]) => `@${n}: ${c}/3`).join('\n') : 'no warnings';
            }

            if (sub === 'resetwarn') {
                const mention = (msg.message?.extendedTextMessage?.contextInfo?.mentionedJid || [])[0];
                if (!mention) return 'usage: resetwarn @user';
                const num = toNumber(mention);
                if (warnings[here] && warnings[here][num]) { delete warnings[here][num]; return `cleared @${num}`; }
                return 'no warnings for that user';
            }
            return null;
        };

        // ---------- protection pipeline ----------
        const runProtection = async (text, msg) => {
            const here = msg.key.remoteJid;
            if (!here.endsWith('@g.us')) return false;
            const senderJid = msg.key.participant || here;
            const p = groupProt(here);
            const senderNum = toNumber(senderJid);

            const meta = await sock.groupMetadata(here);
            const isAdmin = isAdminByMeta(meta, senderJid);

            if (p.muted && !isAdmin) {
                try {
                    await sock.sendMessage(here, {
                        delete: { remoteJid: here, fromMe: false, id: msg.key.id, participant: jidNormalizedUser(senderJid) },
                    });
                } catch {}
                return true;
            }
            if (isAdmin) return false;

            if (p.antilink && LINK_RE.test(text)) {
                try { await sock.sendMessage(here, { delete: { remoteJid: here, fromMe: false, id: msg.key.id, participant: senderJid } }); } catch {}
                await removeMember(here, senderJid);
                await sock.sendMessage(here, { text: `antilink: kicked @${senderNum}`, mentions: [senderJid] });
                return true;
            }
            if (p.antibot && looksLikeBot(msg)) {
                await removeMember(here, senderJid);
                await sock.sendMessage(here, { text: `antibot: kicked @${senderNum}`, mentions: [senderJid] });
                return true;
            }
            if (p.antispam) {
                const key = here + '|' + senderNum;
                const now = Date.now();
                if (!spamTrack[key]) spamTrack[key] = [];
                spamTrack[key].push(now);
                spamTrack[key] = spamTrack[key].filter(t => now - t < 3000);
                if (spamTrack[key].length >= 3) {
                    spamTrack[key] = [];
                    if (!warnings[here]) warnings[here] = {};
                    warnings[here][senderNum] = (warnings[here][senderNum] || 0) + 1;
                    const w = warnings[here][senderNum];
                    if (w >= 3) {
                        await removeMember(here, senderJid);
                        delete warnings[here][senderNum];
                        await sock.sendMessage(here, { text: `antispam: kicked @${senderNum} (3 warnings)`, mentions: [senderJid] });
                    } else {
                        await sock.sendMessage(here, { text: `antispam: warning ${w}/3 @${senderNum}`, mentions: [senderJid] });
                    }
                    return true;
                }
            }
            return false;
        };

        // ---------- messages ----------
        sock.ev.on('messages.upsert', async ({ messages, type }) => {
            if (type !== 'notify') return;
            for (const msg of messages) {
                if (!msg.message) continue;

                const text =
                    msg.message.conversation ||
                    msg.message.extendedTextMessage?.text ||
                    msg.message.imageMessage?.caption || '';

                if (text && msg.key?.id) {
                    recentMessages.set(msg.key.id, {
                        jid: msg.key.remoteJid, text,
                        sender: msg.key.participant || msg.key.remoteJid,
                        ts: Date.now(),
                    });
                    if (recentMessages.size > 500) {
                        const oldest = [...recentMessages.keys()].slice(0, 100);
                        for (const k of oldest) recentMessages.delete(k);
                    }
                }
                if (!text) continue;
                const trimmed = text.trim();

                const protReply = await handleProtection(trimmed, msg).catch(e => { console.error(e.message); return null; });
                if (protReply !== null) {
                    if (!(await isGroupAdmin(msg))) {
                        await sock.sendMessage(msg.key.remoteJid, { text: 'admin only' }, { quoted: msg });
                        continue;
                    }
                    if (protReply) await sock.sendMessage(msg.key.remoteJid, { text: protReply }, { quoted: msg });
                    continue;
                }

                try {
                    const handled = await runProtection(trimmed, msg);
                    if (handled) continue;
                } catch (e) { console.error(e.message); }
            }
        });
    } catch (e) {
        starting = false;
        console.error('startSocket:', e.message);
    }
}

// ---------- express ----------
const app = express();
app.use(express.json());

app.get('/', (req, res) => {
    res.send(`<!doctype html><html><head><meta charset="utf-8"><title>Aizen</title></head>
<body style="background:#000;color:#fff;font-family:monospace;padding:20px">
<h2>Aizen</h2>
<p id="st">loading...</p>
<div id="qrbox"></div>
<input id="ph" placeholder="2126xxxxxxxx" />
<button onclick="pair()">Pair</button>
<pre id="out"></pre>
<script>
let lastQr='';
async function poll(){
  const s = await (await fetch('/api/status')).json();
  document.getElementById('st').textContent = s.connected ? 'connected: '+s.user : 'not connected'+(s.pairingCode?' code: '+s.pairingCode:'');
  const qb = document.getElementById('qrbox');
  if(!s.connected && s.qrImage){
    if(s.qrImage !== lastQr){ lastQr = s.qrImage; qb.innerHTML = '<img src="'+s.qrImage+'" width="260">'; }
  } else { lastQr=''; qb.innerHTML=''; }
  setTimeout(poll, 2500);
}
async function pair(){
  const phone = document.getElementById('ph').value.replace(/\\D/g,'');
  const r = await (await fetch('/api/pair',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({phone})})).json();
  document.getElementById('out').textContent = JSON.stringify(r,null,2);
}
poll();
</script></body></html>`);
});

app.post('/api/pair', async (req, res) => {
    try {
        const phone = String(req.body?.phone || '').replace(/\D/g, '');
        if (!phone) return res.status(400).json({ ok: false, error: 'phone required' });
        if (connected) return res.json({ ok: true, already: true, user: userJid });
        if (!sock) await startSocket();
        if (!sock.authState.creds.registered) {
            const code = await sock.requestPairingCode(phone);
            pairingCode = code;
            return res.json({ ok: true, pairingCode: code });
        }
        res.json({ ok: true, already: true });
    } catch (e) { res.status(500).json({ ok: false, error: e.message }); }
});

app.get('/api/status', (req, res) => {
    res.json({ connected, user: userJid, pairingCode, qrImage: currentQrImage() });
});

app.listen(PORT, () => console.log(`[${BOT_NAME}] panel on :${PORT}`));
startSocket().catch(e => console.error('boot:', e.message));
