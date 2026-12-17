---
title: "QMS Tidal Setup Guide: Authorize in Five Steps, up to 24/192 FLAC"
summary: "v7.3.2 adds Tidal lossless streaming. This guide walks through enabling the Tidal module in QMS, generating the authorization link, and completing PKCE sign-in — up to 24-bit/192kHz FLAC, with the actual stream format shown in the UI."
category: "qms"
categoryName: "七木数播 QMS"
date: "2026-12-17"
readTime: "3 min read"
views: 1
likes: 0
tags: ["QMS Audio OS", "Tidal", "Tutorial"]
bannerGradient: "linear-gradient(135deg, #0a1726 0%, #162f4e 50%, #07101b 100%)"
---

# QMS Tidal Setup Guide: Authorize in Five Steps, up to 24/192 FLAC

---

Applies to v7.3.2 and later. You need your own Tidal subscription; QMS handles playback, up to 24-bit/192kHz FLAC where the track and subscription provide it. The UI always shows the actual stream format being played.

## Step 1: Enable the Tidal module

Open the QMS web console, go to the pure/audiophile mode panel, find "Tidal Hi-Res" at the bottom of the module list, and switch it on.

![Enable the Tidal module](/images/tidal-1-module.jpg)

A "Tidal Hi-Res" entry appears in the left sidebar.

![Tidal entry in the sidebar](/images/tidal-2-sidebar.jpg)

Leave the other modules as they are.

## Step 2: Open the Tidal page

Click "Tidal Hi-Res" in the sidebar. Three settings at the top:

1. **HTTP/HTTPS proxy**: leave empty if your router already routes traffic correctly. If you run a proxy app on a PC or NAS on your LAN, enter its address (e.g. `http://192.168.6.2:7890`) and save.
2. **Quality**: HI_RES_LOSSLESS (up to 24/192 FLAC) by default. Without a Max subscription it falls back honestly to what your account can play.
3. **Custom Client ID**: leave the default. It exists so the ID can be hot-swapped if a community credential is ever revoked.

![Tidal settings page](/images/tidal-3-settings.jpg)

## Step 3: Generate the authorization link and sign in

Click the blue "1. Generate PKCE authorization link" button. A yellow authorization link appears below. Open it in your browser and sign in to Tidal.

![Generate the authorization link](/images/tidal-4-link.jpg)

## Step 4: Copy the full redirect URL

After sign-in, the browser redirects to a `https://tidal.com/android/login/auth?code=...` address showing "Page not found". That is expected — ignore the page.

![Page not found after redirect is normal](/images/tidal-6-redirect.jpg)

Copy the complete URL from the address bar, every character.

## Step 5: Paste it back to finish

Return to the Tidal page in QMS, paste the URL into the input box, and click the green "2. Complete authorization" button (on mobile the button reads "Complete authorization" without the number).

![Paste the URL to finish](/images/tidal-5-paste.jpg)

Once authorized, your Tidal Mix, favorites and playlists sync, and search works for tracks, albums and playlists.

## Troubleshooting

- **"Page not found" after redirect**: normal. The code in the address bar is what matters.
- **Authorization fails**: usually an incomplete URL or an expired link. Generate a fresh link and repeat, copying the full address.
- **Not getting 24/192**: depends on your subscription tier and whether the track has a Hi-Res version. The UI shows the actual stream format.
- **Cannot connect**: check that your network can reach Tidal; if you use a LAN proxy app, enter its address in QMS and save.

New to QMS? There is a free 3-day trial — see the [English page](/en/) for download and pricing.
