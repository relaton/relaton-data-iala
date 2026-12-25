# frozen_string_literal: true

source "https://rubygems.org"

# Pin psych: 5.3.0 silently breaks the YAML round-trip that check_data.rb
# depends on (key ordering / quoting differences). Documented in
# relaton-data-oiml Gemfile.
gem "psych", "~> 5.2.6"

# relaton is the single combined v3 gem (the former relaton-bib /
# relaton-core / relaton-index / relaton-logger sub-gems plus all flavor
# namespaces — Oiml, Iho, Iala, etc. — were merged into it). The IALA
# flavor ships inside the gem (lib/relaton/iala/*).
gem "relaton", git: "https://github.com/relaton/relaton.git", branch: "main"

# pubid v2 (with IALA support) parses primary docids into structured
# identifiers for the pubid_class-based index-v2.yaml. IALA support lives
# on pubid main (rt-new-lutaml-model was deleted); flip to the released
# gem when pubid v2 ships.
gem "pubid", git: "https://github.com/metanorma/pubid.git",
             branch: "main"

# relaton-fetch is the producer side: the shared crawler.yml (relaton/support)
# runs `bundle exec relaton-fetch <dataset>` while this Gemfile names the gem,
# instead of `bundle exec ruby crawler.rb`. Index-only: the adapter rebuilds the
# indexes and the record crawl (`exe/iala-fetch`) is unchanged. Revert to roll back.
gem "relaton-fetch", git: "https://github.com/relaton/relaton-fetch.git", branch: "main"

gem "thor",              "~> 1.3"
gem "nokogiri"
gem "net-http-persistent"
gem "activesupport", require: false   # String#squish for translation parsing

# Pure-Ruby PDF reader: link annotations and positioned text runs from the
# Technical Documents Catalogue (TechnicalCatalogue).
gem "pdf-reader", "~> 2.12"

group :development, :test do
  gem "rspec", "~> 3.13"
  gem "webmock"
end
