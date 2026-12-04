# Ahmad Hasan: Portfolio

A one-page static website. No build step, no installs. It works on Vercel as-is.

## Folder map

```
ahmad-portfolio/
├── index.html            <- ALL text and layout live here
├── cv.pdf                <- your resume (the Resume buttons download this)
├── favicon.svg           <- tab icon
├── vercel.json           <- hosting settings (leave alone)
└── images/
    ├── profile/ahmad.png              your photo      (800 x 800, transparent PNG is best)
    ├── work/work-01.jpg ... work-06   carousel work   (1080 x 1350, JPG)
    ├── featured/featured-1.jpg, -2    big case studies (1200 x 1200, JPG)
    └── photography/photo-01 ... 06    photo grid      (1200 x 900, JPG)
```

## How to put in your own images (easiest way)

1. Export your picture at the size shown above.
2. Give it **exactly the same file name** as the placeholder.
3. Drop it into the same folder and replace the old file.

That's it: no code changes. The placeholders say "REPLACE THIS IMAGE" on them,
so you can see what's left to swap.

Tips
- Use **JPG** for work/photos (keeps files small). Keep each under about 400 KB.
  Free compressors: squoosh.app or tinypng.com
- For your profile photo, a **PNG with the background removed** gives the look
  in your reference (you on top of the yellow circle). Remove.bg or Photoshop works.
- If you use a different extension (e.g. `.png` instead of `.jpg`), also change
  the name in `index.html` (search for the old file name).

## How to edit text

Open `index.html` in any editor (VS Code is ideal, Notepad works too).
Press Ctrl+F (Cmd+F on Mac) and search for the words you want to change.
The file is in order from top to bottom: Nav, Hero, Carousel, Featured,
Numbers, Photography, Experience, About, Contact.

| To change...                 | Search for...              |
|------------------------------|----------------------------|
| The tagline in the hero      | `designs</span> that`      |
| Project captions             | `Project 01 title here`    |
| Featured descriptions        | `Featured ·`               |
| Job descriptions             | `class="job"`              |
| Email / social links         | `id="contact"`             |
| Colours (yellow, black)      | `EASY STYLE CONTROLS`      |

## Add another project to the carousel

Copy this block, paste it under the last `<figure class="slide">`, edit it:

```html
<figure class="slide">
  <img src="images/work/work-07.jpg" alt="Describe the image" loading="lazy">
  <figcaption>Project name</figcaption>
</figure>
```

Save the new image as `images/work/work-07.jpg`.

## See it on your computer

Double-click `index.html`. (Fonts load from Google, so you need internet for the exact look.)

## Put it on the internet with Vercel (free)

**Option A: with GitHub (recommended, auto-updates)**
1. Create a free account at github.com and make a new repository, e.g. `portfolio`.
2. Upload this folder's contents (everything inside `ahmad-portfolio`, not the folder itself).
3. Go to vercel.com, sign in with GitHub, click **Add New → Project**, pick the repo, click **Deploy**.
4. Every time you edit a file on GitHub, Vercel updates the site in about a minute.

**Option B: command line**
1. Install Node.js from nodejs.org.
2. In this folder run: `npx vercel`
3. Say yes to the questions. For the production link run: `npx vercel --prod`

**Project name = your free address.** Choose something like `reach2ahmad`
and you get `reach2ahmad.vercel.app`.

## Add your own domain later

Buy it (Porkbun, Cloudflare, Namecheap), then in Vercel open
**Project → Settings → Domains → Add**, and follow the two DNS lines it shows.
