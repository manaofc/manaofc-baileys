<div align="center">
  <h1>💫 manaofc-baileys</h1>
  <p><em>High-performance WhatsApp Web API — self-contained Baileys fork for bots, automation, and production systems.</em></p>

  <img src="https://files.catbox.moe/mdrw8r.png" width="400" alt="manaofc-baileys Banner" />
  <br><br>

  <p>
    <img src="https://img.shields.io/badge/version-0.0.12-blueviolet?logo=npm" alt="version" />
    <img src="https://img.shields.io/badge/license-MIT-success" alt="license" />
    <img src="https://img.shields.io/badge/Node.js-%3E%3D20-339933?logo=node.js&logoColor=white" alt="Node.js" />
    <img src="https://img.shields.io/badge/Module-CommonJS-F7DF1E?logo=javascript&logoColor=black" alt="CJS" />
    <img src="https://img.shields.io/badge/Bundle-Self--contained-7F5AF0" alt="Self-contained" />
  </p>
</div>

> [!IMPORTANT]
> **manaofc-baileys** is an unofficial WhatsApp Web API library. It is not affiliated with, authorized by, maintained by, sponsored by, or endorsed by WhatsApp or Meta.
>
> Use this project responsibly and comply with WhatsApp Terms of Service and applicable laws.

> [!NOTE]
> Built on the Baileys ecosystem with performance-oriented changes and a fully self-contained bundle (no extra npm install required for core usage).

---

## 📌 Overview

**manaofc-baileys** is a modified, performance-focused fork of the Baileys WhatsApp Web API.  
It connects to WhatsApp over pure WebSocket (no browser required) so you can build bots, automation, and business tools.

The package is **self-contained**: core dependencies (including a pino-compatible logger) are bundled. Install once and start coding.

### ✨ Highlights

| Feature | Description |
|---|---|
| 🔌 Multi-Device | Full WhatsApp Multi-Device protocol support |
| 📱 QR & Pairing Code | Classic QR login and custom pairing codes |
| 🖱️ Interactive Messages | Buttons, lists, native-flow / CTA style messages |
| 🖼️ Album | Send multiple images/videos as one album |
| 📢 Newsletter / Channel | Channel create, follow, post, react, and manage |
| 👥 Groups | Create, add/remove members, promote/demote, settings, invite links |
| 🏷️ Labels & Business | Business labels and catalog/product related surfaces |
| 📊 Polls & Reactions | Create polls and react to messages |
| 📍 Presence | Online, typing, recording, paused |
| 🔒 Privacy | Block/unblock, profile picture, status, last seen |
| 📹 Video Notes (PTV) | Send round camera video notes (push-to-video bubbles) with `sendPTV` |
| 📞 Calls & Call Links | Create voice/video call links, listen for incoming calls, auto-reject |
| 🗄️ Auth State | Multi-file auth state + cacheable Signal key store |
| 📦 Self-contained | Single package — no mandatory peer dependencies for basic use |

### 🗺️ What can you do?

| I want to… | Use | Section |
|---|---|---|
| Login and stay logged in | `useMultiFileAuthState` | [Session Storage](#-session-storage) |
| Login without QR scan | pairing code | [Pairing Code](#-pairing-code) |
| Handle incoming messages | `messages.upsert` | [Receiving Messages](#-receiving-messages) |
| Send text, image, video, document, location, poll | `sock.sendMessage` | [Sending Messages](#-sending-messages) |
| Send buttons / lists | `buttons` / `sections` / `interactiveButtons` payload | [Interactive Messages](#-interactive-messages) |
| Send album | album message content | [Album](#-album) |
| Send round video note (PTV) | `sock.sendPTV(jid, video)` | [Video Notes (PTV)](#-video-notes-ptv) |
| Create voice / video call link | `createVoiceCallLink()` / `createVideoCallLink()` | [Call Links](#-call-links--incoming-calls) |
| Handle or reject incoming calls | `onCall()` / `setAutoReject()` | [Call Links](#-call-links--incoming-calls) |
| Manage channels | newsletter helpers / `sendMessage` to `@newsletter` | [Newsletter / Channel](#-newsletter--channel) |
| Manage groups | `groupCreate`, `groupParticipantsUpdate`, … | [Groups](#-groups) |
| Presence & read receipts | `sendPresenceUpdate`, `readMessages` | [Presence](#-presence--read-receipts) |
| Profile picture | profile picture helpers | [Profile Picture](#-profile-picture) |
| Track latest WA Web version | `fetchLatestBaileysVersion` | [Connection](#-basic-connection) |

---

## ⚙️ Requirements

- **Node.js 18+** (see `engines` in `package.json`)
- npm (or compatible package manager)
- A WhatsApp account for pairing

Check your Node version:

```bash
node -v
```

---

## 📦 Installation

```bash
npm install manaofc-baileys
```

Or install from a local tarball / zip if you distribute the package that way:

```bash
npm install ./manaofc-baileys-0.0.11.tgz
```

This package is **CommonJS**. Use `require()` (or dynamic `import()` if you prefer).

```js
const {
  default: makeWASocket,
  useMultiFileAuthState,
  fetchLatestBaileysVersion,
  DisconnectReason,
  makeCacheableSignalKeyStore,
  pino,
  Boom,
  isBoom
} = require('manaofc-baileys')
```

---

## 🚀 Basic Connection

```js
const {
  default: makeWASocket,
  useMultiFileAuthState,
  fetchLatestBaileysVersion,
  DisconnectReason,
  makeCacheableSignalKeyStore,
  pino,
  isBoom
} = require('manaofc-baileys')

async function startBot() {
  const { state, saveCreds } = await useMultiFileAuthState('auth_info_baileys')
  const { version, isLatest } = await fetchLatestBaileysVersion()
  console.log(`Using WA v${version.join('.')}, isLatest: ${isLatest}`)

  const silent = pino({ level: 'silent' })

  const sock = makeWASocket({
    version,
    auth: {
      creds: state.creds,
      keys: makeCacheableSignalKeyStore(state.keys, silent)
    },
    printQRInTerminal: true,
    browser: ['Ubuntu', 'Chrome', '22.04.4'],
    logger: silent,
    markOnlineOnConnect: false,
    syncFullHistory: false,
    generateHighQualityLinkPreview: true
  })

  sock.ev.on('creds.update', saveCreds)

  sock.ev.on('connection.update', (update) => {
    const { connection, lastDisconnect, qr } = update

    if (qr) {
      console.log('QR Code received — scan with WhatsApp')
    }

    if (connection === 'open') {
      console.log('WhatsApp connected')
    }

    if (connection === 'close') {
      const statusCode = isBoom(lastDisconnect?.error)
        ? lastDisconnect.error.output?.statusCode
        : lastDisconnect?.error?.output?.statusCode

      const shouldReconnect = statusCode !== DisconnectReason.loggedOut

      if (shouldReconnect) {
        startBot()
      } else {
        console.log('Logged out — delete auth folder and pair again')
      }
    }
  })

  return sock
}

startBot()
```

### Recommended production socket options

| Option | Suggested | Why |
|---|---|---|
| `logger` | `pino({ level: 'silent' })` | Less noise, less I/O |
| `markOnlineOnConnect` | `false` | Keeps phone notifications working |
| `syncFullHistory` | `false` | Faster startup, lower memory |
| `generateHighQualityLinkPreview` | `true` | Better link cards when needed |
| `getMessage` | your store lookup | Required for proper retries / quotes |
| `browser` | `['Ubuntu', 'Chrome', '22.04.4']` | Stable linked-device label |

```js
const sock = makeWASocket({
  version,
  auth: {
    creds: state.creds,
    keys: makeCacheableSignalKeyStore(state.keys, silent)
  },
  browser: ['Ubuntu', 'Chrome', '22.04.4'],
  logger: silent,
  printQRInTerminal: false,
  markOnlineOnConnect: false,
  syncFullHistory: false,
  generateHighQualityLinkPreview: true,
  getMessage: async (key) => {
    // return stored message if you keep a message store
    return undefined
  }
})
```

---

## 💾 Session Storage

Always wire `saveCreds` to `creds.update` or the session will not persist:

```js
sock.ev.on('creds.update', saveCreds)
```

### Multi-file (default pattern)

```js
const { useMultiFileAuthState } = require('manaofc-baileys')
const { state, saveCreds } = await useMultiFileAuthState('./auth_info_baileys')
```

### Cacheable Signal key store

Reduces disk/DB hits on every decrypt — recommended for busy bots:

```js
const { makeCacheableSignalKeyStore } = require('manaofc-baileys')

const sock = makeWASocket({
  auth: {
    creds: state.creds,
    keys: makeCacheableSignalKeyStore(state.keys, logger)
  },
  logger
})
```

Losing the auth folder means pairing again. Leaking it means someone else can use the account — treat it like a password.

---

## 🔐 Pairing Code

Request a pairing code after the socket is created (when not yet registered):

```js
const phoneNumber = '94712345678' // international format, digits only

if (!state.creds.registered) {
  // default random code
  const code = await sock.requestPairingCode(phoneNumber)
  console.log('Pairing code:', code)

  // or custom 8-character code
  // const code = await sock.requestPairingCode(phoneNumber, 'MANAOFC6')
}
```

- Use full international number (`94…`), not a local leading-zero form (`08…`).
- Custom codes must be exactly **8 characters**.

---

## 📩 Receiving Messages

```js
sock.ev.on('messages.upsert', async ({ messages, type }) => {
  if (type !== 'notify') return

  const m = messages[0]
  if (!m?.message) return

  const text =
    m.message.conversation ||
    m.message.extendedTextMessage?.text ||
    m.message.imageMessage?.caption ||
    m.message.videoMessage?.caption ||
    ''

  console.log('From:', m.key.remoteJid)
  console.log('Text:', text)
})
```

Useful helpers exported by the package:

```js
const {
  getContentType,
  normalizeMessageContent,
  extractMessageContent,
  jidNormalizedUser,
  isJidGroup,
  isJidNewsletter
} = require('manaofc-baileys')
```

---

## 💬 Sending Messages

### Text

```js
await sock.sendMessage(jid, { text: 'Hello from manaofc-baileys' })
```

### Mentions

```js
await sock.sendMessage(jid, {
  text: 'Hi @6281234567890',
  mentions: ['6281234567890@s.whatsapp.net']
})
```

### Image / Video / Document / Location

```js
await sock.sendMessage(jid, {
  image: { url: 'https://example.com/photo.jpg' },
  caption: 'Photo'
})

await sock.sendMessage(jid, {
  video: { url: './clip.mp4' },
  caption: 'Video'
})

await sock.sendMessage(jid, {
  document: { url: './report.pdf' },
  mimetype: 'application/pdf',
  fileName: 'report.pdf'
})

await sock.sendMessage(jid, {
  location: {
    degreesLatitude: -6.2,
    degreesLongitude: 106.816666,
    name: 'Jakarta',
    address: 'Jakarta, Indonesia'
  }
})
```

### Poll

```js
await sock.sendMessage(jid, {
  poll: {
    name: 'Pick one',
    values: ['Option A', 'Option B', 'Option C'],
    selectableCount: 1
  }
})
```

### Reaction

```js
await sock.sendMessage(jid, {
  react: {
    text: '❤️',
    key: targetMessage.key
  }
})
```

---

## 🖱️ Interactive Messages

This build supports three kinds of buttons:

| Type | Send with | Use it for |
| --- | --- | --- |
| Classic buttons | `buttons` | Up to 3 simple reply buttons |
| List | `sections` + `buttonText` | Menus with many options |
| Native-flow buttons | `interactiveButtons` | Quick replies, links, call, copy, catalog, single select, payments |

### Classic buttons

```js
await sock.sendMessage(jid, {
  text: 'Choose an option',
  footer: 'manaofc-baileys',
  buttons: [
    { buttonId: 'id1', buttonText: { displayText: 'Option 1' }, type: 1 },
    { buttonId: 'id2', buttonText: { displayText: 'Option 2' }, type: 1 }
  ],
  headerType: 1
})
```

### List message

```js
await sock.sendMessage(jid, {
  text: 'Select from menu',
  footer: 'manaofc',
  title: 'Main Menu',
  buttonText: 'Open Menu',
  sections: [
    {
      title: 'Section 1',
      rows: [
        { title: 'Row 1', rowId: 'row1', description: 'Description' },
        { title: 'Row 2', rowId: 'row2' }
      ]
    }
  ]
})
```

### Native-flow buttons (`interactiveButtons`)

```js
await sock.sendMessage(jid, {
  text: 'Welcome! What would you like to do?',
  title: 'Hello',
  subtitle: 'Pick one',
  footer: 'manaofc-baileys',
  interactiveButtons: [
    { name: 'quick_reply', buttonParamsJson: { display_text: 'Get help', id: 'help' } },
    { name: 'cta_url', buttonParamsJson: { display_text: 'Visit website', url: 'https://example.com' } },
    { name: 'cta_copy', buttonParamsJson: { display_text: 'Copy code', copy_code: 'SAVE20' } },
    { name: 'cta_call', buttonParamsJson: { display_text: 'Call us', phone_number: '+1234567890' } }
  ]
})
```

Each entry in `interactiveButtons` is `{ name, buttonParamsJson }`. `buttonParamsJson` can be a plain object (it is stringified for you) or a JSON string. These are the most common shapes:

| `name` | `buttonParamsJson` |
| --- | --- |
| `quick_reply` | `{ display_text, id }` |
| `cta_url` | `{ display_text, url, merchant_url }` |
| `cta_copy` | `{ display_text, copy_code }` |
| `cta_call` | `{ display_text, phone_number }` |
| `cta_catalog` | `{ business_phone_number }` |
| `open_webview` | `{ title, link: { in_app_webview, url } }` |
| `mpm` | `{ product_id }` |
| `single_select` | `{ title, sections: [{ title, rows: [{ header, title, description, id }] }] }` |
| `send_location`, `address_message` | `{ display_text }` |

Other names are passed through unchanged, so the full set from the WhatsApp Business docs also works.

#### Single select (dropdown-style menu)

```js
await sock.sendMessage(jid, {
  text: 'Choose a plan',
  footer: 'manaofc',
  interactiveButtons: [
    {
      name: 'single_select',
      buttonParamsJson: {
        title: 'Plans',
        sections: [
          {
            title: 'Monthly',
            rows: [
              { header: 'Basic', title: 'Basic plan', description: '$5 / month', id: 'plan_basic' },
              { header: 'Pro', title: 'Pro plan', description: '$10 / month', id: 'plan_pro' }
            ]
          }
        ]
      }
    }
  ]
})
```

#### Header media (optional)

Add `image`, `video`, or `document` to show media above the buttons. Each one accepts a Buffer, a `{ url }` object, or a URL string.

```js
await sock.sendMessage(jid, {
  text: 'Our latest offer',
  title: 'Sale',
  footer: 'Limited time',
  image: { url: 'https://example.com/banner.jpg' },
  interactiveButtons: [
    { name: 'cta_url', buttonParamsJson: { display_text: 'View', url: 'https://example.com' } }
  ]
})
```

For a document, also pass `mimetype`. You can pass a `jpegThumbnail` Buffer for its preview. For a location header, use `location: { degreesLatitude, degreesLongitude, name }`. For a product header, pass `product: { productId, title, description, currencyCode, priceAmount1000, retailerId, url, productImage }` and `businessOwnerJid`.

`hasMediaAttachment` is set automatically when you add media. Pass `hasMediaAttachment: false` to override that.

### Receiving button clicks

Replies to classic buttons, lists, and native-flow buttons all arrive as a different message type. `normalizeMessageContent` turns each reply into `conversation` holding the button `id`. Check the content type first, because plain text also produces `conversation`.

```js
const { getContentType, normalizeMessageContent } = require('manaofc-baileys')

sock.ev.on('messages.upsert', async ({ messages, type }) => {
  if (type !== 'notify') return
  const m = messages[0]
  if (!m?.message) return

  const isClick = [
    'buttonsResponseMessage',
    'listResponseMessage',
    'interactiveResponseMessage'
  ].includes(getContentType(m.message))
  if (!isClick) return

  const id = normalizeMessageContent(m.message)?.conversation
  console.log('Clicked:', id, 'from', m.key.remoteJid)

  if (id === 'help') await sock.sendMessage(m.key.remoteJid, { text: 'How can I help?' })
  if (id === 'plan_pro') await sock.sendMessage(m.key.remoteJid, { text: 'Great choice, Pro plan!' })
})
```

`cta_url`, `cta_copy`, and `cta_call` open or copy something on the user's phone. They don't send a reply back to the bot.

### Notes

- Native-flow rendering depends on the WhatsApp client version and account rollout. Test on real devices before production.
- `templateButtons` and `cards` are not supported in this build. Use `buttons` or `interactiveButtons` instead.
- `review_and_pay` and `payment_info` need payment set up on the WhatsApp Business account.

---

## 🖼️ Album

Album-style multi-media messages are supported at the protocol level. Send multiple images/videos as a single album message when your content builder targets the album message type used by Baileys-compatible libraries.

---

## 📹 Video Notes (PTV)

WhatsApp video notes are the round, auto-looping camera bubbles. `sendPTV` sends any video as one.

```js
// Buffer, local file path, http(s) URL, or { url }
await sock.sendPTV(jid, './intro.mp4')

// With options
await sock.sendPTV(jid, fs.readFileSync('./intro.mp4'), {
  mimetype: 'video/mp4', // default
  quoted: m              // optional: reply to a message
})
```

Under the hood this is `sock.sendMessage(jid, { video, ptv: true, mimetype })`, so the raw form also works.

Tips:

- Keep clips short. WhatsApp limits video notes to about one minute.
- Use MP4 (H.264 video, AAC audio). Square framing looks best because WhatsApp shows the video as a circle.

---

## 📢 Newsletter / Channel

Channel JIDs end with `@newsletter`. The library includes newsletter-related encoding and socket surfaces so you can:

- Post to channels you administer
- Follow / interact with channels
- Work with reactions and channel metadata where the protocol allows

```js
// Example: send text to a channel JID you can post to
await sock.sendMessage('123456789012345678@newsletter', {
  text: 'Channel update from manaofc-baileys'
})
```

Exact helper method names follow the Baileys-style socket API available on the connected socket instance.

---

## 👥 Groups

Typical group operations available on the socket (Baileys-compatible):

| Action | Typical API |
|---|---|
| Create group | `sock.groupCreate(subject, participants)` |
| Add / remove / promote / demote | `sock.groupParticipantsUpdate(jid, participants, action)` |
| Change subject / description | `sock.groupUpdateSubject` / `groupUpdateDescription` |
| Group settings | `sock.groupSettingUpdate` |
| Invite code | `sock.groupInviteCode` / `groupRevokeInvite` |
| Metadata | `sock.groupMetadata(jid)` |
| Leave | `sock.groupLeave(jid)` |

```js
const group = await sock.groupCreate('My Group', [
  '6281111111111@s.whatsapp.net',
  '6282222222222@s.whatsapp.net'
])
console.log('Group JID:', group.gid || group.id)
```

---

## 📡 Events

Subscribe via `sock.ev.on` or process batches with `sock.ev.process`.

| Area | Events (examples) |
|---|---|
| Connection | `connection.update`, `creds.update` |
| Messages | `messages.upsert`, `messages.update`, `messages.delete`, `messages.reaction` |
| Chats / contacts | `chats.upsert`, `chats.update`, `contacts.upsert`, `presence.update` |
| Groups | `groups.upsert`, `groups.update`, `group-participants.update` |
| Calls | `call` |

```js
sock.ev.process(async (events) => {
  if (events['messages.upsert']) {
    // handle batch
  }
  if (events['connection.update']) {
    // handle connection
  }
})
```

---

## 📞 Call Links & Incoming Calls

These helpers are added to the socket returned by `makeWASocket()`. Existing methods such as `createCallLink`, `rejectCall`, and `sendMessage` are unchanged.

### Call links (voice / video)

Create a WhatsApp call link that anyone with the URL can join:

```js
const voice = await sock.createVoiceCallLink()
console.log(voice.url)   // https://call.whatsapp.com/audio/<token>

const video = await sock.createVideoCallLink()
console.log(video.url)   // https://call.whatsapp.com/video/<token>
```

Both take an optional event object and timeout in milliseconds: `createVideoCallLink(event?, timeoutMs?)`. Each returns `{ token, type, url }`.

The lower-level `sock.createCallLink(type, event, timeoutMs)` still returns only the token.

### Listening to incoming calls

```js
const off = sock.onCall(async (ctx) => {
  console.log(ctx.status, ctx.callerJid, ctx.isVideo ? 'video' : 'voice')

  if (ctx.isIncoming) {
    await ctx.reject()
  }
})

off() // stop listening
```

Each `ctx` contains:

| Field | Meaning |
| --- | --- |
| `callId` | WhatsApp call id |
| `status` | Event status: `offer`, `accept`, `reject`, `timeout`, `terminate`, … |
| `isIncoming` | `true` when the status is `offer` |
| `isVideo` / `isGroup` | Call type |
| `callerJid` | Who called (or the call's chat) |
| `callerPn` | Caller phone-number JID when WhatsApp provides it |
| `date` | When the event arrived |
| `reject()` | Reject this call |

### Auto-reject

```js
// Reject every incoming call and send the caller a message
sock.setAutoReject(true, 'This number does not accept calls.')

// Turn it off
sock.setAutoReject(false)
```

Only incoming `offer` events are rejected. The caller gets the message as a normal chat message.

### Scope

This build does not include outbound call ringing or streaming media into live calls. Use call links and incoming-call handling only with people who expect them.

---

## 🪪 JID Helpers

```js
const {
  jidDecode,
  jidEncode,
  jidNormalizedUser,
  isJidGroup,
  isJidNewsletter,
  isJidStatusBroadcast,
  isLidUser,
  isPnUser,
  areJidsSameUser
} = require('manaofc-baileys')
```

Newer WhatsApp addressing can use LID-style JIDs (`…@lid`) in addition to phone-number JIDs (`…@s.whatsapp.net`). Prefer helpers and the `remoteJidAlt` / `participantAlt` fields when present instead of blindly rewriting suffixes.

---

## 🟢 Presence & Read Receipts

```js
await sock.sendPresenceUpdate('composing', jid) // typing
await sock.sendPresenceUpdate('recording', jid)
await sock.sendPresenceUpdate('paused', jid)
await sock.sendPresenceUpdate('available')
await sock.sendPresenceUpdate('unavailable')

await sock.readMessages([message.key])
```

---

## 🖼️ Profile Picture

```js
const url = await sock.profilePictureUrl(jid, 'image') // or 'preview'
// update / remove via the profile picture update methods exposed on the socket
```

---

## 🖥️ AI-Rich HTML / Embedded Screens (MessageBuilder)

`manaofc-baileys` includes a **minimal MessageBuilder (`MB`)** for sending AI-rich HTML responses in the same format Meta AI uses.  
You can open and run HTML inside WhatsApp itself via AI-rich / embedded screen payloads (in-app WebView).

### Import

```js
const { makeWASocket, MB } = require('manaofc-baileys')
// or ESM-style after bundlers: import { MB, makeWASocket } from 'manaofc-baileys'
```

### Quick example — HTML + tabbed preview

```js
const gameHtml = `
<body style="margin:0;background:transparent;color:#eee;font-family:Arial">
  <canvas id="game" width="560" height="190" style="width:100%;height:auto"></canvas>
  <script>
    const x = document.getElementById('game').getContext('2d')
    x.fillStyle = '#6c5ce7'
    x.fillRect(20, 120, 27, 30)
  </script>
</body>`

const scoreHtml = '<body style="margin:0;color:#eee;font-family:Arial"><h3>Best: 00000</h3></body>'

const rich = new MB.AIRich(sock)
  .addSection(MB.htmlSection('<b>Dino Runner</b> — ketuk untuk main'))

rich.addEmbeddedScreen(MB.embeddedScreen({
  title: 'Preview',
  tabs: [
    MB.embeddedTab({ id: 'tab_0', tabHeader: 'Dino Runner', sections: [MB.htmlSection(gameHtml)] }),
    MB.embeddedTab({ id: 'tab_1', tabHeader: 'Skor', sections: [MB.htmlSection(scoreHtml)] })
  ]
}))

await rich.send(m.chat)
```

### Helpers

| API | Description |
|-----|-------------|
| `new MB.AIRich(sock)` | Fluent builder for AI-rich / bot-forwarded payloads |
| `MB.htmlSection(html, { trustedSources, height })` | Single HTML primitive section |
| `MB.embeddedTab({ id, tabHeader, sections })` | One tab inside an embedded screen |
| `MB.embeddedScreen({ title, tabs, content })` | Embedded screen (tabbed or plain) |
| `MB.markdownSection(text)` | Markdown text section |
| `MB.sendHtmlApp(sock, jid, html, opts)` | One-shot HTML send |
| `MB.sendHtmlEmbedded(sock, jid, opts)` | One-shot HTML + tabs |

`rich.send(jid)` uses `sock.relayMessage` under the hood with `botForwardedMessage` + `richResponseMessage` + base64 `unifiedResponse` (same shape as Meta AI responses).

> **Note:** This is a focused subset (HTML + embedded screens). Richer builder features (buttons, carousels, maps, code highlighters, bot signature, etc.) are not bundled. Low-level protobuf types for AI-rich responses remain available from the core Baileys export.

---

## 🛠️ Useful Exports

A non-exhaustive list of commonly used exports:

| Export | Role |
|---|---|
| `makeWASocket` / `default` | Create the socket |
| `useMultiFileAuthState` | File-based auth state |
| `makeCacheableSignalKeyStore` | In-memory cache around key store |
| `fetchLatestBaileysVersion` | Resolve current WA Web version |
| `DisconnectReason` | Logout / reconnect decisions |
| `pino` | Bundled logger |
| `Boom` / `isBoom` | Error helpers |
| `proto` / `WAProto` | Protocol types |
| `downloadMediaMessage` | Download media from a message |
| `generateWAMessageFromContent` | Low-level message build |
| `getContentType` / `normalizeMessageContent` | Inspect message payloads |
| `jidNormalizedUser`, `isJidGroup`, … | Addressing helpers |

---

## 🐞 Troubleshooting

### Logged out / connection close loop

1. Delete the auth folder (`auth_info_baileys` or your path).
2. Always use `fetchLatestBaileysVersion()`.
3. Prefer a stable `browser` string such as `['Ubuntu', 'Chrome', '22.04.4']`.
4. Try another network if QR/pairing never completes.

### Pairing code must be 8 characters

Custom pairing codes are validated to exactly 8 characters.

### Slow or heavy memory use

- Logger level `'silent'`
- `syncFullHistory: false`
- Avoid unbounded work inside `messages.upsert` without back-pressure
- Use `makeCacheableSignalKeyStore` for busy group bots

### Interactive messages look different or missing

Button / list / native-flow rendering depends on:

- WhatsApp app version
- Account / server rollout flags
- Message shape compatibility

Test on real Android/iOS clients before relying on a format in production.

### Video note shows as a normal video

Send it with `sendPTV` (or `ptv: true`) and an MP4 file. Very long or non-square clips may be rejected or shown differently.

### Call link creation fails with an empty token

WhatsApp returned no link token. Check that the account is logged in and that the socket is open, then try again.

### Session security

Anyone with your auth folder can act as the account. Keep it private and out of git.

---

## ⚠️ Responsible Use

- Do not spam or mass-message people who did not opt in.
- Respect WhatsApp Terms of Service and local law.
- For legitimate high-volume business messaging, prefer the official WhatsApp Business Platform (Cloud API / BSP).

---

## ❤️ Credits

- **WhiskeySockets / Baileys** and the wider Baileys community — core WhatsApp Web protocol work
- **adiwajshing** — original Baileys
- **manaofc** — performance-oriented fork, packaging, and maintenance of this distribution

Modifications and packaging for **manaofc-baileys** are maintained by **manaofc**. Upstream copyright and license notices still apply to derived code.

---

## 📄 License

Distributed under the MIT license as declared in `package.json`, together with any upstream notices required by Baileys and its dependencies.

---

<div align="center">
  <b>💫 manaofc-baileys</b>
  <br>
  <sub>High-performance WhatsApp Web API for builders who need a self-contained Baileys stack.</sub>
</div>


