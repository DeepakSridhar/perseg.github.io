# PerSeg - Project Website

Official project page for "PerSeg: Learning Discriminative Prompts for Mask-free Personalized Segmentation" (ICLR 2027).

PerSeg segments a specific subject (not just *a dog*, but *my dog*) from a single RGB reference image, with no reference mask and no per-identity optimization. It predicts an identity-specific offset to a semantic base prompt for a frozen SAM3.

## 🌐 Website Setup

This repository contains the source code for the PerSeg project webpage.

### Files Structure

```
perseg.github.io/
├── index.html                              # Main webpage (HTML, CSS and JS in one file)
├── images/                                 # Figures from the paper
│   ├── perseg-framework.png
│   ├── negative-difficulty-composites.png
│   ├── qual-capture-context.png
│   ├── qual-dog-composite.png
│   ├── qual-natural-scenes.png
│   └── qual-video.png
└── README.md                               # This file
```

### Setup Instructions

1. **Extract Figures**
   - Export these figures from the paper and save them in `images/` with the filenames below:

     | File | Paper figure |
     |------|--------------|
     | `perseg-framework.png` | Fig. 2: PerSeg framework overview (DPT / Delta / Adapt) |
     | `negative-difficulty-composites.png` | Fig. 1(a): tote bag negative-difficulty composites |
     | `qual-capture-context.png` | Fig. 4: reference and target in different capture contexts |
     | `qual-dog-composite.png` | Fig. 5: PerSegDelta on a held-out dog composite |
     | `qual-natural-scenes.png` | Fig. 8: natural multi-instance scenes (van, puppies) |
     | `qual-video.png` | Fig. 3: video examples (ice hockey, pedestrian crossing) |

   - Fig. 1(b), the negative-difficulty sweep, does not need an image: the page draws it as an inline SVG chart from Table 5.

2. **Test Locally**
   - Open `index.html` in a web browser to preview the site
   - Check that all images load correctly

3. **Deploy to GitHub Pages**
   ```bash
   git add .
   git commit -m "Initial PerSeg website"
   git push origin main
   ```
   - Go to your repository Settings → Pages
   - Set source to "main" branch
   - Your site will be live at: `https://[username].github.io/perseg.github.io/`

### Before Publishing

Search `index.html` for `TODO` and `class="todo"`. Remaining placeholders:
- Affiliation of Leulseged Tesfaye Alemu (superscript ²)
- Code repository link (the button currently shows "Code (coming soon)")

### Customization

- **Colors**: Edit the CSS variables in the `:root` block at the top of `index.html` (e.g. `--accent: #0f6e5c` for the teal accent, `--paper` for the background)
- **Fonts**: Fraunces (headings), IBM Plex Sans (body) and IBM Plex Mono (labels), loaded from Google Fonts in the `<head>`
- **Sweep chart**: The negative-difficulty chart is an inline SVG. To change a value, update its point using `y = 290 − 2.6 × mIoU` (x positions are 100, 260, 420, 580 for the four tiers)
- **Tables**: Best values per column use `class="n best"`; PerSeg rows use `class="ours"`
- **Content**: Modify `index.html` to add or remove sections

### Features

✅ Single self-contained HTML file
✅ Responsive design (mobile-friendly)
✅ Sticky section navigation with smooth scrolling
✅ TL;DR card and headline result stats
✅ Mask-based vs. mask-free setting comparison
✅ Step-by-step method pipeline (PerSeg-DPT → PerSegDelta → PerSeg-Adapt)
✅ Negative-difficulty sweep chart (inline SVG)
✅ Results tables for composite and standard segmentation, ablations, ILIAS retrieval and video
✅ Limitations and responsible-use section
✅ BibTeX with a one-click copy button

### Dependencies

The website uses:
- Google Fonts (Fraunces, IBM Plex Sans, IBM Plex Mono), loaded from CDN
- A few lines of JavaScript for the BibTeX copy button only
- No build process needed

## 📝 Citation

If you find our work useful, please cite:

```bibtex
@inproceedings{sridhar2027perseg,
  title     = {PerSeg: Learning Discriminative Prompts for Mask-free Personalized Segmentation},
  author    = {Sridhar, Deepak and Alemu, Leulseged Tesfaye and Lyu, Jiancheng and Gao, Dashan and Vasconcelos, Nuno},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027},
  url       = {https://openreview.net/forum?id=kXfSP8LLOs}
}
```

## 👥 Authors

- **Deepak Sridhar** (UC San Diego) - desridha@ucsd.edu
- **Leulseged Tesfaye Alemu** (Qualcomm AI Research)
- **Jiancheng Lyu** (Qualcomm AI Research)
- **Dashan Gao** (Qualcomm AI Research)
- **Nuno Vasconcelos** (UC San Diego)

## 📄 License

This project page template is available under MIT License. Feel free to use and modify.

## 🔗 Links

- Paper: [OpenReview PDF](https://openreview.net/pdf?id=kXfSP8LLOs)
- OpenReview: https://openreview.net/forum?id=kXfSP8LLOs
- Code: Coming soon!
- Project Page: https://[your-username].github.io/perseg.github.io/

---

© 2027 Deepak Sridhar. All rights reserved.