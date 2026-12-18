# Borderline website

Files in this folder:

| File | What it is |
|---|---|
| index.html | The whole game |
| config.js | Where your database address goes (for accounts) |
| database.sql | One-time database setup |

## Part 1: put the game online (GitHub Pages, free)

1. Make an account at github.com.
2. Press **+** (top right) > **New repository**. Name it `borderline`, choose **Public**, press **Create repository**.
3. On the new page, click **uploading an existing file**. Drag in all the files from this folder, then **Commit changes**.
4. Open **Settings** > **Pages**. Under "Build and deployment" choose **Deploy from a branch**, pick **main** and **/ (root)**, then **Save**.
5. Wait a few minutes. Your game is at `https://YOUR-USERNAME.github.io/borderline/`

The game works now, with progress saved in each browser.

## Part 2: turn on accounts (Supabase, free)

GitHub Pages only hosts files, so accounts and saves need a database.

1. Make an account at supabase.com and create a **New project**.
2. Open **SQL Editor**, paste everything from `database.sql`, press **Run**.
3. Open **Authentication** and find the **Email** provider. Turn **Confirm email** off (simplest). If you leave it on, also set **Authentication > URL Configuration > Site URL** to your game's address.
4. Find your **Project URL** (the **Connect** button) and your **publishable key** (**Project Settings > API Keys**).
5. In GitHub, open `config.js`, press the pencil, paste both between the quotes, and commit.
6. Reload your site, press **Sign in** > **Create account**.

## Good to know

- Never put a **secret** or **service_role** key in `config.js`.
- A free Supabase project pauses after 1 week with no activity. Restart it from the Supabase dashboard.
- Free GitHub Pages needs a public repository, so others can see the code.
- GitHub says Pages is not meant for sensitive things like passwords. Passwords here go straight to Supabase, but use one you don't use anywhere else.
- To sell things or run it as a business, move to a different host: GitHub Pages does not allow that.
- A custom name like `yourgame.com` costs money at a domain seller, then goes in **Settings > Pages > Custom domain**.
