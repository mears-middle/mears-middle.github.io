# Mears Sites
This is where all of my GitHub sites will be displayed for you to see.

## Chat setup

The Chat tab uses Supabase Auth and a shared, real-time chat room.

1. In the Supabase dashboard, open **SQL Editor**, paste in `supabase-setup.sql`, and run it once. It creates the profile and message tables, enables row-level security, and turns on real-time message updates.
2. In **Authentication → URL Configuration**, set the Site URL to `https://mears-middle.github.io/` and add it to the allowed redirect URLs.
3. In **Authentication → Providers → Email**, keep email/password sign-in enabled. New accounts may need to confirm their email before logging in.

The site uses the project's public publishable key in `index.html`; never put a `service_role` or secret key in this repository. The SQL policies restrict profile and message access to signed-in users.

## Games catalog

`gn-math-games.json` contains the alphabetized GN-Math titles, IDs, cover art, and game-file URLs from the catalog referenced by the supplied GN-Math page. Game cards open a sandboxed player on this site; the game files and covers are fetched from the GN-Math asset repository.
