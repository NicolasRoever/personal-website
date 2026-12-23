# personal-website

The website of Nicolas Roever, nicolasroever.com. Plain HTML and one stylesheet. No build step: edit a file, commit, push, done.

## Where to change what

| What | File |
| --- | --- |
| Home: name, claim, book, paper, about me | `index.html` |
| Papers | `research.html` |
| Interviews and talks | `media.html` |
| Contact | `contact.html` |
| Colours, fonts, sizes | `style.css` (colours are at the top) |
| Pictures | `images/` |
| PDFs of the papers | `papers/` |

`home.html` only forwards visitors from the old address.
Menu and footer are repeated in every page, so change them in all five (`404.html` too).

## Common changes

- **New paper:** copy one `<article>` block in `research.html` to the place you want. Sections alternate between `class="section"` (white) and `class="section grey"`.
- **New version of a paper:** replace the PDF in `papers/` with a file of the same name. The links stay the same. If its first page changed, also replace the picture `images/paper-...jpg`.
- **New book cover:** replace `images/book-cover.jpg` with a file of the same name.
- **New photo of you:** replace `images/nicolas-roever.webp`, cut out, with a transparent background.

## Look at it on your computer

    python3 -m http.server

Then open http://localhost:8000. Opening `index.html` directly works too.

## Put it online with GitHub Pages

This folder already belongs to https://github.com/NicolasRoever/personal-website.

1. In this folder:

       git add .
       git commit -m "New website"
       git push

2. On GitHub, once: Settings, Pages, "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
3. After a minute or two the site is at https://nicolasroever.github.io/personal-website/

After that, every push updates the site.

## Move nicolasroever.com to the new site

Do this last, when the new site looks right.

1. On GitHub: Settings, Pages, Custom domain: `www.nicolasroever.com`. This adds a file called `CNAME`, so run `git pull` afterwards.
2. Where you manage the domain, point `www` to GitHub with a CNAME record: `nicolasroever.github.io`. For the address without `www`, follow GitHub's guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
3. When GitHub shows the domain as checked, turn on "Enforce HTTPS".

## Fonts

Familjen Grotesk and Reenie Beanie, both under the SIL Open Font License. They are stored inside `fonts.css`, so the site loads nothing from Google and the fonts also work when you open a page from the folder.

## The handwritten hello

“Hi, I’m Nicolas Roever.” on the home page is a drawing in `index.html` that writes itself when the page opens. Its text cannot be changed by typing. The speed is set by the `animation-delay` and `animation-duration` values of each stroke.

## Impressum

`impressum.html` holds the Impressum and the privacy notice, linked in every footer. Update it when the address changes, or when you add embedded videos, analytics or a contact form.
