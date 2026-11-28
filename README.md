knight-pair-site/
├── index.html
├── server.js
├── package.json
└── auth_info/        (created automatically later)
{
  "name": "knight-pair-site",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.19.2",
    "@whiskeysockets/baileys": "^6.7.9",
    "qrcode": "^1.5.3"
  }
}const express = require('express');
const { default: makeWASocket, useMultiFileAuthState } = require('@whiskeysockets/baileys');

const app = express();
app.use(express.json());
app.use(express.static('public')); // serves index.html

let sock;

app.post('/pair', async (req, res) => {
  const { number } = req.body;
  if (!number) return res.status(400).json({ error: 'Number required' });

  try {
    const { state, saveCreds } = await useMultiFileAuthState('auth_info');
    sock = makeWASocket({ auth: state, printQRInTerminal: false });

    sock.ev.on('creds.update', saveCreds);

    if (!sock.authState.creds.registered) {
      const code = await sock.requestPairingCode(number.replace(/[^0-9]/g, ''));
      return res.json({ pairCode: code });
    } else {
      return res.json({ pairCode: 'Already linked' });
    }
  } catch (err) {
    console.error(err);
    res.status(500).json({ error: 'Failed to generate pair code' });
  }
});

app.listen(3000, () => console.log('Server running on port 3000'));
npm install
npm start
