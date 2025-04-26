# Fake listing or real landlord?

**Version 0.1.0** | Small and still changing.

Scam listings reuse photos of real homes and real agents. Check before you pay a deposit.

### In this version

- Django template tags with the face search widget and ai and deepfake detector widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Class-based view example
- Admin-editable referral code
- Wagtail block

### Run

1. Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
2. Set `FACESEEK_REF = "YOURCODE"` in settings.
3. `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

If you do not want to run the models yourself, FaceOnLive's online search is at https://faceonlive.com/face-search-online/.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
