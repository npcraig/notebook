# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Notebook.ai is a Rails worldbuilding tool for writers and roleplayers. Users create
**Universes** and populate them with structured content (Characters, Locations, Items, and
many premium types). It is a monolithic Rails 6.1 app with a React/Webpacker frontend layer,
Sidekiq background workers, Stripe/PayPal billing, and an NLP document-analysis pipeline.

## Stack & Tooling

- **Ruby** `~> 3.2` (`.ruby-version` pins 3.2.3), **Rails** `~> 6.1`
- **Databases**: PostgreSQL in production/test, SQLite3 in development (see `Gemfile` groups)
- **Background jobs**: Sidekiq 7 backed by Redis 5
- **Frontend**: Webpacker 5 + React 16 + Material-UI (`app/javascript/`), plus Sprockets asset
  pipeline (Sass/CoffeeScript) for legacy assets. Node 16 / Yarn 1.22 (`mise.toml`)
- **Auth**: Devise (authentication) + Authority (authorization via `app/authorizers/`)
- **Web server**: Passenger in dev, Puma in production (`Procfile`)

## Common Commands

```bash
# Setup
bundle install
yarn install
rake db:setup            # create + seed; or rake db:migrate to apply migrations

# Run the app (web + worker process groups)
RAILS_GROUPS=web,worker rails server
bundle exec sidekiq      # background jobs (separate process)

# Tests (Minitest is the primary suite — ~127 files under test/)
rails test                          # full suite
rails test test/models/foo_test.rb  # one file
rails test test/models/foo_test.rb:42   # one test by line
# An rspec suite also exists under spec/ (rspec-rails), but test/ is the main one.

# Database
rake db:migrate          # apply migrations
rake db:rollback         # undo last migration
rake db:reset            # DESTRUCTIVE: drop, recreate, seed
```

### RAILS_GROUPS matters

Gems are partitioned into Bundler groups so app boot stays fast. The `:worker` group holds heavy
NLP/document-understanding gems (`ibm_watson`, `engtagger`, `birch`, `textstat`). Those are only
loaded under `RAILS_GROUPS=worker`. If you touch document analysis or other worker code, run with a
group set that includes `worker`, or the constants won't be defined.

## Architecture

### The content-type system (the core abstraction)

Every worldbuilding entity is a **content page**. The full registry lives in
`config/initializers/content_types.rb`, which classifies each type into buckets that drive
behavior across the app:

- `all` — every content type, in sidebar order
- `always_on` — `Universe` only (cannot be disabled)
- `default_on` — `Character`, `Location`, `Item` (on for new users, toggleable)
- `free` vs `premium` — gating for creation (premium types require a subscription)

Content-type model classes live in `app/models/page_types/` (e.g. `character.rb`, `planet.rb`),
all inheriting from `app/models/page_types/content_page.rb`. Each class defines its own `color`,
`icon`, and metadata. Note: the base class is `page_types/content_page.rb` (not at the models
root). `app/controllers/content_controller.rb` is the shared base controller for content types,
with one concrete controller per type (`characters_controller.rb`, etc.).

### Shared behavior via concerns

Cross-cutting content behavior is composed from concerns in `app/models/concerns/` rather than a
deep inheritance tree. Key ones:

- `is_content_page.rb` — the umbrella concern wiring a model up as a content page
- `belongs_to_universe.rb` — associates content with its Universe
- `has_attributes.rb` — the **dynamic attributes** system: custom fields per content type defined
  in `config/attributes/<type>.yml`, stored as data rather than schema columns. **Adding fields to
  a YAML file backfills those fields for all existing users** — be deliberate about it.
- `has_privacy.rb` — private / public / shared visibility
- `has_image_uploads.rb` — image attachments (currently Paperclip; mid-migration to ActiveStorage)
- `has_content_linking.rb` / `has_content_groupers.rb` — relationships between pages
- `has_page_references.rb`, `has_page_tags.rb`, `has_changelog.rb`,
  `has_parseable_text.rb`, `has_parts_of_speech.rb`

### Relationships between content types

Pages are linked through **grouper** models in `app/models/page_groupers/` (e.g.
`building_country.rb`, `best_friendship.rb`) — join models declared on content classes with the
`relates :things, with: :grouper_models` helper. See `docs/creating_relationship.md`.

### Authorization

Access control is handled by the Authority gem. Authorizers in `app/authorizers/` (e.g.
`content_page_authorizer.rb`, `content_authorizer.rb`) decide who can view/edit a page based on
ownership, privacy, premium status, and collaboration shares.

### Services & background jobs

- `app/services/` — domain logic extracted from controllers (billing: `stripe_service.rb`,
  `subscription_service.rb`, `paypal_service.rb`; content: `export_service.rb`,
  `serendipitous_service.rb`; image generation: `basil_service.rb`).
- `app/jobs/` — Sidekiq jobs for export, document analysis/entity extraction, analytics caching,
  and notifications. Anything slow runs here, not in the request cycle.

### Other notable integrations

- **Billing**: Stripe (primary) + PayPal, with Stripe webhook handling in `*_events.rb` services
- **Forums**: Thredded (vendored fork via Git in `Gemfile`)
- **Basil**: AI image generation for content pages

## Adding a New Content Type

This is a multi-step process touching models, migrations, config, attributes, i18n, and assets.
Follow the checklist in `docs/content_types.md` exactly — it covers the migration's `page_type`
column, `rake page_type:create`, registering the class in `config/initializers/content_types.rb`,
the `config/attributes/<type>.yml` field config, relationship groupers, and `en.yml` translations.

## Reference Docs

`docs/` contains task-specific guides: `content_types.md`, `creating_relationship.md`,
`creating_votes.md`, `db_upgrade_tasks.md`, `subscriptions.md`.
