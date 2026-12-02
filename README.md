# seanr.org

Sean Rogers's personal site: apps, writing, posts and the Sean Rogers Apps privacy policy. Built with Jekyll and served by GitHub Pages from `main`.

The blog, [Seanification](https://blog.seanr.org), stays on Tumblr.

## Editing

| What | Where |
| --- | --- |
| Posts | `_posts/YYYY-MM-DD-short-name.md` |
| Apps on the home page and Apps page | `_data/apps.yml` |
| Pages | `apps.html`, `writing.md`, `posts.html`, `privacy.md` |
| Email, blog and Quartermaster links | `_config.yml` |
| Look and feel | `assets/css/site.css`, `_layouts/` |

Keep `/privacy` at that address: quartermaster.app/privacy redirects there, and App Store listings may link to it.

## Writing a post

1. Add a file named `_posts/YYYY-MM-DD-short-name.md`. The date in the name is the post's date, and the post appears at `/YYYY/MM/DD/short-name.html`.
2. Start it with this header, then write the post in Markdown:

   ```markdown
   ---
   title: "My new app"
   lede: One line that sums it up, shown under the title and in the Posts list.
   tags: [iOS Apps]
   ---
   The first paragraph.

   ## A heading

   More text, **bold**, [links](https://example.com), lists, and quotes:

   > Quoted text, like an App Store description.
   ```

3. Commit and push. GitHub Pages rebuilds the site within a minute or two (watch the **Actions** tab).

Optional header fields:

- `status: Retired and no longer on the App Store.` shows a highlighted note under the title. It can contain a Markdown link.
- `published: false` keeps a post hidden until you delete the line.
- `date: 2026-12-01 09:00:00 +1000` sets the time of day.

Images: put them in `assets/posts/` and add them with `![Description]({{ '/assets/posts/my-app.png' | relative_url }})`. Add `{: .phone .right}` after a phone screenshot to float it beside the text, or `{: .wide}` to make an image full width.

Posts migrated from Tumblr keep their old `/post/<id>/<slug>` addresses, so existing links still work. New posts don't need a `permalink`.

## Preview locally

```bash
bundle install
bundle exec jekyll serve --port 4002
```

Then open http://localhost:4002.

## Moving seanr.org from Tumblr

Do this only when ready to switch. Email for seanr.org goes through Fastmail, so **leave the MX and TXT records, and any `_domainkey` records, exactly as they are**.

1. At the domain registrar, change the apex `seanr.org` A record from Tumblr's `66.6.44.4` to GitHub's four addresses: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
2. Change `www` to a CNAME pointing to `seanrogs.github.io`.
3. Leave `blog.seanr.org` pointing to Tumblr.
4. In this repo's **Settings › Pages**, set the custom domain to `seanr.org`, then turn on **Enforce HTTPS** once the certificate is ready.
5. In Tumblr, remove the custom domain from the seanr.org blog, so Tumblr stops claiming it.
