FROM harbor.k8s.temple.edu/library/ruby:4.0-alpine

WORKDIR /app

COPY . .

USER 0

ARG RAILS_ENV=production

RUN apk add -U --no-cache \
      bash=5.3.9-r2 \
      tzdata=2026f-r0 \
      postgresql17-client=17.12-r1 \
      gcompat=1.1.0-r5 \
      libxslt=1.1.43-r4 \
      libstdc++=15.2.0-r5 && \
    apk add -U --no-cache --virtual build-dependencies \
      build-base=0.5-r4 \
      git=2.56.1-r0 \
      yaml-dev=0.2.7-r0 \
      postgresql17-dev=17.12-r1 \
      libxslt-dev=1.1.43-r4 && \
    bundle config set --local without "development test" && \
    bundle install --jobs=8 && \
    find "$GEM_HOME" -name Gemfile.lock -exec rm "{}" \; && \
    rm -rf tmp/* && \
    apk del build-dependencies && \
    rm -rf /var/cache/apk/ && \
    mkdir -p /secure-tmp && chmod 700 /secure-tmp && \
    mkdir -p /secure-tmp/log && chmod 700 /secure-tmp/log

USER 65534:65534

ENTRYPOINT [".docker/app/entrypoint.sh"]
EXPOSE 3000

CMD ["rails", "server", "-b", "0.0.0.0"]
