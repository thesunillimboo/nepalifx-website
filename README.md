# NepaliFx

Static website for [NepaliFx](https://nepalifx.com/). Serve the repository root directly, with directory indexes enabled. No packages or build step are needed.

## Local review

Run `python3 -m http.server 8000 --bind 127.0.0.1` here and open [the homepage](http://127.0.0.1:8000/). Use a web server because product pages use root-relative URLs.

| Product page | Official destination |
| --- | --- |
| [Sulav Yatra](products/sulav-yatra/index.html) | [Travel guides](https://sulavyatra.com/) |
| [LenDen Notes](products/lenden-notes/index.html) | [Launch updates](https://lendennotes.com/) |
| [UK Test Path](products/uk-test-path/index.html) | [Study guides](https://uktestpath.co.uk/) and [Life in the UK practice](https://lifeintheuk.uktestpath.co.uk/) |

## Release checks

1. Open each card at /#now and follow its related links. Check mobile menus, keyboard navigation, FAQ controls and the existing LenDen Notes privacy page.
2. Check canonical URLs against sitemap.xml, inspect social previews and parse JSON-LD. Run `git diff --check` and `node --check js/script.js` if Node is available.
3. Publish the reviewed static files at the domain root. Serve 404.html with HTTP status 404 for missing paths. Exclude Git metadata and development notes from the public web root where possible.
4. Verify the live routes, status codes, CSS, robots.txt and sitemap.xml after deployment. A GitHub push alone does not confirm deployment.

When changing shared CSS or JavaScript, run `git hash-object css/style.css js/script.js`. Use the first eight characters of each respective hash as its `?v=` value in the homepage, product pages and any other pages using that file, including 404.html for CSS.
