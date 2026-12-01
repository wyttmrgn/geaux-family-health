# Geaux Family Health concept

A one-page website concept for Geaux Family Health, 2900 Forsythe Avenue, Monroe, LA. Their domain (geauxfamilyhealth.com) currently forwards to their Facebook page, and their Google listing has no website attached.

This is a design preview, not the clinic's live website. The page carries a `noindex` tag that comes off at launch.

## The idea

The page is the sign out front: black and white, the clinic's own lettering, the number 2900, and whether the door is open.

- The first screen is their building and sign. The bar under it says whether the clinic is open right now, gives the address and the phone number, and is the only place on that screen to call from.
- The house number 2900 is set stacked, the way it is on their brick sign, wherever the address appears.
- Text is set in PT Sans, which matches the "FAMILY HEALTH" line in their logo. The script in the headline (Birthstone Bounce) is the closest match to the logo's lettering and is used once.
- No accent color. The only color is in the photographs and the green dot that shows the clinic is open.

## Where the details come from

| Detail | Source |
| --- | --- |
| Address, phone, hours, 4.6 rating (42 reviews) | Google Business listing |
| Email, "infancy through geriatric", 98% recommend (60 reviews) | Facebook page |
| Fax number | NPI registry listing |
| Providers (Tiffany Terra, FNP and Angela Belanger, FNP) | Tebra practice listing, which shows these two as the practice's providers; also WebMD and Vitals. Patients call Angela "Angie" in reviews. |
| Review excerpts | Google reviews, shortened, first name and last initial only |
| Accessibility and payment notes | Google Business listing |

## Confirm with the clinic before launch

- The four lines under "Care at every stage of life". These are standard family practice services, not a list the clinic published.
- How each provider wants her name and credentials written.
- Insurance wording. The page only says to call and check.
- Permission to quote the reviews.

## Photos

Both photos are the clinic's own, from its Google listing:

- `img/clinic-exterior.jpg`, `img/clinic-exterior-900.jpg`, `img/clinic-sign.jpg` (the untouched download is in `img/originals/`)

There are no stock photos on the page. Headshots of Tiffany and Angela, and photos from inside the clinic, would be the first things to add.

## Logo files

Cut from the logo image the clinic uses on Facebook: `logo-white.png`, `logo-black.png`, `wordmark-*.png` (script and fleur-de-lis only, used in the header once the page scrolls) and `fleur-*.png`. A vector file from the clinic would be sharper.

## Hours

The open or closed line in the bar under the hero, and the bold row in the hours table, read from the `HOURS` object at the bottom of `index.html`, in Central time.
