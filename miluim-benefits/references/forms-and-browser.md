# Filling the online forms with the browser

Use the browser where the user is already logged in (their own Chrome, through the browser extension). The user logs in, types ID numbers and one-time codes, and draws signatures. You fill the rest.

## General method
1. Open the form in a new tab. Read the page structure first (accessibility tree or a short script listing every `input`, `select` and `textarea` with its id, name and label).
2. Set values with a script that also fires the events the page listens to, otherwise the value looks filled but is not saved:
   ```js
   function setv(el, v){
     const proto = el.tagName==='SELECT' ? HTMLSelectElement.prototype
                 : el.tagName==='TEXTAREA' ? HTMLTextAreaElement.prototype
                 : HTMLInputElement.prototype;
     Object.getOwnPropertyDescriptor(proto,'value').set.call(el, v);
     ['input','change','blur'].forEach(t=>el.dispatchEvent(new Event(t,{bubbles:true})));
   }
   const g = n => document.querySelector(`[name="${n}"]`) || document.getElementById(n);
   ```
   Some selects have only an id and no name: that is why `g` falls back to `getElementById`.
3. Fields that depend on an earlier choice (for example receipt rows that appear after picking the receipt count) render only after that change event. Set the controlling field, wait a moment, then fill the dependent fields.
4. Read every value back before handing over to the user.
5. Leave the ID field, the signature canvas and the final submit to the user. Tell them exactly which fields are left.
6. After submit, look for the success message, screenshot it, and save the screenshot in the claim folder with the request number and amount in the file name.

## File uploads
- File inputs are often hidden and have no label, so a "find" query cannot see them. Give each one an `aria-label` with a script first (for example `RECEIPT1`), then find it by that label and upload the local file to it.
- Upload one file per input and per call. The upload tool limits each call to roughly 10MB.
- Shrink big PDFs before uploading. A scan embedded as PNG can be 5MB a page; re-render pages as JPEG (quality about 70) and save with garbage collection and deflate (PyMuPDF: `save(garbage=4, deflate=True)`). A two-page receipt plus payment proof typically drops to about 150KB.
- To merge a tax invoice with its payment screenshot, insert the screenshot as a second PDF page.
- If `pdftoppm` is missing, render pages with PyMuPDF (`page.get_pixmap`) to look at them. `sips` converts webp images to png on a Mac.

## Reserve Fund therapy form (miluim site), as of December 2026
- One form for all therapy tracks; a subject drop-down sets the track. Field ids seen: subject `sel11433`, ID `txt11435` (user), name `txt11436`, phone `txt11437`, email `txt11438`, relation `sel11440`, treatment for `sel11446`, children under 14 `sel11445`, therapist `txt11448`, city `txt11449`, address `txt11450`, therapist phone `txt11451`, receipt count `sel11455`, receipt numbers `txt11675+i`, amounts `txt11680+i`, files `fileToUpload11685+i`, total `txt11459`, free text `txt11460`, declaration checkboxes, signature canvas. Ids can change: always re-read the page.
- The form **expires** after a while. If it does, reload the URL and refill everything. Fill fast, then ask the user to type the ID and sign right away.
- Success: a modal "בקשתך התקבלה בהצלחה". Clicking "סגור" resets the form, so screenshot first.
- The browser may autofill the ID field from earlier use. Clear it and let the user type it.

## Other forms
The babysitter, home-repair, equipment, camp and spouse forms on the miluim site, and the turnover-grant request on the Tax Authority site, were not mapped field by field. Use the general method above: read the page, fill what you can, leave ID, codes and signature to the user, and screenshot the confirmation.

## Tax Authority sites
- The appeal and grant systems are sensitive to URL letter case: cookies are set on the camel-case path. If a page redirects to login after the user logged in, open the exact camel-case URL from the personal area link.
- Appeals take **one attachment** (merge everything into a single PDF, up to 30MB).
- Systems are sometimes down for maintenance, especially evenings and weekends. Try again later rather than another route.
- Pages that need a postback can be read with a `fetch` of the same URL and `DOMParser`, inside the logged-in tab.

## Sites that need care
- Banks: if a security page or an error code appears, stop and tell the user. Do not retry.
- Invoice systems (Morning, Green Invoice and similar): never click cancel or void on a document. Download only after the user approves, or ask the user to download.
- WhatsApp Web and email: read only, unless the user approved a specific send.
- Government PDFs that cannot be downloaded: open them in the browser's PDF viewer and read or screenshot them.

## Output hygiene
- Keep a scratch folder for working files and the user's own folder (for example Downloads) for anything they keep.
- Never print ID numbers, bank numbers or passwords in chat or in shared files.
