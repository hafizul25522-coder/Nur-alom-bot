const {
  default: makeWASocket,
  useMultiFileAuthState,
  DisconnectReason,
  fetchLatestBaileysVersion
} = require('@whiskeysockets/baileys');
const { Boom } = require('@hapi/boom');
const pino = require('pino');
const qrcode = require('qrcode-terminal');
const yts = require('yt-search');
const ytdl = require('@distube/ytdl-core');

const PREFIX = '!';
const PORN_KEYWORDS = [
  'porn', 'xxx', 'sex', 'xnxx', 'xvideos', 'pornhub',
  'nude', 'nsfw', 'hentai', 'redtube', 'brazzers', 'onlyfans'
];
const LINK_REGEX = /(https?:\/\/|www\.|chat\.whatsapp\.com\/|t\.me\/)/i;
const AUTO_REACT_EMOJIS = ['👍', '❤️', '😂', '🔥', '✨'];

const warnings = new Map();
const MAX_WARNINGS = 3;

let antiLinkEnabled = true;
let antiStickerEnabled = false;
let autoReactEnabled = true;

function getWarningKey(groupId, userId) {
  return `${groupId}:${userId}`;
}

function addWarning(groupId, userId) {
  const key = getWarningKey(groupId, userId);
  const count = (warnings.get(key) || 0) + 1;
  warnings.set(key, count);
  return count;
}

function resetWarning(groupId, userId) {
  warnings.delete(getWarningKey(groupId, userId));
}

async function isGroupAdmin(sock, groupId, userId) {
  try {
    const metadata = await sock.groupMetadata(groupId);
    const participant = metadata.participants.find(p => p.id === userId);
    return Boolean(
      participant && (participant.admin === 'admin' || participant.admin === 'superadmin')
    );
  } catch {
    return false;
  }
}

function getMessageText(msg) {
  const m = msg.message;
  if (!m) return '';
  return (
    m.conversation ||
    m.extendedTextMessage?.text ||
    m.imageMessage?.caption ||
    m.videoMessage?.caption ||
    ''
  );
}

async function startBot() {
  const { state, saveCreds } = await useMultiFileAuthState('auth_info');
  const { version } = await fetchLatestBaileysVersion();

  const sock = makeWASocket({
    version,
    logger: pino({ level: 'silent' }),
    auth: state,
    browser: ['Nur-alom-bot', 'Chrome', '1.0.0']
  });

  sock.ev.on('creds.update', saveCreds);

  sock.ev.on('connection.update', ({ connection, lastDisconnect, qr }) => {
    if (qr) {
      console.log('Scan this QR code with WhatsApp:');
      qrcode.generate(qr, { small: true });
    }
    if (connection === 'close') {
      const statusCode = new Boom(lastDisconnect?.error)?.output?.statusCode;
      const shouldReconnect = statusCode !== DisconnectReason.loggedOut;
      console.log('Connection closed. Reconnecting:', shouldReconnect);
      if (shouldReconnect) startBot();
    } else if (connection === 'open') {
      console.log('Nur-alom-bot is now connected!');
    }
  });

  sock.ev.on('group-participants.update', async (update) => {
    const { id: groupId, participants, action } = update;
    try {
      const metadata = await sock.groupMetadata(groupId);
      const groupName = metadata.subject || 'this group';

      for (const user of participants) {
        const mention = `@${user.split('@')[0]}`;
        if (action === 'add') {
          await sock.sendMessage(groupId, {
            text: `স্বাগতম ${mention}! *${groupName}* গ্রুপে আপনাকে স্বাগতম।`,
            mentions: [user]
          });
        } else if (action === 'remove') {
          await sock.sendMessage(groupId, {
            text: `বিদায় ${mention}! *${groupName}* গ্রুপ থেকে চলে যাওয়ার জন্য শুভকামনা।`,
            mentions: [user]
          });
        }
      }
    } catch (err) {
      console.error('Group update error:', err);
    }
  });

  sock.ev.on('messages.upsert', async ({ messages }) => {
    const msg = messages[0];
    if (!msg?.message || msg.key.fromMe) return;

    const chatId = msg.key.remoteJid;
    const isGroup = chatId.endsWith('@g.us');
    const sender = msg.key.participant || chatId;
    const text = getMessageText(msg).trim();
    const lowerText = text.toLowerCase();

    if (autoReactEnabled && msg.key.id) {
      const emoji = AUTO_REACT_EMOJIS[Math.floor(Math.random() * AUTO_REACT_EMOJIS.length)];
      await sock.sendMessage(chatId, {
        react: { text: emoji, key: msg.key }
      }).catch(() => {});
    }

    if (isGroup) {
      const senderIsAdmin = await isGroupAdmin(sock, chatId, sender);
      const hasMedia = Boolean(msg.message.imageMessage || msg.message.videoMessage);
      const hasPornWord = PORN_KEYWORDS.some(word => lowerText.includes(word));

      if (!senderIsAdmin && (hasPornWord || (hasMedia && msg.message.viewOnceMessage))) {
        const count = addWarning(chatId, sender);
        await sock.sendMessage(chatId, { delete: msg.key }).catch(() => {});
        if (count >= MAX_WARNINGS) {
          await sock.sendMessage(chatId, {
            text: `@${sender.split('@')[0]} আপত্তিকর কন্টেন্টের জন্য ${MAX_WARNINGS} বার ওয়ার্নিং পেয়েছেন। গ্রুপ থেকে বের করা হচ্ছে।`,
            mentions: [sender]
          });
          await sock.groupParticipantsUpdate(chatId, [sender], 'remove').catch(() => {});
          resetWarning(chatId, sender);
        } else {
          await sock.sendMessage(chatId, {
            text: `@${sender.split('@')[0]} সতর্কবার্তা (${count}/${MAX_WARNINGS}): আপত্তিকর ছবি/ভিডিও বা শব্দ গ্রহণযোগ্য নয়।`,
            mentions: [sender]
          });
        }
        return;
      }

      if (!senderIsAdmin && antiLinkEnabled && LINK_REGEX.test(text)) {
        await sock.sendMessage(chatId, { delete: msg.key }).catch(() => {});
        await sock.sendMessage(chatId, {
          text: `@${sender.split('@')[0]} এই গ্রুপে লিংক দেওয়া নিষিদ্ধ।`,
          mentions: [sender]
        });
        return;
      }

      if (!senderIsAdmin && antiStickerEnabled && msg.message.stickerMessage) {
        await sock.sendMessage(chatId, { delete: msg.key }).catch(() => {});
        await sock.sendMessage(chatId, {
          text: `@${sender.split('@')[0]} এই গ্রুপে স্টিকার দেওয়া নিষিদ্ধ।`,
          mentions: [sender]
        });
        return;
      }
    }

    if (!text.startsWith(PREFIX)) return;
    const [cmdName, ...args] = text.slice(PREFIX.length).trim().split(/\s+/);
    const command = (cmdName || '').toLowerCase();

    if (command === 'ping') {
      await sock.sendMessage(chatId, { text: 'Pong! বট সচল আছে।' });
    } else if (command === 'antilink' && isGroup) {
      if (!(await isGroupAdmin(sock, chatId, sender))) return;
      antiLinkEnabled = args[0] === 'on';
      await sock.sendMessage(chatId, {
        text: `Anti-link ${antiLinkEnabled ? 'চালু' : 'বন্ধ'} করা হয়েছে।`
      });
    } else if (command === 'antisticker' && isGroup) {
      if (!(await isGroupAdmin(sock, chatId, sender))) return;
      antiStickerEnabled = args[0] === 'on';
      await sock.sendMessage(chatId, {
        text: `Anti-sticker ${antiStickerEnabled ? 'চালু' : 'বন্ধ'} করা হয়েছে।`
      });
    } else if (command === 'autoreact') {
      if (isGroup && !(await isGroupAdmin(sock, chatId, sender))) return;
      autoReactEnabled = args[0] === 'on';
      await sock.sendMessage(chatId, {
        text: `Auto-react ${autoReactEnabled ? 'চালু' : 'বন্ধ'} করা হয়েছে।`
      });
    } else if (command === 'song' || command === 'play') {
      const query = args.join(' ');
      if (!query) {
        await sock.sendMessage(chatId, { text: 'গানের নাম লিখুন। যেমন: !song tum hi ho' });
        return;
      }
      try {
        const search = await yts(query);
        const video = search.videos?.[0];
        if (!video) {
          await sock.sendMessage(chatId, { text: 'কোনো গান পাওয়া যায়নি।' });
          return;
        }
        await sock.sendMessage(chatId, {
          text: `ডাউনলোড হচ্ছে: *${video.title}*`
        });
        const stream = ytdl(video.url, { filter: 'audioonly', quality: 'highestaudio' });
        const chunks = [];
        for await (const chunk of stream) {
          chunks.push(chunk);
        }
        const audioBuffer = Buffer.concat(chunks);
        await sock.sendMessage(chatId, {
          audio: audioBuffer,
          mimetype: 'audio/mpeg',
          ptt: false
        });
      } catch (err) {
        console.error('Song error:', err);
        await sock.sendMessage(chatId, { text: 'গান পাঠাতে সমস্যা হয়েছে।' });
      }
    }
  });
}

startBot();
