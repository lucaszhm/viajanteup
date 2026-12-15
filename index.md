---
title: ViajanteUp
---

# ViajanteUp

A free, open-source Windows application that schedules and publishes a
creator's own videos to their own YouTube, TikTok, Facebook and Instagram
accounts. Interface in English and Portuguese.

It runs locally on the user's computer. There is no ViajanteUp server, no
account to create, no database and no analytics. Each person signs in with
their own accounts, and their tokens are stored only on their own computer.

* [Privacy Policy](privacy.md)
* [Terms of Service](terms.md)
* [Source code (MIT)](https://github.com/lucaszhm/viajanteup-app)
* Support: lm_carneiro@hotmail.com

---

### How posting to TikTok works

1. The user connects their own TikTok account through TikTok's official
   Login Kit for Desktop, with PKCE. The token is stored only on that computer.
2. The user picks one of their own videos and writes the caption.
3. Before publishing, the application shows which account will receive the
   video, a preview, and asks the user to choose who can watch it (nothing is
   pre-selected), whether comments, Duet and Stitch are allowed, and whether the
   video promotes a brand. TikTok's consent sentence is shown before the Post
   button.
4. The video is uploaded through TikTok's Content Posting API (Direct Post), and the
   application follows the post status until TikTok has processed it.

### TikTok permissions it asks for

| Scope | Why |
|---|---|
| `user.info.basic` | To show which account is about to receive the post |
| `video.publish` | To send the user's video file and publish it with the caption and settings the user chose |

Nothing else is requested, and no other account is ever touched.

<small>Not affiliated with, endorsed by or sponsored by TikTok, ByteDance, Google, YouTube or Meta.</small>
