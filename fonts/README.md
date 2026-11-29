# Fonts CDN

Publicly hosted `.woff2` fonts served from `0xSyncKid/data` via [jsDelivr](https://www.jsdelivr.com/) (global CDN with CORS `Access-Control-Allow-Origin: *` and `font/woff2` MIME type).

## Included Fonts

| Font | File | Family Name | Weight |
| :--- | :--- | :--- | :--- |
| KFGQPC Uthman Taha Naskh Regular | `KFGQPC Uthman Taha Naskh Regular.woff2` | `KFGQPC Uthman Taha Naskh` | `400` |
| Solaiman Lipi Fixed Medium | `Solaiman Lipi Fixed Medium.woff2` | `Solaiman Lipi Fixed` | `500` |

## Usage

### Option 1: Load via CSS stylesheet (Recommended)

Add this `<link>` in your HTML `<head>`:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/0xSyncKid/data@main/fonts/fonts.css">
```

Or import it in CSS:

```css
@import url('https://cdn.jsdelivr.net/gh/0xSyncKid/data@main/fonts/fonts.css');
```

Then use the font families:

```css
.arabic {
  font-family: 'KFGQPC Uthman Taha Naskh', serif;
}

.bengali {
  font-family: 'Solaiman Lipi Fixed', sans-serif;
}
```

### Option 2: Direct `.woff2` CDN URLs

- **KFGQPC Uthman Taha Naskh Regular:**
  ```
  https://cdn.jsdelivr.net/gh/0xSyncKid/data@main/fonts/KFGQPC%20Uthman%20Taha%20Naskh%20Regular.woff2
  ```
- **Solaiman Lipi Fixed Medium:**
  ```
  https://cdn.jsdelivr.net/gh/0xSyncKid/data@main/fonts/Solaiman%20Lipi%20Fixed%20Medium.woff2
  ```

> **Tip (Immutable Caching):** For production sites, replace `@main` with a specific commit hash or git tag (e.g. `@v1.0.0`) so jsDelivr caches permanently without stale branch cache delays. If you update files on `@main`, you can purge jsDelivr's cache at <https://www.jsdelivr.com/tools/purge>.
