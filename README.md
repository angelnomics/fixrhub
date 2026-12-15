# FixrHub – Kenya job marketplace (Supabase version)

Run: open this folder in VS Code, right-click `index.html`, choose **Open with Live Server**.

Data, login and security now live in Supabase (project "FixrHub"). The two public connection values are at the top of `js/app.js`.

Supabase dashboard settings: Authentication > Sign In / Providers > Email: turn **Confirm email** off while testing. Authentication > URL Configuration: set Site URL to https://fixrhub.vercel.app.

To make yourself admin, register normally, then ask Claude to promote your email, or run in the Supabase SQL editor:
update public.profiles set role = 'admin' where id = (select id from auth.users where email = 'YOUR-EMAIL');
