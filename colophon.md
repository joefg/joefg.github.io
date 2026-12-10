---
layout: layouts/base.njk
menu:
  visible: false
  title: Colophon
  order: 1
---

## Colophon

<section class="notice">

**Last update: 10/12/26**

This is a [colophon](https://en.wikipedia.org/wiki/Colophon_(publishing)),
which describes aspects of this website, including its preparation,
its authorship, and its present status.

</section>

### Author

All content on this blog is authored by me and me alone.

#### Contact

<div align="center">
    <button style="display: none" id="copy-on-click">
    Click to copy my E-Mail address to your clipboard</button>
</div>

<script>
const copyTextToClipboard = (element, text) => {
    navigator.clipboard.writeText(text).then(
        (success) => {
            element.innerText = "Copied to clipboard!";
        },
        (fail) => {
            element.innerText = "Clipboard copy failed.";
        },
  );
}

const copyOnClick = document.getElementById("copy-on-click");
copyOnClick.style.display = null;
copyOnClick.onclick = () => {
    copyTextToClipboard(copyOnClick, "me" + "@" + "jfg.name");
};
</script>

Please make sure there's a subject message, and I take a few days
to answer messages.

### Content

There are no external contributions and I will not be accepting any. I
do not take any sponsorships and will not publish sponsored content. I don't
participate in [link farming](https://en.wikipedia.org/wiki/Link_farm) or
other SEO dark patterns.

The contents of this site remain copyright of the author and must not be
reproduced elsewhere, including in use for training any form of
AI.

### Technology

This website is built with [Deno](https://deno.com/), [Lume](https://lume.land/),
and [Simple.css](https://simplecss.org/), source code available
[here](https://github.com/joefg/joefg.github.io). It is hosted on [GitHub
Pages](https://docs.github.com/en/pages) and is deployed on push to `main`.

### Privacy

This website has no analytics and does not track the user. This site
does not read or set cookies or any other tracking mechanism.

This site does not require a login and does not collect personal information.

### AI

This website was not built or any articles written using any AI technology, and
never will be.

### Carbon footprint

This website [uses less than 0.01g of CO2 per
visit](https://www.websitecarbon.com/website/jfg-name/).

<div id="wcb" class="carbonbadge"></div>
<script src="https://unpkg.com/website-carbon-badges@1.1.3/b.min.js" defer>
</script>
