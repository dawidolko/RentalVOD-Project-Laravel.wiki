# RentalVOD

![RentalVOD: a picture of the project above a band with its logo, its name and rentalvod.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/RentalVOD-Project-Laravel/images/banner.jpg)

RentalVOD is a film rental web application built with Laravel, in Polish. Visitors browse a catalogue of forty real films; signed-in customers rent them by the day, watch them on the site during the rental and collect points on a loyalty card. Around that sit premium quality, referral codes, friendships, opinions and film recommendations between friends.

The films of the sample catalogue may be shown: 34 classics out of copyright in the United States and six open movies made with Blender.

The recommendation engine is a [Hoa\Ruler](https://github.com/hoaproject/Ruler) expression stored in the Laravel cache. The admin edits the thresholds in the settings screen and the catalogue recommends by the new rule straight away, without a code change.

**Live demo:** [rentalvod.dawidolko.pl](https://rentalvod.dawidolko.pl) · **Version:** 4.0.0, see the [changelog](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/CHANGELOG.md) · **Video of an earlier version:** [YouTube walkthrough](https://www.youtube.com/watch?v=uPIp8MLDDec)

## Features

- Catalogue with genres, search, price filter, length and decade, and film pages with posters, stills, cast and similar films
- Player for rented films: one whole film and 32 fragments, with Polish captions wherever speech can be heard
- Cart with rental dates, at most 14 days, and a checkout that creates a loan
- Premium quality for a film, loyalty points and referral codes
- Friend requests and recommending a film to a friend
- Editable recommendation rule (`app/Services/RecommendationService.php`)
- Admin area: users, orders, films, categories, promotions, a super-promo price per film and the rule settings
- A page with the source, author and licence of every picture and recording
- Light and dark theme
- Generated `sitemap.xml` and `robots.txt`
- An accessibility panel on every page (text size, contrast, font, motion)

![Home page: the most rented film on a sign framed with bulbs](https://raw.githubusercontent.com/dawidolko/RentalVOD-Project-Laravel/main/docs/screenshots/home.webp)

![Player with a fragment of Charade and Polish captions](https://raw.githubusercontent.com/dawidolko/RentalVOD-Project-Laravel/main/docs/screenshots/player.webp)

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | PHP ^8.2, Laravel ^12.0 (lockfile: 12.x), Blade views |
| Rule engine | hoa/ruler ^2.17 |
| Other PHP packages | bensampo/laravel-enum, stripe/stripe-php, laravel/tinker |
| Frontend | Blade, Bootstrap 5.3; Vite 7 with laravel-vite-plugin; Chart.js and noUiSlider served from the project |
| Database | MySQL (default connection in `.env.example`); the public demo uses SQLite |
| Tests | PHPUnit 11 |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

## Documentation and license

Project documentation (PDF/DOCX and an ERD) is in [`docs/`](https://github.com/dawidolko/RentalVOD-Project-Laravel/tree/main/docs). The application code is MIT licensed, see [LICENSE](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/LICENSE); fonts, icons, pictures and recordings keep their own terms, listed in [CREDITS.md](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/CREDITS.md).
