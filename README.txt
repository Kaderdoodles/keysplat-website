KEYSPLAT WEBSITE

Open index.html in a browser to preview the website.

PUBLISHING:
1. Upload index.html and the entire assets folder to your web host.
2. To enable the download button, open index.html and find:
   <a class="btn" href="#" aria-disabled="true" ...
3. Replace href="#" with the public URL to your actual KeySplat installer,
   remove aria-disabled="true" and remove the onclick attribute.
4. Update the download status text to show the supported OS/version.

The supplied promo video and logo are included in assets/.
The download button is intentionally marked as coming soon because no
KeySplat installer was supplied.
