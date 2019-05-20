## Summary

* [Dependencies](#dependencies)
* [Cron Job Format](#cron-job-format)
* [How to setup](#how-to-setup)
  * [Server side](#server-side)
  * [Client side](#client-side)
* [Error Handling](#error-handling)

## Dependencies

Sidekiq uses `redis` as its persistence layer. In your development environment add it to `docker-compose.yml`:
```yaml
version: '3'
services:
  redis:
    image: redis:5
    ports:
      - '6379:6379'
```
You can check here all files needed to run Sidekiq properly:
- [config/cronjobs.yml](https://github.com/rasouza/API_boilerplate/blob/ruby/config/cronjobs.yml)
- [config/initializers/sidekiq.rb](https://github.com/rasouza/API_boilerplate/blob/ruby/config/initializers/sidekiq.rb)
- [app/workers/date_cron.rb](https://github.com/rasouza/API_boilerplate/blob/ruby/app/workers/date_cron.rb)
- [app/workers/middlewares/recover.rb](https://github.com/rasouza/API_boilerplate/blob/ruby/app/workers/middlewares/recover.rb)

## Cron Job format
Create a YAML with your Cron Job definitions (`config/cronjobs.yml`)
```yaml
date_job:
  cron: "0 */5 * * *" # /etc/crontab format
  class: "Cron::Date"

timestamp_job:
  cron: "* * * * *"
  class: "Cron::Timestamp"
  args:
    - "test.txt"
```
Then define its implementation
```ruby
module Cron
  class Date
    include Sidekiq::Worker
    JOB_NAME = 'date_job'

    def perform
      # do some stuff...
    end
  end
end
```

## How to setup

Add these two gems into `Gemfile`:
```ruby
gem 'sidekiq'
gem 'sidekiq-cron'
```

Sidekiq has to be setup both on **client-side** and **server-side**

### Server side

Here's where you consume jobs on `redis` and where you load workers:
```ruby
Sidekiq.configure_server do |config|
  config.redis = { url: 'redis://REDIS_HOST:6379' }
  if File.exist?('config/cronjobs.yml') && Sidekiq.server?
    Sidekiq::Cron::Job.load_from_hash YAML.load_file('config/cronjobs.yml')
  end
```
Then run `bin/sidekiq` process:
```shell
$ bin/sidekiq
```

### Client side

Client must only connect to `redis` so it can store jobs
```ruby
Sidekiq.configure_client do |config|
  config.redis = { url: 'redis://REDIS_HOST:6379' }
end
```

## Error Handling
By default, Sidekiq will retry jobs using [Exponential Back-off](https://github.com/mperham/sidekiq/wiki/Error-Handling#automatic-job-retry) approach, although it never stops to spawn new jobs even if it fails. In order to improve error handling we must tell Sidekiq to stop spawning new jobs until it recovers from the last error (a.k.a circuit breaker pattern).

Add it to `configure_server`
```ruby
Sidekiq.configure_server do |config|
  config.redis = { url: 'redis://REDIS_HOST:6379' }

  config.error_handlers << Proc.new do |exception,context|
    job_context = context[:job].with_indifferent_access
    job = Object.const_get(job_context[:class])::JOB_NAME
    Sidekiq::Cron::Job.find(job).disable!
  end

  config.server_middleware do |chain|
    chain.add Cron::Middlewares::Recover
  end

  if File.exist?('config/cronjobs.yml') && Sidekiq.server?
    Sidekiq::Cron::Job.load_from_hash YAML.load_file('config/cronjobs.yml')
  end
```

And add this middleware to your project
```ruby

module Cron
  module Middlewares
    class Recover

      STATUS_ENABLED = 'enabled'
      STATUS_DISABLED = 'disabled'

      def call(worker, job_context, queue)
        yield

        is_retry = job_context.with_indifferent_access.key?(:retry_count)
        job = Sidekiq::Cron::Job.find(worker.class::JOB_NAME)

        job.enable! if job.status == STATUS_DISABLED && is_retry
      end
    end
  end
end
```