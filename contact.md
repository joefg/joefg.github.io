---
layout: layouts/base.njk
menu:
  visible: false
  title: Contact
  order: 1
---

## Contact

E-Mail is my preferred method of contact for website and other enquiries.

<div align="center">
    <button style="display: none" id="copy-on-click">
    Click to copy my E-Mail address to your clipboard</button>
</div>

Make sure there's a subject line.
**Please note that turn-around time is measured in days or weeks.**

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
