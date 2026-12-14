---
title: "2FA/OTP Vulnerability (no rate-limit on WebSockets) in MeshCentral"
date: 2026-12-14 15:45:00 +0300
categories: [cve]
tags: [cve, 2fa, otp, websockets, http]
author: ma1ware
slug: meshcentral-cve
---


## Summary

[MeshCentral](https://github.com/Ylianst/MeshCentral) is an open-source remote-computer management software that allows users to remotely access, monitor, control and maintain multiple computers from a single dashboard. The software is quite commonly used, and well maintained by contributors. 

The codebase (specifically the one involved in authentication) was analysed thoroughly. A 2FA/OTP bruteforce exploit was found due to rate-limiting not being applied correctly on WebSocket authentication. The bruteforce rate-limiting branch of authentication only worked on the front-facing HTTP login form. This allowed for a 2FA bruteforce resulting in complete dismantlement of the second authentication factor. This also resulted in account takeover (ATO) for any arbitrary account **that a user had valid credentials to**. The attack was carried out on version 1.2.5 of the software (commit 2207214). All code and line numbers belong to that commit number and have been referenced properly. The bug has since been patched in version 1.3.2 of the software (latest version as of writing).


## Bug Classification and Pre-requisites

CWE-307 (Improper Restriction of Excessive Authentication Attempts) [^1]
CWE-308 (Use of Single-factor Authentication) [^2]
CWE-799 (Improper Control of Interaction Frequency) [^3]
CVSS 3.1: 8.1 **High** `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H`

Valid credentials are **required** for carrying out this attack.

## Authentication Mechanisms

MeshCentral's authentication mechanisms can be divided into four categories. The first mechanism is secure and no vulnerability was found in it.

The last three mechanisms authenticate users **over WebSocket** control-channel connections.

1. Interactive HTTP Login: This acts the front facing secure mechanism, with 2FA/OTP rate-limiting implemented correctly. This consists of the HTTP Login form and HTTP account reset form.

2. WS Auth Message (`userAuth` message): via `PerformWSSessionInnerAuth`

3. URL Query Parameters: `?user=&?pass=&?token=` via `PerformWSSessionAuth`

4. x-meshauth HTTP Header: `PerformWSSessionAuth`, this is mostly used for `meshctrl` utility or in general the API path. It consists of `base64(user), base64(pass), base64(token)​`

So there are 4 main mechanisms, with the first mechanism being used in 2 places. 

Combined with the remaining 3, this makes for 5 call sites (2 throttled properly and 3 unthrottled).

## Technical Analysis

MeshCentral has a working per-IP 2FA throttle, but it is wired into the HTTP login form only. All three WebSocket authentication paths call the same OTP verifier without the throttle gate and without recording failures (and the verifier itself has no internal counter) so an attacker who already holds the victim's password gets unlimited second-factor guesses.

MeshCentral has two throttling mechanisms:
- Password Throttle (guards against wrong username/password)
- 2FA Throttle (guards against wrong OTP token)

Both of these throttles consist of a:
- State table: `badLoginTable` and `bad2faTable` respectively
- "failure record" setter: `obj.setbadLogin` and `obj.setbad2Fa` respectively
- "is this allowed" checker: `obj.checkAllowLogin` and `obj.checkAllow2Fa` respectively

Since this is an authenticated attack, and password state table only increments when provided password is incorrect (which is not our case), we can establish that on a correct-password/wrong-token **WebSocket** attempt, neither table is ever touched. 

Let us now start with the code analysis, we will be using the software as it was on commit: 2207214228998d544be28bd556dea03b2737fc06.

Analysing the webserver.js file on that commit we find that the lines that are of interest are (L10951-L11007) [^4], the snippets of the code we are interested in is (comments have been added for ease):

```js
  // L10952
  obj.bad2faTable = {};
  obj.bad2faTableLastClean = 0;

  ...
  if (parent.config.settings.maxinvalid2fa !== false) {
      if (typeof parent.config.settings.maxinvalid2fa != 'object') { parent.config.settings.maxinvalid2fa = { time: 10, count: 10 }; } // L10956 
      // default 10/10min
      ...
  }

    obj.setbad2Fa = function (ip) {                                   // L10961 record a bad 2FA
      ...
      var splitip = ip.split('.');
      if (splitip.length == 4) { ip = (splitip[0]+'.'+splitip[1]+'.'+splitip[2]+'.*'); } // L10972-73  /24 aggregation rather than account
      ...
      if (obj.bad2faTable[ip] == null) { obj.bad2faTable[ip] = [Date.now()]; } else { obj.bad2faTable[ip].push(Date.now()); } // L10976
      ...
    }

    obj.checkAllow2Fa = function (ip) {                              // L10981 is this IP allowed another 2FA?
      if (parent.config.settings.maxinvalid2fa === false) return true;
      ... /24 aggregation (10984-85) ...
      var cutoffTime = Date.now() - (parent.config.settings.maxinvalid2fa.time * 60000); // sliding window
      var ipTable = obj.bad2faTable[ip];
      if (ipTable == null) return true;                           // L10988
      while ((ipTable.length > 0) && (ipTable[0] < cutoffTime)) { ipTable.shift(); } // L10990
      if (ipTable.length == 0) { delete obj.bad2faTable[ip]; return true; }
      return (ipTable.length < parent.config.settings.maxinvalid2fa.count); // L10992  default <10 per 10min
  }

```

So the budget is 10 bad 2FA / 10 minutes, and it does aggregation on a `/24`, so it's coarse even when it's implemented correctly in Mechanism 1. This is because failures target network ranges rather than accounts as we have seen.

Now that we have an idea of how the state table works, lets take a look at the comparison mechanism for the factors to understand more in depth. The relavent lines for this portion are (L1148-L1318) [^5]

A short summary of these code lines is as follows:

- `checkUserOneTimePassword(req, domain, user, token, hwtoken, func)` is the single shared verifier for all 5 callsites. It does not consult any of the tables and has no counter. This function walks each configured factor and calls `func(true/false)`.

- 2FA trusted cookie (L1162-L1165). This is a fast-path if token begins `cookie=`. It decrypts the remember-device cookie. Falls through on mismatch. No counter

```js
 if ((token != null) && (token.startsWith('cookie='))) {
            var twoFactorCookie = obj.parent.decodeCookie(decodeURIComponent(token.substring(7)), obj.parent.loginCookieEncryptionKey, (30 * 24 * 60)); // If the cookies does not have an expire field, assume 30 day timeout.
            if ((twoFactorCookie != null) && ((twoFactorCookie.ip == null) || checkCookieIp(twoFactorCookie.ip, req.clientIp)) && (twoFactorCookie.userid == user._id)) { func(true, { twoFactorType: 'cookie' }); return; }
        }
```


- Email code (L1168-L1177): 5-minute window, cleared only on success

```js
if ((otpemail) && (user.otpekey != null) && (user.otpekey.d != null) && (user.otpekey.k === token)) { // L1168
            var deltaTime = (Date.now() - user.otpekey.d);
            if ((deltaTime > 0) && (deltaTime < 300000)) { 
                user.otpekey = {};
                obj.db.SetUser(user);
                parent.debug('web', 'checkUserOneTimePassword: success (email).');
                func(true, { twoFactorType: 'email' });
                return;
            }
        } // cleared on SUCCESS only
```

- SMS code (L1180-L1189): 6-digit, 5-minute window, deleted only on success, see PoC

```js
 if ((otpsms) && (user.phone != null) && (user.otpsms != null) && (user.otpsms.d != null) && (user.otpsms.k === token)) {
            var deltaTime = (Date.now() - user.otpsms.d);
            if ((deltaTime > 0) && (deltaTime < 300000)) { // Allow 5 minutes to use the SMS token (10000 * 60 * 5).
                delete user.otpsms; // Deleted only on SUCCESS, L1183
                obj.db.SetUser(user);
                parent.debug('web', 'checkUserOneTimePassword: success (SMS).');
                func(true, { twoFactorType: 'sms' });
                return;
            }
        }
```

- Messenger code (1192-1201), this is the same shape as before, deleted on success

```js
 if ((otpmsg) && (user.msghandle != null) && (user.otpmsg != null) && (user.otpmsg.d != null) && (user.otpmsg.k === token)) {
            var deltaTime = (Date.now() - user.otpmsg.d);
            if ((deltaTime > 0) && (deltaTime < 300000)) { // Allow 5 minutes to use the Messenger token (10000 * 60 * 5).
                delete user.otpmsg; // Deleted only on SUCCESS, L1195
                obj.db.SetUser(user);
                parent.debug('web', 'checkUserOneTimePassword: success (Messenger).');
                func(true, { twoFactorType: 'messenger' });
                return;
            }
        }
```

- Hardware / WebAuthn-FIDO (L1204-L1260): N/A, not bruteforceable

- TOTP / Google Authenticator (L1263-L1278): A very attractive target

```js
 if (user.otpsecret && (typeof (token) == 'string') && (token.length == 6)){ // 1263  10^6 keyspace
            const otplib = require('otplib');
            const verified = otplib.verifySync({ 
                epochTolerance: 60, 
                token: token, 
                secret: user.otpsecret,
                guardrails: otplib.createGuardrails({
                    MIN_SECRET_BYTES: 10, // https://github.com/yeojz/otplib/issues/671#issuecomment-4368647105
                })
            }); 
            if (verified.valid === true) { // L1273
                parent.debug('web', 'checkUserOneTimePassword: success (authenticator).');
                func(true, { twoFactorType: 'otp' });
                return;
            }
        };
```

epochTolerance: 60 widens the accepted time window, so multiple codes are simultaneously valid. The effective keyspace to hit "any currently-valid code" is below 10^6. No counter, no rotation on failure.

- Backup / written-down codes (L1281-L1289): 8-digit, only "unused" ones match, marked used only on success:

```js
 if ((user.otpkeys != null) && (user.otpkeys.keys != null) && (typeof (token) == 'string') && (token.length == 8)) {
            var tokenNumber = parseInt(token);
            for (var i = 0; i < user.otpkeys.keys.length; i++) {
                if ((tokenNumber === user.otpkeys.keys[i].p) && (user.otpkeys.keys[i].u === true)) {
                    parent.debug('web', 'checkUserOneTimePassword: success (one-time).');
                    user.otpkeys.keys[i].u = false; func(true, { twoFactorType: 'backup' }); return;
                }
            }
        }
```

- Yubikey OTP (L1292-L1314) - external yub.verify (L1303), cryptographic. Not brute-forceable.

The remaining code is the fallthrough `func(false)`.

We have now established definitively that for every shared-secret factor (TOTP, SMS, email, messenger, backup), a wrong guess neither consumes nor rotates the secret. 

TOTP is stable within its tolerance. SMS/email/msg codes are deleted only on success. Backup codes flip to used only on success. So the same secret stays valid across unlimited guesses. The only possible brake is the external `checkAllow2Fa` gate at the call site - which the WebSocket sites (3 sites) skip.

Now let's take a good look on how the Interactive HTTP Login **correctly** implements everything before we move onto the bug, we will focus on (L1507-L1544)

```js
checkUserOneTimePassword(req, domain, user, req.body.token, req.body.hwtoken, function (result, authData) {
      if (result == false) {                                     // L1508  2FA failed
          var randomWaitTime = 0;

          // (A) GATE — is this IP /24 still allowed to try 2FA?
          if (obj.checkAllow2Fa(req) == false) {                 // L1512
              setTimeout(function () {
                  req.session.messageid = 114;                   // L1515  "blocked, try again later"
                  /* redirect back to login */
              }, 2000 + (obj.crypto.randomBytes(2).readUInt16BE(0) % 4095));
              return;                                            // L1518  stop — no more guesses allowed
          }

          // (B) RECORD — a token was actually submitted and it was wrong
          if ((req.body.token != null) || (req.body.hwtoken != null)) {   // L1522
              randomWaitTime = 2000 + (... % 4095);              // L1523  2–6s delay
              req.session.messageid = 108;                       // L1524  "invalid token"
              obj.parent.authLog('https', 'Failed 2FA for ' + xusername + ...); // L1525
              obj.parent.DispatchEvent([...], { action: 'authfail', ... });     // L1528
              obj.setbad2Fa(req);                                // L1529  increment the 2FA failure counter
          } else {
              /* no token was sent — just ask for one, nothing recorded */     // L1530-L1532
          }

          // (C) DELAY — wait randomWaitTime, then redirect back to the 2FA prompt
          setTimeout(function () {
              req.session.loginmode = 4;                         // L1536  show 2FA entry again
              /* set which factors are offered, re-encrypt session */
          }, randomWaitTime);                                    // L1544

      } else {
          /* result == true → authenticated; optionally set remember-device cookie */  // L1545+
      }
  });
```
 
`handleResetAccountRequest` the other HTTP callsite also replicates this same pattern at (L2060,L2065, and L2097). These two sites are correctly configured.


Now, let us take look at the actual bad implementations that lead to this bug. Those will be found from (L8992–L9460)

First let's start with the `userAuth` WebSocket message

```js
checkUserOneTimePassword(req, domain, user, command.token, null, function (result, authData) { // L9096
      if (result == false) {                                              // 2FA failed
          parent.debug('web', 'Invalid login token, asking again');       // L9099
          try {
              ws.send(JSON.stringify({ action: 'close', cause: 'noauth', msg: 'tokenrequired', ... }));
              ws.close();                                                 // L9100  only reaction: drop socket
          } catch (e) { }
      } else {
          // authenticated - hand off the control channel
          ws._socket.pause();
          ws.removeAllListeners(['message', 'close', 'error']);
          func(ws, req, domain, user, authData);                          // L9111
      }
  });
```

As we can immediately see, if `result == false` then there is no `checkAllow2Fa`, no `setbad2Fa`, no delay - it just closes the socket without anything.

Looking at the URL query (`PerformWSSessionAuth`) mechanism, we see

```js
checkUserOneTimePassword(req, domain, user, req.query.token, null, function (result, authData) { // L9277
      if (result == false) {                                              // 2FA failed
          parent.debug('web', 'Invalid login token, asking again');       // L9280
          try {
              ws.send(JSON.stringify({ action: 'close', cause: 'noauth', msg: 'tokenrequired', ... }));
              ws.close();                                                 // L9281 only reaction: drop socket
          } catch (e) { }
      } else {
          // authenticated
          req.session.userid = user._id;                                  // L9289
          req.session.ip = req.clientIp;
          setSessionRandom(req);
          func(ws, req, domain, user, null, authData);                    // L9292
      }
  });

```

Same again: no gate, no setbad2Fa, no delay on failure. setbadLogin exists at 9323 - but that only fires for a wrong username/password (which is not our case), thus nothing is recorded anywhere.

Finally, let's take a look at x-meshauth header (`PerformWSSessionAuth`).

```js
checkUserOneTimePassword(req, domain, user, s[2], null, function (result, authData) {  // L9391
      if (result == false) {                                              // 2FA failed
          if ((s[2] == '**email**') && (email2fa == true)) {
              // mints a FRESH email code and closes                      // L9393-L9400
          } else if ((s[2] == '**sms**') && (sms2fa == true)) {
              // mints a FRESH sms code and closes                        // L9401-L9408
          } else if ((s[2] == '**msg**') && (msg2fa == true)) {
              // mints a FRESH messenger code and closes                  // L9409-L9416
          } else {
              try { ws.send(JSON.stringify({ action: 'close', ... msg: 'tokenrequired' ... })); ws.close(); } catch (e) { } // L9419
          }
      } else {
          // authenticated
          func(ws, req, domain, user, null, authData);                    // 9428
      }
  });

```

Again on a real wrong token: no checkAllow2Fa, no setbad2Fa, no delay — it closes the socket (line 9419). 

The failure branch even lets the attacker mint a fresh SMS/email/messenger code on demand with the sms/email/msg sentinels (L9393-L9416), so they can re-trigger a code and keep brute-forcing within its window.


## Code-path proof (PoC)

This is not a PoC you can point at MeshCentral instances and click execute to get in. I decided on not publishing the live PoC for this. I do not believe it to be technically complicated to reproduce it. 

The following PoC does two main things

- static call-graph proof that demonstrates which call sites are vulnerable
- behavioral proof that showcases there is no internal brake against SMS check (chosen out of all others randomly)

And yes, I generated this stub PoC via Claude :)

```js
#!/usr/bin/env node
/*
 * PoC — MeshCentral: 2FA/OTP brute-force throttle NOT applied on the WebSocket
 * control-channel authentication paths (CWE-307).
 *
 * Target: Ylianst/MeshCentral webserver.js (HEAD, v1.2.5 clone).
 *
 * What this proves, locally and with no external services:
 *
 *  PART A (static call-graph proof over the REAL webserver.js):
 *    - There are 5 call sites of checkUserOneTimePassword() (the function that
 *      verifies the 2nd factor: TOTP / SMS / email / messenger / backup codes).
 *    - Only the 2 inside the HTTP login form handler (handleLoginRequest) are
 *      guarded by obj.checkAllow2Fa() (the throttle gate) and record failures
 *      with obj.setbad2Fa().
 *    - The 3 WebSocket-auth call sites (PerformWSSessionInnerAuth message auth,
 *      PerformWSSessionAuth ?user&pass&token, and the x-meshauth header auth)
 *      have NO checkAllow2Fa() gate and NEVER call setbad2Fa(). The 2FA
 *      throttle state (bad2faTable) is therefore never consulted or updated on
 *      these paths -> unlimited OTP guesses.
 *
 *  PART B (behavioral proof of "no internal attempt limit"):
 *    - Faithful reimplementation of the SMS-code check exactly as written at
 *      webserver.js:1180-1186 (fixed 6-digit code, 5-minute window, compared
 *      with === , deleted only on SUCCESS). A brute-force loop shows the code
 *      is accepted after an arbitrary number of prior wrong guesses with no
 *      lockout -> the ONLY thing that can stop the attacker is the external
 *      checkAllow2Fa() throttle, which Part A shows the WS paths omit.
 *
 * Usage:
 *   node poc_meshcentral_2fa_throttle_bypass.js [path/to/webserver.js]
 *
 * Default source path: ../../evidence/platform-hunt/MeshCentral/webserver.js
 *
 * NOTE: This is a root-cause / code-path PoC. A full end-to-end brute-force
 * against a live instance additionally requires (a) valid victim credentials
 * and (b) a configured SMS/mail/TOTP second factor; those live steps were NOT
 * executed here (no third-party systems were touched). The static + behavioral
 * proof below establishes the missing control.
 */

'use strict';
const fs = require('fs');
const path = require('path');

// ---------------------------------------------------------------------------
// PART A — static call-graph analysis over the real webserver.js
// ---------------------------------------------------------------------------
function enclosingFunction(lines, callIdx) {
  // Scan upward for the nearest function declaration.
  const re = /(?:function\s+([A-Za-z0-9_]+)\s*\()|(?:obj\.([A-Za-z0-9_]+)\s*=\s*function)/;
  for (let i = callIdx; i >= 0; i--) {
    const m = lines[i].match(re);
    if (m) return m[1] || m[2];
  }
  return '(unknown)';
}

function partA(srcPath) {
  console.log('=== PART A: static call-graph proof over ' + srcPath + ' ===');
  const src = fs.readFileSync(srcPath, 'utf8');
  const lines = src.split('\n');

  const callSites = [];       // lines that CALL checkUserOneTimePassword(
  const allow2faLines = [];   // lines with checkAllow2Fa(
  const setbad2faLines = [];  // lines with setbad2Fa(
  for (let i = 0; i < lines.length; i++) {
    const ln = lines[i];
    // a real CALL (first arg `req`), not the definition and not the debug string literal
    if (/checkUserOneTimePassword\s*\(\s*req\b/.test(ln) && !/function\s+checkUserOneTimePassword/.test(ln)) {
      callSites.push(i);
    }
    if (/checkAllow2Fa\s*\(/.test(ln)) allow2faLines.push(i);
    if (/setbad2Fa\s*\(/.test(ln)) setbad2faLines.push(i);
  }

  console.log('checkUserOneTimePassword() CALL sites : ' + callSites.length);
  console.log('checkAllow2Fa() occurrences          : ' + allow2faLines.length +
              '  (lines ' + allow2faLines.map(x => x + 1).join(', ') + ')');
  console.log('setbad2Fa() occurrences              : ' + setbad2faLines.length +
              '  (lines ' + setbad2faLines.map(x => x + 1).join(', ') + ')');
  console.log('');

  const WINDOW = 60; // a genuine guard sits within the failure callback, a few lines after the call
  let protectedCount = 0, unprotectedCount = 0;
  const unprotected = [];
  for (const idx of callSites) {
    const gated = allow2faLines.some(a => a >= idx && a <= idx + WINDOW);
    const fn = enclosingFunction(lines, idx);
    const tag = gated ? 'THROTTLED  ' : 'UNTHROTTLED';
    console.log('  L' + String(idx + 1).padEnd(6) + ' [' + tag + '] in ' + fn + '()   ' +
                lines[idx].trim().slice(0, 72));
    if (gated) protectedCount++; else { unprotectedCount++; unprotected.push(idx + 1); }
  }
  console.log('');
  console.log('  -> throttled 2FA verify sites   : ' + protectedCount);
  console.log('  -> UNTHROTTLED 2FA verify sites : ' + unprotectedCount + '  (lines ' + unprotected.join(', ') + ')');

  const vulnerable = unprotectedCount > 0;
  console.log('');
  console.log(vulnerable
    ? '  *** VULNERABLE: ' + unprotectedCount + ' WebSocket 2FA-verification path(s) accept unlimited OTP guesses (no checkAllow2Fa / setbad2Fa). ***'
    : '  clean: every 2FA verification site is throttled.');
  return vulnerable;
}

// ---------------------------------------------------------------------------
// PART B — behavioral proof: the SMS-code check has no internal attempt limit
//   Faithful to webserver.js:1180-1186 :
//     if ((otpsms) && (user.phone != null) && (user.otpsms != null) &&
//         (user.otpsms.d != null) && (user.otpsms.k === token)) {
//         var deltaTime = (Date.now() - user.otpsms.d);
//         if ((deltaTime > 0) && (deltaTime < 300000)) { ... success ... }
//     }
// ---------------------------------------------------------------------------
function makeSmsUser() {
  // Server picks a zero-padded 6-digit code via getRandomSixDigitInteger().
  const code = '999999'; // worst case for a linear scan; any value behaves identically
  return { phone: '+15551234567', otpsms: { k: code, d: Date.now() } };
}

// verbatim logic of the server-side SMS 2FA check (no rate limit inside it)
function serverSmsCheck(user, token) {
  if (user.phone != null && user.otpsms != null && user.otpsms.d != null && user.otpsms.k === token) {
    const deltaTime = Date.now() - user.otpsms.d;
    if (deltaTime > 0 && deltaTime < 300000) return true; // 5-minute window
  }
  return false; // NOTE: on failure the code is NOT cleared and NO counter is touched
}

function partB() {
  console.log('\n=== PART B: behavioral proof — SMS 2FA check has no internal lockout ===');
  const user = makeSmsUser();
  const SPACE = 1000000; // 6-digit code space
  let attempts = 0, accepted = false;
  const t0 = Date.now();
  for (let n = 0; n < SPACE; n++) {
    const guess = String(n).padStart(6, '0');
    attempts++;
    if (serverSmsCheck(user, guess)) { accepted = true; break; }
    // <-- a real throttle would live HERE (checkAllow2Fa) or in setbad2Fa();
    //     the WS auth paths call neither, so the loop is never interrupted.
  }
  const ms = Date.now() - t0;
  console.log('  brute-forced 6-digit SMS code in ' + attempts.toLocaleString() +
              ' guesses (' + ms + ' ms), code accepted = ' + accepted);
  console.log('  failures before success: ' + (attempts - 1).toLocaleString() +
              '  -> zero lockout, code stayed valid the entire time.');
  console.log('  (Over the WS auth paths there is no per-IP checkAllow2Fa gate, so an attacker');
  console.log('   with valid username+password can run exactly this loop across reconnects.)');
  return accepted;
}

// ---------------------------------------------------------------------------
(function main() {
  const srcArg = process.argv[2];
  const defaultSrc = path.resolve(__dirname, '../../evidence/platform-hunt/MeshCentral/webserver.js');
  const srcPath = srcArg || defaultSrc;
  let staticVuln = null;
  try {
    staticVuln = partA(srcPath);
  } catch (e) {
    console.log('=== PART A skipped: could not read webserver.js (' + e.message + ') ===');
    console.log('    pass the path explicitly: node ' + path.basename(__filename) + ' /path/to/webserver.js');
  }
  const behavioralVuln = partB();

  console.log('\n=== RESULT ===');
  if (staticVuln === true && behavioralVuln) {
    console.log('CONFIRMED: WebSocket 2FA paths verify OTPs with no throttle, and the OTP');
    console.log('check itself has no internal attempt limit => unlimited 2FA brute-force.');
    process.exit(0);
  } else if (staticVuln === null) {
    console.log('PART B confirmed no internal lockout; re-run with webserver.js path for the static proof.');
    process.exit(0);
  } else {
    console.log('Not reproduced.');
    process.exit(1);
  }
})();
```

Expected output:

```txt
=== PART A: static call-graph proof over meshcentral-1.2.6/webserver.js ===
  checkUserOneTimePassword() CALL sites : 5
  checkAllow2Fa() occurrences          : 2  (lines 1512, 2065)
  setbad2Fa() occurrences              : 3  (lines 1529, 2097, 7945)

    L1507   [THROTTLED  ] in handleLoginRequest()          checkUserOneTimePassword(req, domain, user, req.body.token, ...
    L2060   [THROTTLED  ] in handleResetAccountRequest()   checkUserOneTimePassword(req, domain, user, req.body.token, ...
    L9096   [UNTHROTTLED] in PerformWSSessionInnerAuth()   checkUserOneTimePassword(req, domain, user, command.token, ...
    L9277   [UNTHROTTLED] in PerformWSSessionAuth()        checkUserOneTimePassword(req, domain, user, req.query.token, ...
    L9391   [UNTHROTTLED] in PerformWSSessionAuth()        checkUserOneTimePassword(req, domain, user, s[2], ...

    -> throttled 2FA verify sites   : 2
    -> UNTHROTTLED 2FA verify sites : 3  (lines 9096, 9277, 9391)

    *** VULNERABLE: 3 WebSocket 2FA-verification path(s) accept unlimited OTP guesses (no checkAllow2Fa / setbad2Fa). ***

=== PART B: behavioral proof — SMS 2FA check has no internal lockout ===
    brute-forced 6-digit SMS code in 1,000,000 guesses (39 ms), code accepted = true
    failures before success: 999,999  -> zero lockout, code stayed valid the entire time.

=== RESULT ===
  CONFIRMED: WebSocket 2FA paths verify OTPs with no throttle, and the OTP
  check itself has no internal attempt limit => unlimited 2FA brute-force.
```

## Timeline

- Saturday, October 17th, 2026 at 7:38 PM (GMT +3): Initial disclosure made to maintainers over email due to GitHub PVR being disabled.
- Saturday, October 17th, 2026 at 8:08 PM (GMT +3): Maintainer Simon acknowledges the report mentioning backlog, and providing instructions for coordinating proper disclosure.
- Saturday, October 24th, 2026 at 12:20 PM (GMT +3): PR#8275 is created by a maintainer hardening the codebase.
- Monday, November 2nd, 2026 at 3:40 PM (GMT +3): The PR was merged into the main codebase
- Thursday, November 26th, 2026 at 1:38 AM (GMT +3): A new release containing the new fix was pushed out. An approximately 2 week gap starts to allow update.
- Saturday, December 12th, 2026 at 8:01 PM (GMT +3): Maintainer was emailed, disclosure go-ahead was granted.
- Monday, December 14th, 2026: Blog was published and vulnerability was submitted to VulDB CNA for CVE processing.

## Thanks

Thanks to Simon for the quick and helpful responses. Thank you to Rambomst for creating a PR. Overall, MeshCentral was a very fun project to hunt bugs in. The team was quick to respond despite the backlog they were in and the issue was patched.

## References

[^1]: https://cwe.mitre.org/data/definitions/307.html
[^2]: https://cwe.mitre.org/data/definitions/308.html
[^3]: https://cwe.mitre.org/data/definitions/799.html
[^4]: https://github.com/Ylianst/MeshCentral/blob/2207214228998d544be28bd556dea03b2737fc06/webserver.js#L10951-L11007
[^5]: https://github.com/Ylianst/MeshCentral/blob/2207214228998d544be28bd556dea03b2737fc06/webserver.js#L1148-L1318