# RentalVOD

![RentalVOD: a picture of the project above a band with its logo, its name and rentalvod.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/RentalVOD-Project-Laravel/images/banner.jpg)

RentalVOD is a film rental (VOD) web application built with Laravel. Visitors browse the catalogue; signed-in users fill a basket, check out and get a loan with a return date, and can upgrade a title to its premium (extended) version. Around that sit loyalty points, referral codes, friendships, opinions and film recommendations between friends.

The recommendation engine is a [Hoa\Ruler](https://github.com/hoaproject/Ruler) expression stored in the Laravel cache. The admin edits the thresholds in the settings screen and the catalogue recommends by the new rule straight away, without a code change.

**Video demo:** [YouTube walkthrough](https://www.youtube.com/watch?v=uPIp8MLDDec)

## Features

- Film catalogue with categories, search and a film page with opinions and ratings
- Session-based basket and checkout that creates a loan
- Premium upgrade for the extended version of a film
- Loyalty points (awarded at checkout) and referral codes
- Friend requests (send, accept, decline, remove) and recommending a film to a friend
- Editable recommendation rule (`app/Services/RecommendationService.php`)
- Admin area: users, orders, per-user order history, films, categories, promotions, a super-promo price per film and the rule settings
- Generated `sitemap.xml` and `robots.txt`
- Polish and English language files (`lang/pl`, `lang/en`)
- An accessibility panel on every page (text size, contrast, font, motion)

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | PHP ^8.2, Laravel ^12.0 (lockfile: 12.x), Blade views |
| Rule engine | hoa/ruler ^2.17 |
| Other PHP packages | bensampo/laravel-enum, stripe/stripe-php, laravel/tinker |
| Frontend build | Vite 7, laravel-vite-plugin, Bootstrap 5.3, axios |
| Database | MySQL (default connection in `.env.example`) |
| Tests | PHPUnit 11 |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

## Documentation and license

Project documentation (PDF/DOCX and an ERD) is in [`docs/`](https://github.com/dawidolko/RentalVOD-Project-Laravel/tree/main/docs). The application code is MIT licensed, see [LICENSE](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/LICENSE); fonts, icons and images keep their own terms, listed in [CREDITS.md](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/CREDITS.md).
