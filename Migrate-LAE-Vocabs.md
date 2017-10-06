```ruby
RAILS_ENV=staging CSV=tmp/lae_subjects.csv NAME="LAE Subjects" CATEGORY=category LABEL=subject URI=uri bundle exec rake vocab:load
RAILS_ENV=staging CSV=tmp/iso639-1.csv NAME="Languages" bundle exec rake vocab:load
RAILS_ENV=staging CSV=tmp/lae_areas.csv NAME="LAE Geographic Origin" bundle exec rake vocab:load
RAILS_ENV=staging CSV=tmp/lae_genres.csv NAME="LAE Genre" LABEL=pul_label bundle exec rake vocab:load
```