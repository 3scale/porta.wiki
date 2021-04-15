# How to enable text search in Porta?
In order to use search bars in the Porta, you need to have running `sidekiq` and `thinking sphinx`.

Run Thinking sphinx with:
```shell
bundle exec rake ts:configure ts:start
```

Run sidekiq with:
```shell
bundle exec sidekiq
```