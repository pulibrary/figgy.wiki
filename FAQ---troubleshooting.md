= Q: I see `ArgumentError: A copy of PlumCharacterizationService has been removed from the module tree but is still active!` on failed jobs in sidekiq

This is a code reloading problem. Restart sidekiq to resolve it.