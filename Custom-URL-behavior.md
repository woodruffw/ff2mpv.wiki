Depending on how you use `ff2mpv` and `mpv`, you may find that you need to add custom behavior for certain domains and URL patterns. For example, you might want to:

* Add HTTP Basic credentials to a URL
* Transform a URL to match your locality

For simplicity's sake, `ff2mpv` does **not** support URL modification within the add-on itself, and probably never will. 

However, with a little bit of Ruby (or Python), you can accomplish the same thing within the native client: just test the `url` variable against whatever conditions you require. 

For example, here's how you could add some sort of authentication to a URL whose host is `example.com` with the Ruby native client:

```ruby
if URI(url).hostname == "example.com"
  url = add_auth url
end
```

Note, however, that `url` is **not** guaranteed to be a well-formatted URI -- it can be *anything* selected by the user in the browser. 


