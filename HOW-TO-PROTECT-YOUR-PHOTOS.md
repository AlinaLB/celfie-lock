# How to Protect Your Photos (the way we did it)

A step-by-step guide, in plain language. Tested on Facebook,
Instagram, TikTok, X and Snapchat. Facebook, Instagram and
TikTok on 15 Nov 2026; X on 29 Nov 2026; Snapchat on 7 Dec 2026.
The short version: hide your name and link inside the photo in a way that
survives the platform squashing it, add a visible watermark, keep a record,
and prove it by downloading the photo back and reading the hidden message.

## What you need
- A computer with Python 3
- The Celfie Lock code: https://github.com/AlinaLB/celfie-lock
- Licence: Celfie Lock is free for individual use. It is an
  individual licence — not for commercial use.
- The two helper scripts we built: `tag_all_positions.py` and
  `robust_watermark.py` (both live with the Celfie Lock code)
- Your photo, and the message + link you want hidden inside it.
  Ours was: message `Celfie Smart LLC`, link `https://www.alinalara.com`

## Step 1 — Get the code
1. Download or clone the Celfie Lock repo from GitHub.
2. Install what it needs: Pillow, cryptography, numpy
   (best in a Python virtual environment, so it doesn't clash with
   anything else on your computer).

## Step 2 — Add the tough hidden mark FIRST
This is the important order. Do this step before Step 3.
1. Run the DCT watermark tool on your original photo.
   It hides your message by nudging mid-frequency DCT coefficients
   in each 8x8 block of the image, with a strength of 30.
2. Check it reads back exactly: it should return your message
   and link, word for word.

Why first? The DCT mark lives in the frequency domain, the same
maths JPEG uses, so JPEG compression tends to leave it alone.
The Celfie mark (Step 3) lives in the tiniest pixel changes,
and JPEG throws those away.

## Step 3 — Add the Celfie tag and visible watermark
1. Run the Celfie Lock tagger on the photo from Step 2.
   It hides the same message and link in the pixels, and stamps
   a small visible watermark — `Celfie Smart LLC` — in all
   5 positions: top-left, top-right, bottom-left, bottom-right, centre.
   (Celfie Lock only does one position per call, so the helper
   script repeats it in all 5.)
2. Check it reads back too: the Celfie decoder should return
   your message and the link.

Now the file carries both layers: the tough DCT mark and the
Celfie mark, plus the watermark you can see.

## Step 4 — Strip the metadata
Re-save the finished photo with pixels only — no EXIF, no location,
no camera info, no text. Then check: the file should have no
metadata at all, and both hidden messages should still read back.
(Stripping metadata does not touch the hidden marks, because
they live in the pixels, not in the metadata.)

## Step 5 — Put it on Facebook
1. Use a computer browser (desktop Facebook), not the phone app.
2. Open your post, choose Edit Post.
3. Remove the old photo, then use "Add more" to upload the new
   tagged photo. Don't use the "Choose File" box from the
   Create reel panel — that's the wrong panel.
4. Save. Reload the post and check: caption, date, privacy and
   likes should be exactly as before, with the new photo in place.

## Step 6 — Prove it sticks
This is the step most people skip, and it's the one that matters.
1. Download the photo back from Facebook, as it appears there now.
2. Try to read both hidden messages from that downloaded copy.
   - The Celfie message will probably be gone — Facebook's
     compression wipes it out. That's normal, and expected.
   - The DCT message should read back exactly, with no errors.
     On our test (3 photos, 15 Nov 2026) it did, on all 3.
3. Check the visible watermark is still there on the Facebook copy.

If the DCT message reads back, the tagging survived Facebook.
If it doesn't, the photo was probably shrunk or cropped on upload
(see "What breaks it" below).

## Step 7 — Keep a record
For every photo, write down in a JSON file:
- the original post link and date
- the photo's ID, size, and what it shows
- the file names of the original and the tagged copy
- the hidden message and link
- whether the decode worked, and whether it was swapped in
That record is your proof the photo is yours.

## Step 8 — If you find a copy somewhere else
1. Download that copy.
2. Run the DCT reader on it. If it returns your message and link,
   that copy came from your photo.
3. Your record (Step 7), your original post (which is older), and
   the visible watermark are your evidence.
Note: the hidden link does not phone home, and the JSON file does
not search the internet. Nothing alerts you automatically — you
have to find the copy first (for example with a reverse image
search), then check it.

## What breaks it
- Resizing / shrinking the photo: the DCT mark is tied to 8x8
  blocks, and shrinking shifts them. A photo uploaded at 4000px
  that Facebook shrinks to 2048px, or Instagram shrinks to 1080px,
  can lose the hidden mark. Upload at the platform's size, or
  shrink it yourself first, then tag it.
- Cropping, screenshots, heavy filters: can all damage or
  destroy the hidden mark. The visible watermark usually survives.
- The Celfie (LSB) mark alone does NOT survive Facebook, TikTok,
  X or Snapchat — it is destroyed by JPEG compression. That's why
  the DCT layer exists. Instagram is the exception: on our test
  it handed the photo back as a PNG, so both marks survived.

## Instagram — tested, 15 Nov 2026
Yes, it works — and on our test it worked even better than
Facebook. Follow Steps 1–4 first, with one extra rule:
resize your photo yourself to exactly 1080 pixels wide
BEFORE you tag it (1080x1080 square, or 1080x1350 portrait).
Instagram shrinks anything wider than 1080 down to 1080, and
shrinking breaks the hidden mark. If you resize first,
Instagram has nothing left to shrink.

Then:
1. Post it as a NEW post. Instagram does not let you swap
   the photo in a post that already exists — editing a post
   only changes the caption. So a tagged photo can only go
   up as a new post, or by deleting the old post and reposting
   (which loses the likes, comments and original date).
2. To test it first, post it temporarily: put it up,
   download it back as Instagram serves it, read the hidden
   messages (Step 6), then take it down straight away.
3. On our test (a sunset photo, 15 Nov 2026), Instagram
   handed the photo back at 1080x1080 as a PNG — and BOTH
   hidden messages survived: the Celfie message AND the
   DCT message, both reading perfectly, with no errors.
   The visible watermark was there in all 5 places, and
   there was no location or camera data on the copy.
4. Taking it down: archive it right away to hide it from
   everyone (it stays visible only to you, in Archive).
   To delete it for good, do it in the Instagram app:
   Archive > Delete. A tool or connection cannot delete
   an Instagram post for you.

One warning: our test photo was a PNG and came back as a
PNG. A JPEG upload may be squashed to JPEG instead, which
would wipe out the Celfie message (the DCT message should
still survive). The DCT layer is the safe bet either way.

## TikTok — tested, 15 Nov 2026
Yes, it works for a photo post. Follow Steps 1–4 first,
using the same 1080x1080 size. There is no direct "link
TikTok and post" button, so this one goes through the
web browser:

1. Open tiktok.com in a computer browser and sign in
   YOURSELF. The easiest way is the QR code: choose
   "Use QR code" and scan it with the TikTok app on your
   phone, then approve whatever it asks on your phone.
   Never type your password into a chat, and never give
   it to an app or agent — sign in yourself, the way you
   would on your own computer.
2. In TikTok Studio, create a PHOTO post (not a video)
   with your tagged photo. Add a caption, set who can
   see it, and post it.
3. To test it first, post it temporarily: put it up,
   download it back as TikTok serves it, read the hidden
   messages (Step 6), then delete it straight away from
   TikTok Studio (Delete > confirm).
4. On our test (the same sunset photo, 15 Nov 2026),
   TikTok handed the photo back at 1080x1080 as a JPEG.
   The DCT message read back perfectly, with no errors.
   The Celfie message was gone — TikTok's JPEG squashing
   wiped it out, same as Facebook. The visible watermark
   was there in all 5 places, and there was no location
   or camera data on the copy.
5. After deleting, check your profile grid to make sure
   the test photo is gone. Note: TikTok keeps deleted
   posts restorable for 30 days in Activity center >
   Recently deleted, so it is hidden from everyone but
   not permanently erased until then.

Expect TikTok to be the fiddliest of the three: it may
show you a puzzle (a slider CAPTCHA) before it lets you
in, and the direct link to a new post may not load in a
browser — going to it from your profile grid works.
Be patient with it; it took about 25 minutes end to end
on our test, most of that waiting on TikTok's checks.

## X — tested, 29 Nov 2026
Yes, it works for a photo post. Follow Steps 1–4 first,
using the same 1080x1080 size. There is no direct "link
X and post" button, so this one goes through the web
browser:

1. Open x.com in a browser and sign in YOURSELF. Never
   type your password into a chat, and never give it to
   an app or agent — sign in yourself, the way you would
   on your own computer.
2. Post it as a NEW post with your tagged photo.
3. To test it first, post it temporarily: put it up,
   download it back as X serves it, read the hidden
   messages (Step 6), then delete it straight away and
   check your profile to make sure it's gone.
4. On our test (the same sunset photo, 29 Nov 2026),
   X kept the photo at 1080x1080 but converted it to
   JPEG and squeezed it hard — 291 KB, down from the
   1.9 MB PNG. The DCT message read back perfectly,
   with no errors. The Celfie message was gone — X's
   JPEG squashing wiped it out, same as Facebook and
   TikTok. The visible watermark was there in all 5
   places, and there was no location or camera data on
   the copy.

## Snapchat — tested, 7 Dec 2026
Yes, it works for a Story. Follow Steps 1–4 first, with
one difference: a Story is tall, so resize your photo
yourself to exactly 1080x1920 BEFORE you tag it. (Our
test used the intro/outro card: the same sunset photo
on a 1080x1920 canvas, tagged the same way.) The chatbot
cannot post to Snapchat — story posting only works inside
the Snapchat app — so you post it yourself, from your own
account:

1. Post it to your Story from the Snapchat app on your
   phone. To test it first, post it temporarily.
2. Save the Story back to your phone, then read the
   hidden messages from that saved copy (Step 6).
3. On our test (7 Dec 2026), Snapchat handed the photo
   back at 1080x1920 as a JPEG. The DCT message read back
   perfectly, with no errors. The Celfie message was
   gone — Snapchat's JPEG squashing wiped it out, same as
   Facebook, TikTok and X. The visible watermark was
   there in all 5 places, and there was no location or
   camera data on the copy.
4. Stories disappear after 24 hours, but a copy saved
   anywhere can still be decoded — a screenshot or a
   saved copy keeps the DCT mark.

Why Snapchat matters: photos sent there feel private
because they disappear, so people send more personal
ones — but screenshots and third-party saver apps grab
them anyway. In 2014 about 200,000 photos leaked that
way, through a third-party app, in what was called
"the Snappening". And Snapchat had a phishing scam on
4 Nov 2026: fake sign-in alerts (sent from a lookalike
domain) and fake "Snapchat support" texts asking for
security codes. The rule is simple and it is Snapchat's
own: Snapchat never emails or texts asking for your
password or 2FA code. If anyone asks for your code,
it's a scam — never share it.

## What we found, platform by platform
- Facebook: DCT mark survives (JPEG copy). Celfie mark does
  not. Visible watermark survives. You CAN swap the photo
  in an old post, using desktop Edit Post.
- Instagram: BOTH marks survived on our test (PNG copy).
  Visible watermark survives. You CANNOT swap the photo
  in an old post — new post only.
- TikTok: DCT mark survives (JPEG copy). Celfie mark does
  not. Visible watermark survives. Photo posts only for
  this method; videos are a different job, not tested.
- X: DCT mark survives (JPEG copy, heavily squeezed).
  Celfie mark does not. Visible watermark survives.
  New post only.
- Snapchat: DCT mark survives (JPEG copy, Story size
  1080x1920). Celfie mark does not. Visible watermark
  survives. You post it yourself from the app — the
  chatbot can't post to Snapchat.

## Beyond the chatbot — build an app with it
The chatbot is only one way to run this code. The Celfie Lock
code itself is just Python functions — `encode` and `decode` —
with nothing chatbot-specific in it. The same code can power
a website, a phone app, or be built into a platform. In practice
that usually means putting the code on a server that the app
talks to, or rewriting the same steps in the app's own language.
The code outputs PNG, so an app needs to handle that.
Remember the licence: free for individual use, not for
commercial use.

## The one-sentence version
DCT mark first, Celfie tag second, strip the metadata, upload
on desktop, download it back and decode it to prove it stuck,
and keep the record.
