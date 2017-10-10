## Sidekiq

Q: Sidekiq jobs fail with `ArgumentError: A copy of PlumCharacterizationService has been removed from the module tree but is still active!`.

A: This is a code reloading problem. Restart sidekiq to resolve it.