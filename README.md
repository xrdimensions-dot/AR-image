# AR Invite – setup guide

## Files
- `index.html` – landing page that customers see
- `view.html` – AR viewer that guests open from the QR code
- `maker.html` – YOUR private tool for making each card (don't share it)
- `cards/<card-id>/target.mind` + `cards/<card-id>/video.mp4` – one folder per customer
- `demo.mp4` (optional) – your phone-recorded demo, shown on the landing page

## One-time setup (about 30 minutes)
1. Open `index.html` in a text editor (VS Code). At the bottom, find `CONFIG` and set:
   - `brand` – your brand name
   - `whatsapp` – your number with 91 in front, e.g. `919876543210`
   - prices if you want to change them
2. Go to github.com → **New repository** → name it `ar-invite` → **Public** → Create.
3. Click **uploading an existing file**, drag in `index.html`, `view.html`, `maker.html` → **Commit changes**.
4. Repo **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.
5. After 1–2 minutes your site is live at `https://<your-github-username>.github.io/ar-invite/`

## Make your demo card first (today!)
1. Open `https://<username>.github.io/ar-invite/maker.html`
2. Card ID: `demo`. Website address: `https://<username>.github.io/ar-invite`
3. Choose a nice detailed photo → **Make target.mind** → it downloads.
4. **Make QR + card image** → **Download printable card**.
5. On GitHub: **Add file → Upload files**. Upload `target.mind` and your video renamed to `video.mp4`
   into the folder `cards/demo/` (type `cards/demo/` before the file name, or drag a folder named `cards/demo`).
6. Wait 1–2 minutes. Open the card image on your laptop screen (or print it), scan the QR with your phone,
   tap **Tap to start**, point at the photo. 🎉
7. Screen-record this on your phone → save as `demo.mp4` → upload to the repo root. Also post it as an Instagram Reel.

## For every customer order
1. Customer sends photo + video on WhatsApp and pays by UPI.
2. Compress the video to 720p MP4 under ~15 MB (any free compressor app, or HandBrake).
3. maker.html → Card ID like `priya-wedding` → photo → target.mind → printable card.
4. Upload `target.mind` + `video.mp4` to `cards/priya-wedding/`.
5. Test it yourself, then send the printable card image to the customer.

## Tips
- Detailed, colourful photos track best. Plain or blurry photos track badly.
- The PRINTED photo must be exactly the same image you compiled.
- Keep each video small. GitHub Pages is free but works best with light files.
- If the camera doesn't start, the page must be opened over https (GitHub Pages already is).
