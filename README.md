# Clue Solver

A free, single-page coach for Clue and Cluedo: where to go, what to guess, what to show, when to accuse.
Live at https://detective.hixon.me

- `public/` is the website. The whole app is `public/index.html`.
- `wrangler.jsonc` tells Cloudflare to publish the `public` folder.

Cloudflare build settings (Worker `detective`): branch `main`, root directory `/`,
no build command, deploy command `npx wrangler deploy`.
