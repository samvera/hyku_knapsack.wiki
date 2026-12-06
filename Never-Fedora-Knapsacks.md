A Never Fedora knapsack runs Hyku with Wings off: every work, collection, admin set and file set is stored through Valkyrie in Postgres, files go to disk storage, and no Fedora container runs. It suits a new installation with no Fedora-era data. An installation migrating from Fedora has to re-save every record through Valkyrie before it can turn Fedora off, and is not covered here.

[UTK's knapsack](https://github.com/notch8/utk_knapsack) is a working example of this setup.

## 1. Turn Wings off

Set these on every app service (web, worker, check_volumes and initialize_app):

| Setting | Value | Effect |
|---|---|---|
| `HYRAX_SKIP_WINGS` | `true` | Turns Wings off. This is the setting Hyrax reads. |
| `DISABLE_WINGS` | `true` | Read only by the spec helpers; set to match. |
| `HYRAX_SKIP_FREYJA` | `false` | Hyrax still loads the Freyja library; with Wings off, Hyku uses the plain Postgres adapter. |
| `HYRAX_SKIP_FRIGG` | `true` | Hyrax does not load Frigg, its Fedora-backed metadata adapter. |
| `VALKYRIE_TRANSITION` | `false` | Turns off Freyja's migrate-on-save. It has no other effect with Wings off. |

Hyku's `hyrax-webapp/docker-compose.override-nofcrepo4.yml` carries the same values, but only for web and worker, and the `fcrepo` service still starts. In a knapsack, put the settings in the base `docker-compose.yml` instead, in the shared `x-app` environment list. CI's shared workflow runs a bare `docker compose`, which reads no override file, so settings in an override never reach the specs.

In the same file:

- Remove the `fcrepo` service and its volume.
- Give `web`, `worker` and `initialize_app` a `depends_on: !override` that lists their dependencies without `fcrepo`. `extends` merges Hyku's `depends_on` lists, which name `fcrepo`, so without `!override` compose refuses to start. For example:

  ```yaml
  initialize_app:
    extends:
      file: hyrax-webapp/docker-compose.yml
      service: initialize_app
    depends_on: !override
      db: {condition: service_started}
      solr: {condition: service_healthy}
      redis: {condition: service_started}
  ```

Then delete the knapsack's own `docker-compose.override-nofcrepo4.yml`, which the template ships for trying Wings off on a Fedora knapsack. With the settings in the base file it has nothing left to do, and keeping it suggests Wings off is optional.

Check the knapsack's `spec/rails_helper.rb` too. If it sets `ENV['VALKYRIE_TRANSITION'] = 'true'`, change it to `||=`, so the specs keep the `false` from compose.

Deployments need the same: the five settings in the deploy values, the Fedora subchart disabled (`fcrepo.enabled: false`), and no `FCREPO_*` settings or external Fedora host.

## 2. Turn on flexible metadata

Set `HYRAX_FLEXIBLE=true` in the same environment list. Work forms then take their fields from each tenant's metadata profile. Decide this before the first import: switching later means reseeding every tenant's profile.

## 3. Choose your models

Hyku's stock models (`GenericWorkResource`, `ImageResource`, `CollectionResource`, `AdminSetResource` and the rest) work with Wings off. They exist to migrate Fedora-era data, though, and it shows:

- They are stored under their own names but indexed and routed under the old ActiveFedora names (a Generic Work is `GenericWorkResource` in Postgres and `GenericWork` in Solr), and Hyku builds their routes from the ActiveFedora classes, so those classes must still load. See `hyrax-webapp/config/initializers/wings.rb`.
- They cannot be subclassed: Hyku attaches the legacy names to each stock class, and a subclass inherits them.

A Never Fedora knapsack can stay on the stock models, but its own models index and route under their own names, are unaffected when Hyrax removes ActiveFedora and Hyku retires that mapping, and can be customized directly.

**Naming.** A model's name must not end in `Resource` and must not reuse a Hyku model's name. Hyku, Hyrax and Bulkrax assume a `Resource` suffix marks a Valkyrie twin of an ActiveFedora model, and strip or add it in places.

## 4. Work types

Generate each work type with the knapsack's generator, from the knapsack root:

```bash
bundle exec rails generate hyku_knapsack:work_resource Thing --flexible
```

Use this generator, not `hyrax:work_resource`: it writes into the knapsack instead of the submodule. `--flexible` skips the static schema YAML. Commit its output before editing it, so later changes are reviewable on their own.

Then:

1. Add the class name to `knapsack_additions` in `config/initializers/2flexible_knapsack.rb`, so Hyrax treats it as flexible.
2. Give it a class entry in the metadata profile, and make the properties it needs `available_on` it. Reseed the profile for existing tenants.
3. Check its registration in `config/initializers/hyrax.rb`. To offer only the knapsack's own types, clear Hyku's registrations before registering yours; see [UTK's `hyrax.rb`](https://github.com/notch8/utk_knapsack/blob/main/config/initializers/hyrax.rb).

## 5. Admin set and collection

Neither has a generator. Each needs a model, a form and an indexer, named after the model: Hyrax looks up `"#{model}Form"` and `"#{model}Indexer"`. UTK's [`AdminControl`](https://github.com/notch8/utk_knapsack/blob/main/app/models/admin_control.rb) and [`DigitalCollection`](https://github.com/notch8/utk_knapsack/blob/main/app/models/digital_collection.rb), with their forms and indexers, are a complete pair to start from. In outline:

```ruby
class AdminControl < Hyrax::AdministrativeSet
  include Hyrax::ArResource
  include Hyrax::Permissions::Readable
  include WithPermissionTemplateShim
  # member_of, member_collection_ids
end

class DigitalCollection < Hyrax::PcdmCollection
  include Hyrax::ArResource
  include Hyrax::Permissions::Readable
  include WithPermissionTemplateShim
  # members_of, member_collection_ids, collection_type
end
```

Point Hyrax at them in `config/initializers/hyrax.rb`, in a `Hyrax.config` block at the top of the file, **not** inside `after_initialize`:

```ruby
Hyrax.config do |config|
  config.collection_model = 'DigitalCollection'
  config.admin_set_model = 'AdminControl'
end
```

Hyrax's controllers hand these to CanCan when their classes load. The collection controllers load before `after_initialize` runs in every environment, and the admin sets controller does under eager loading, as in production. A value set in `after_initialize` arrives too late, and new records are built as Hyku's class.

If the knapsack's `spec/rails_helper.rb` sets `Hyrax.config.admin_set_model` or `collection_model`, remove those lines: they run after the initializers and put Hyku's classes back for every spec.

Add both names to `knapsack_additions` and to the metadata profile, as for a work type.

## 6. Check it

From a shell in the web container:

```ruby
# bundle exec rails runner from /app/samvera/hyrax-webapp
puts Hyrax.config.disable_wings                     # true
puts Valkyrie.config.metadata_adapter.class         # Valkyrie::Persistence::Postgres::MetadataAdapter
puts defined?(Wings::ActiveFedoraConverter).inspect # nil
puts Hyrax.config.flexible?                         # true
```

Then deposit a work with a file and confirm the original file and its derivatives are on disk, the ingest, characterization and derivative jobs finished, and the work page shows the file in the viewer.
