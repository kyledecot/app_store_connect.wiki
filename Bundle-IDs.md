### Listing

```ruby
app_store_connect = AppStoreConnect::Client.new

app_store_connect.bundle_ids # => { "data" => [] }
```

### Deleting

```ruby 
app_store_connect = AppStoreConnect::Client.new
bundle_id = ...

app_store_connect.delete_bundle_id(id: bundle_id) # => true
```