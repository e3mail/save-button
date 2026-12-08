
# Peel-to-Save Button

A modern interactive **Save button** with a peel-off protective-film animation, built with PHP, HTML, CSS, and vanilla JavaScript.

## Preview

Add a screenshot or GIF of the button here:

```md
![Peel-to-Save Button Preview](docs/preview.gif)
```

## Features

- Interactive peel-off animation using pointer dragging.
- Canvas-based rendering for the translucent protective film.
- GSAP-powered transitions and animations.
- Blur-morph transition between **Save** and **Saved**.
- PHP session-based CSRF token validation.
- Responsive layout with mouse and touch pointer support.
- Reset control to replay the interaction.

## Built With

- HTML5
- CSS3
- PHP
- JavaScript
- [GSAP 3.12.5](https://gsap.com/) (loaded from cdnjs)

## Project Structure

```text
save-button/
├── api/
│   └── save.php
├── assets/
│   ├── app.js
│   └── style.css
└── index.php
```

## Requirements

- PHP 7.4 or newer (PHP 8.x recommended).
- A local or hosted web server that can run PHP.
- Internet access to load GSAP from the CDN and the Inter font from Google Fonts.

## Run Locally

1. Download or clone this repository.
2. Place the `save-button` folder in your PHP server's document root.
   - For XAMPP, this is usually `htdocs`.
3. Start Apache from your local server control panel.
4. Open this address in your browser:

   ```text
   http://localhost/save-button/
   ```

Do not open `index.php` directly as a local file. It must be served through PHP.

## How It Works

1. The user drags the small tab on the right side of the button.
2. The protective film peels away with a canvas animation.
3. Once the film is fully removed, the Save button becomes active.
4. Clicking **Save** sends a POST request to `api/save.php`.
5. The PHP endpoint validates the session's CSRF token and returns a JSON response.
6. The button briefly changes to **Saved**, then returns to **Save**.

## Important Note

The included PHP endpoint is a demonstration. It stores the save count and last-saved timestamp in the PHP session; it does **not** save an actual item to a database or permanent storage. Connect `api/save.php` to your own application logic when integrating this button into a real project.

## Customization

- Edit `assets/style.css` to change the button colors, dimensions, typography, and layout.
- Edit the `--btn-w`, `--btn-h`, and `--btn-radius` CSS variables to adjust the button size and shape.
- Edit `assets/app.js` to customize the peel animation, timing, and interaction behavior.
- Edit `index.php` to change the button labels or page structure.

## License

No license has been specified yet. Unless a license is added, all rights remain with the copyright holder and others do not automatically receive permission to reuse, modify, or distribute this code.
