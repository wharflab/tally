# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183
FROM ruby:3.3-slim@sha256:89e2d7168046c53f3bab819f80c5a5cfa6d93443f1b3fb0c745c39fe01ae7bdf AS build
WORKDIR /rails
COPY Gemfile Gemfile.lock ./
RUN bundle install
COPY . .
RUN bin/rails assets:precompile

FROM ruby:3.3-slim@sha256:89e2d7168046c53f3bab819f80c5a5cfa6d93443f1b3fb0c745c39fe01ae7bdf AS production
WORKDIR /rails
COPY --from=build /rails /rails
CMD ["bin/rails", "server"]
