# Cool Emu 

Web based retro emulator. https://cool-emu.pages.dev/

## Deployment

Do not actually think you can deploy this like a normal person. I am doing deployments manually because I am a maniac and don't want to connect R2 and some other stupidly named cloudflare service to store my assets.

To deploy you need to scrape the files yourself and then create a cloudflare pages deployment. Then, go to cloudflare dashboard, create an pages project and use wrangler to upload the files because Cloudflare doesn't like it when you upload more than 1000+ files using the webpage.

run this:
`wrangler login`

then do: `wrangler pages deploy dist`

Don't try to deploy to my project though, so you need to update wrangler.jsonc so that its your project instead.

you either need to create a new project or use an existing project that you own.

Uploading files takes a really long time.

wrangler has 20k file limit, be careful about that

check file count using `find . -type f | wc -l`


## Build
dont forget to check if the js files of emulator.js are minified. run `npm run build`.


## Dev Server
`npm run dev`

## Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |



## Fonts

Fonts are installed locally, discover fonts using [FontSource](https://fontsource.org/).

## Emulatorjs/emulatorjs 

version used is https://github.com/EmulatorJS/EmulatorJS/releases/tag/v4.2.3

I have modified the turkish language pack btw.