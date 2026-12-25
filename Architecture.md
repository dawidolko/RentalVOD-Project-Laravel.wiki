# Architecture

RentalVOD is a server-rendered Laravel application: routes in `routes/web.php` call controllers, controllers use Eloquent models and two services, and Blade views render the HTML. Vite builds the CSS/JS assets.

## Folder structure

```text
RentalVOD-Project-Laravel/
├── app/
│   ├── Http/Controllers/   # Home, Movies, Users, Auth, Opinion, Friendship, MovieRecommendation, Admin
│   ├── Http/Middleware/    # IsAdmin, CheckNotAdmin, EnsureUserHasLoyaltyPoints, ShareDataToViews
│   ├── Models/             # Movie, PremiumMovie, Category, Loan, Opinion, Recommendation,
│   │                       # LoyaltyPoint, ReferralCode, Friendship, User, Role
│   └── Services/           # MovieService (prices, promotions), RecommendationService (Hoa\Ruler)
├── database/
│   ├── migrations/
│   └── seeders/            # roles, categories, movies, users, loans, opinions
├── lang/                   # pl and en translations
├── resources/views/        # admin, auth, movies, loans, user, layouts, errors, sitemap
├── routes/web.php
├── tests/                  # PHPUnit feature and unit tests
├── docs/                   # documentation (PDF/DOCX), ERD
└── .tools/docker/          # Docker setup
```

## Main modules

- **MoviesController** - catalogue, film page, search, cover images.
- **UsersController** - profile, settings, avatar, basket (stored in the session), checkout, loans, premium upgrade.
- **AuthController** - login, registration (creates a referral code, accepts an optional referral code), logout.
- **OpinionController**, **FriendshipController**, **MovieRecommendationController** - ratings, friend requests and recommending a film to a friend.
- **AdminController** - dashboard, users, orders, films, categories, promotions toggle, super-promo price and the recommendation rule.
- **RecommendationService** - evaluates the rule `movie["rate"] > 4 and movie["recommendations_count"] > 0` (default) against each film and returns the top five by recommendation count. `setRule()` writes a new rule to the cache key `recommendation_rule`.
- **MovieService** - computes the film price and the promo price; the promotions on/off flag is kept in the cache key `promotions_enabled`.

## Middleware and access

- Public routes: home, catalogue, film page, search, terms (`/regulamin`), sitemap, robots.
- `auth`: profile, settings, opinions, loans, premium, friends, recommendations.
- `CheckNotAdmin`: basket and checkout are for regular users only.
- `IsAdmin`: everything under `/admin` plus the super-promo and rule endpoints.
- `EnsureUserHasLoyaltyPoints` creates a loyalty points record (0 points) for a signed-in user who has none.

## Data model

```mermaid
erDiagram
    USER ||--o{ LOAN : places
    LOAN }o--o{ MOVIE : "loan_movie"
    MOVIE ||--o{ OPINION : has
    USER ||--o{ OPINION : writes
    USER ||--o{ PREMIUM_MOVIE : upgrades
    MOVIE ||--o{ PREMIUM_MOVIE : "extended cut"
    MOVIE }o--|| CATEGORY : in
    USER ||--o| LOYALTY_POINT : has
    USER ||--o| REFERRAL_CODE : owns
    USER ||--o{ FRIENDSHIP : "user_id / friend_id"
    USER ||--o{ RECOMMENDATION : "user_id / friend_id"
    MOVIE ||--o{ RECOMMENDATION : receives
    USER }o--|| ROLE : has
```

An ERD image is in [`docs/img/ERD.png`](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/docs/img/ERD.png).

![ERD diagram of the rentalvod database with its tables and foreign keys](https://raw.githubusercontent.com/dawidolko/RentalVOD-Project-Laravel/main/docs/img/ERD.png)

## Request flow: checkout

```mermaid
flowchart LR
    A[Film page] -->|POST cart/add| B[Session basket]
    B -->|POST checkout| C[UsersController::checkout]
    C --> D[(loans + loan_movie)]
    C --> E[(loyalty points)]
    D --> F[Profile: loans with return dates]
```
