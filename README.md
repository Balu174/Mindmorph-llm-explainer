# MINDMORPH — An Interactive Journey Through AI

MINDMORPH is an interactive, visual learning experience that introduces the simplified journey behind an AI language-model conversation—from a human prompt through tokenization, vectors, attention, transformer layers, next-token prediction, and a generated response.

## Explore the experience

- **Input:** enter a prompt and see how a conversation begins.
- **Tokens:** explore how text can be split into tokens.
- **Vectors:** see an illustrative representation of tokens as numbers.
- **Attention:** explore a simplified view of how tokens can use context.
- **Transformer:** learn about attention and feed-forward layers.
- **Prediction and response:** follow an illustrative next-token and response sequence.
- **Feedback:** explore how feedback can become part of the next conversation context.
- **Beyond the simulation:** explore model training, human cognition, AI limitations, AI applications, and human–AI collaboration.

## Important educational note

This project is an educational simulation, not a connection to a live AI model. Some values and visualizations are illustrative, and the sample replies are scripted. The experience explains concepts at a high level rather than exposing the internal state of a real model.

## Run locally

No build tools, package installation, or backend are required. Open `index.html` in a modern web browser. Keep `mindmorph-background.mp4` beside `index.html`; it is the background video used by the experience.

## Deploy with GitHub Pages

1. Open this repository: <https://github.com/Balu174/Mindmorph-llm-explainer>.
2. Keep `index.html`, `README.md`, `.nojekyll`, and `mindmorph-background.mp4` in the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. After deployment completes, open the site URL shown in the Pages settings. For this repository it is expected to be: <https://balu174.github.io/Mindmorph-llm-explainer/>.

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- SVG visualizations
- Google Fonts (Manrope and Space Grotesk), with local system-font fallbacks

The background video is stored as `mindmorph-background.mp4` so the browser can cache it separately from the HTML. The visual design and learning content remain part of the single-page experience.

## Accessibility and performance

The page includes descriptive metadata for browser and link previews, keyboard-operable stage navigation, visible keyboard focus styles, accessible menu state, and reduced-motion support. The background video is an external static asset rather than a large inline data URI.
