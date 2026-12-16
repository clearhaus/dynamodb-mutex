FROM ruby:3.4-trixie

RUN gem install bundler -v '~> 4.1.0'

WORKDIR /tmp
COPY . /tmp

# Java is for DynamoDB Local, which the specs download and run.
RUN apt-get update && \
    apt-get install -y --no-install-recommends openjdk-21-jre-headless && \
    bundle install && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
