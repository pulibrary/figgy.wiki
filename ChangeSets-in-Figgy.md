ChangeSets in Figgy are used to control how metadata gets attached to a resource. They control which workflow is used, which properties can be written to in a given scenario, and which fields display in a form. A single model may have multiple ChangeSets if there are multiple forms that go into a single model, as is the case for `ScannedResourceChangeSet` and `SimpleResourceChangeSet`.

## Getting a ChangeSet from a Resource

`DynamicChangeSet` will always return the appropriate `ChangeSet` for an item loaded from a database.

```ruby
resource = query_service.find_by(id: id)
change_set = DynamicChangeSet.new(resource)
```

## Multiple ChangeSets for one model

`ScannedResourceChangeSet` and `SimpleResourceChangeSet` both point to `ScannedResource`, the difference being which workflow is used and the fact that `ScannedResourceChangeSet` imports metadata, while there must be a form for `SimpleResourceChangeSet`.

When a `ScannedResource` is saved with a `SimpleResourceChangeSet` it sets the `change_set` property to equal "simple".

### Routing

```ruby
  resources :scanned_resources do
    collection do
      get "new/:change_set", to: "scanned_resources#new"
    end
  end
```

### Controller Support for Multiple ChangeSets

```ruby
class ScannedResourcesController < BaseResourceController
# ...
  def change_set_class
    if params[:change_set] == "simple" || (resource_params && resource_params[:change_set] == "simple")
      SimpleResourceChangeSet
    else
      self.class.change_set_class
    end
  end
# ...
end
```