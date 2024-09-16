# Using username.github.io

If you want to site to be available at `https://<username>.github.io`:

 1. While forking (i.e. after you have clicked "Use this template"), name the repository as "username.github.io"
 2. Change the `_config.yml` like this:

```bash
baseurl: "/"
url: "https://username.github.io"
```
Now, after under Settings -> Pages choose `gh-pages` as the branch from which the site is deployed

# Using a custom domain

If you want to site to be available at `https://customdomain.com`:
Change the `_config.yml` as:

```
baseurl: ""
url: "https://customdomain.com"
```

<span style="color:blue">some *blue* text</span>

\textcolor{red}{el\_diego}

diego\_bedoya\_castro