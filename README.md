# hugo-indieweb

Hugo theme component for IndieWeb identity.

Provides JSON-LD structured data, `rel="me"` links, webmention/pingback endpoints,
SocialSpec (`/.well-known/about.md`, `contact.vcf`, `following.opml`),
microformats2 classes for blog posts, and per-page CSP hashing.

## Usage

```toml
# hugo.toml
[params.indieweb]
me = ["https://mysite.com/", "https://bsky.app/profile/me"]
webmention = "https://webmention.io/mysite/webmention"
```

Then include the partials in your head and footer:

```hugo
{{ partial "indieweb/head.html" . }}
{{ partial "indieweb/footer.html" . }}
```

## Components

| Partial | Generates |
|---|---|
| `head/structured-data.html` | JSON-LD `@graph` with `Person`, `WebSite`, `BlogPosting` |
| `head/indieauth.html` | `<link rel="me">`, `<link rel="webmention">`, webring |
| `head/csp.html` | CSP meta tag hashing exact inline bytes |
| `head/socialspec.html` | OPML, vCard, AboutSpec discovery links |
| `footer/socialspec.html` | Actual `/.well-known/` endpoint content |
| `blog/microformats2.html` | `h-entry`, `h-card`, `u-syndication` classes |

## Output formats (hugo.toml)

```toml
[outputFormats.aboutspec]
  mediaType = "text/markdown"
  path = ".well-known"
  baseName = "about"
  isPlainText = true
  notAlternative = true
[outputFormats.contactspec]
  mediaType = "text/vcard"
  path = ".well-known"
  baseName = "contact"
  isPlainText = true
  notAlternative = true
[outputFormats.following]
  mediaType = "text/x-opml"
  path = ".well-known"
  baseName = "following"
  isPlainText = true
  notAlternative = true
```
