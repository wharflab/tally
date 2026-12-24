# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183
FROM ruby:3.3-slim@sha256:235852a5d3529a82660db16a96a8fb0360674bda461c2a031ade70a390da2039 AS build
WORKDIR /rails
COPY Gemfile Gemfile.lock ./
RUN bundle install
COPY . .
RUN bin/rails assets:precompile

FROM ruby:3.3-slim@sha256:235852a5d3529a82660db16a96a8fb0360674bda461c2a031ade70a390da2039 AS production
WORKDIR /rails
COPY --from=build /rails /rails
CMD ["bin/rails", "server"]
