# asstylo demos

Arabic demo sites built by the generator in `site-gen` (one self-contained HTML per business).
Each demo is factual to the business's own Google listing: name, address, phone, hours, rating and
review topics. No invented services, no stock photos, no testimonials.

- `/demos/wecare-dental/` — dental clinic, El Hanovil (Alexandria)
- `/demos/crystal-flower/` — flower shop, Bab Sharq (Alexandria)

To add a business: add its JSON under `site-gen/businesses/`, run
`python3 site-gen/generate.py site-gen/businesses/<slug>.json --index`, copy `site-gen/out/demos/` here.
