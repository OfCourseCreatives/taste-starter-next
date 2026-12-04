# Taste starter (Next.js)

## No download: copy this into Claude

Copy the whole box below (the copy button is at its top right) and paste it into Claude at claude.ai. If you just did the taste session, paste it into **that same chat**, so Claude still has your photos and your taste profile. Claude builds your site in the chat as plain HTML (the Next.js version is for Claude Code, below), right next to it. Nothing to download or install.

```
Build my website with me, step by step, using the starter at
github.com/OfCourseCreatives/taste-starter-html. Read these files first:

https://raw.githubusercontent.com/OfCourseCreatives/taste-starter-html/main/CLAUDE.md
https://raw.githubusercontent.com/OfCourseCreatives/taste-starter-html/main/FRAMEWORK.md
https://raw.githubusercontent.com/OfCourseCreatives/taste-starter-html/main/prompts/00-taste-to-design-system.md
https://raw.githubusercontent.com/OfCourseCreatives/taste-starter-html/main/index.html
https://raw.githubusercontent.com/OfCourseCreatives/taste-starter-html/main/css/tokens.css
https://raw.githubusercontent.com/OfCourseCreatives/taste-starter-html/main/css/site.css

Follow CLAUDE.md. Ask me one question at a time.

If my taste profile and photos are already in this chat, start from them:
they are my inspiration. Then ask me about the brand, who it is for and the
one thing the site must do. Then turn my taste into a design system (brand
brief, colours from my photos, fonts, type scale, spacing, five "never"
rules), and tell me which photo each rule came from. If they are not in this
chat, start with move 01 and ask me for two or three sites I love.

Show my design system as an artifact first. When I say yes, build my homepage
as one HTML artifact, starting from the starter's index.html and css, styled
only with my design system. Never invent facts about my business; put gaps in
[BRACKETS].
```

If Claude says it can't open the links, turn on **Web search** in the chat's tools menu and paste it again. Or click **+**, then **Add from GitHub**, and add this repo.

Want your own copy of the files to put online later? Click **Use this template** at the top of this page.

More ways to start, including Claude Code, are in [START-HERE.md](START-HERE.md).

A blank grey wireframe website, built with Next.js. You restyle it with Claude using
the 7 moves from "Designing with Taste in the Age of AI". It has four pages (Home,
About, Services, Contact), no images, no brand and no opinions. The taste has to
come from you.

Prefer plain HTML with no build step? Use the sibling version:
https://github.com/OfCourseCreatives/taste-starter-html

## Start here

Full steps, including Claude in the browser, are in [START-HERE.md](START-HERE.md). The short version for Claude Code:

1. Click **Use this template** on GitHub (or fork the repo).
2. Clone your copy.
3. Install and run it:

   ```bash
   npm install
   npm run dev
   ```

4. Open http://localhost:3000.
5. Run `claude` in the folder and say **"start"**. Claude greets you and begins move 01.

You need Node.js 20.9 or newer.

## The 7 moves

Do them in order. Each file in `prompts/` has the prompt to paste and what "done"
looks like. The full method is in [FRAMEWORK.md](FRAMEWORK.md).

- [ ] 01. [Collect inspiration](prompts/01-inspiration.md): screenshots and notes in `references/`
- [ ] 02. [Decide the one goal](prompts/02-goal.md): the one thing the site must do
- [ ] 03. [Create your design system](prompts/03-design-system.md): brand, voice and rules in `BRAND.md` and `DESIGN.md`, then `app/tokens.css`
- [ ] 04. [Ask for options](prompts/04-options.md): two or three homepage directions
- [ ] 05. [Add your real content](prompts/05-real-content.md): `content/site.ts`
- [ ] 06. [Review and give notes (phone and desktop)](prompts/06-review.md): notes, not vibes, and a phone check
- [ ] 07. [Approve and launch](prompts/07-launch.md): your yes, a real link, and `DECISIONS.md`

## Your design system

- `/design-system` (`app/design-system/`): a page that shows your colours, type, spacing, shape and components. It reads only `app/tokens.css`, so it updates when the tokens change.
- `skills/my-brand/SKILL.md`: a Claude skill that loads your design system first. Fill it in during move 03.
- `prompts/08-use-your-system-everywhere.md`: prompts for posts, flyers, emails, decks and a brand sheet that match your system.

## Where things live

| What | Where |
| --- | --- |
| Colours, fonts, sizes, spacing | `app/tokens.css` |
| Layout and component styles | `app/globals.css` |
| All the words | `content/site.ts` |
| Pages | `app/page.tsx`, `app/about`, `app/services`, `app/contact` |
| Shared pieces | `components/` |
| Design system page | `app/design-system/` |
| Brand skill | `skills/my-brand/SKILL.md` |
| Brand brief and design rules | `BRAND.md`, `DESIGN.md` |
| Contact details for help (read only) | `studio/contact.json` |

The contact form is not connected to anything. It says so on the page. Wiring it to
an email service is part of move 07.

## Put it online

1. Push your repo to GitHub.
2. Go to https://vercel.com/new and import the repo.
3. Click Deploy. Vercel builds it and gives you a link.

After that it deploys on every push.

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Run the site locally |
| `npm run build` | Make a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Check the code |

## Need help?

Taylor McGhee at Of Course Creatives can help if you are stuck or want something bigger than this template, such as booking, payments, a full brand or hosting setup.

- Email: hello@ofcoursecreatives.com
- Book a call: https://cal.com/ofcoursecreatives/30min
- LinkedIn: https://www.linkedin.com/in/tayloramcghee
- Website: https://ofcoursecreatives.com

## Credit

Made for the Designing with Taste in the Age of AI workshop by Taylor McGhee, Of
Course Creatives.

Released under the [MIT License](LICENSE).

## Came from the taste session?

Put your taste profile and photos in `taste/`, then paste `prompts/00-taste-to-design-system.md`. Claude turns your taste into the brand's design system: colours from your photos, type, spacing and "never" rules, each tied to the photo it came from.
