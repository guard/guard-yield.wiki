Welcome to the guard-yield wiki!

Feel free to share your own `Guard::Yield` tips and examples.

### Simple "Guard-RuboCop" example

For starters, here's a quick ad-hoc "Guard Plugin" based on a single method (proc):

```ruby
misc_guard = proc do |_guard, _command, files|
  puts `rubocop --color #{Array(files).join}`
end

cmds = %i(start run_all run_on_additions run_on_modifications)
guard :yield, Hash[cmds.zip([misc_guard] * 4)] do
  watch(/.+\.rb$/)
end
```

Some general tips/caveats:

- handling `:reload` doesn't make sense (nowadays guard "reloads" by exiting and starting again)
- `:run_on_changes is just a deprecated way of supporting run_on_additions + run_on_modifications + run_on_removals
- `run_all` doesn't receive files (you have to find them manually)
- `start - same as run_all - doesn't receive any files


