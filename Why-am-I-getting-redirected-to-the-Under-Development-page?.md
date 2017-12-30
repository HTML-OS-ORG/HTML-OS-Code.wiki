Usually, when you get to that page, you can go back to https://html-os-org.github.io/html-os-code/home.html and it return you to the home page.

If you were lead there without it being Under Development, then you can submit an issue and the place you were trying to go.

**For HTML-OS Devs**
To mark a page as Under Development, insert this code into the page:

...                                  
<body onload="Redirect()">
...
<script>
...
function Redirect() {
window.location("https://html-os-org.github.io/html-os-code/in-devlopment.html");
}
</script>
...

Warning: This has been malformatted. You may need to see the website for it to make sense.

