Hyku Knapsack “decorators” are light-weight Ruby files that monkey-patch, extend, or override behavior in Hyku and its dependencies without touching the upstream code.  Done well, they let you keep your custom logic in your knapsack while making future Hyku upgrades easy.

Below is a living set of best-practice guidelines you can drop into the project wiki. They are informed by how Hyku Knapsack autoloads any file whose name ends in `_decorator.rb`. For illustrative examples, see both:
This repository’s [app/services/hyrax/simple_schema_loader_decorator.rb](https://github.com/samvera-labs/hyku_knapsack/blob/main/app/services/hyrax/simple_schema_loader_decorator.rb) (which overrides Hyrax), and
Hyku’s own [app/controllers/concerns/blacklight/controller_decorator.rb](https://github.com/samvera/hyku/blob/v6.2.0.rc1/app/controllers/concerns/blacklight/controller_decorator.rb) (which overrides blacklight).

--------------------------------------------------
Decorators & Overrides – Best Practices
--------------------------------------------------

1.  File naming & location  
    • Name the file `<something>_decorator.rb`.  
    • Put it in the *same* logical folder you would expect in the upstream app or gem.  
       Example: To patch `Hyrax::SimpleSchemaLoader` (defined in
       `hyrax/app/services/hyrax/simple_schema_loader.rb`) place the decorator at  
       `app/services/hyrax/simple_schema_loader_decorator.rb`.  
    • Keep one logical patch per file—don’t mix unrelated overrides.

2. Required “OVERRIDE” header comment  
   Start every decorator with an explicit header so anyone can see at a glance why it exists
   and when it can be removed.

   ```ruby
   # frozen_string_literal: true
   #
   # OVERRIDE Hyrax v5.0.0  – extend config_search_paths so Knapsack-level
   #                         metadata YAML files in config/metadata/*.yaml
   #                         are discovered.
   # Remove when: Hyrax supports specifying additional search paths downstream.
   ```

   Tips:  
   • Prefix with “OVERRIDE” for easy grep.  
   • Name the *component and version* the patch is based on.  
   • Give a concise reason (1–2 lines).  
   • Optionally link to an upstream issue/PR and note the removal condition.

3. Use module + `prepend` to keep patches clean  

   ```ruby
   module Hyrax
     module SimpleSchemaLoaderDecorator
       def config_search_paths
         super + [HykuKnapsack::Engine.root]  # add our extra path
       end
     end
   end

   Hyrax::SimpleSchemaLoader.prepend(Hyrax::SimpleSchemaLoaderDecorator)
   ```

   Why `prepend`?  
   • It is clearer than alias-method-chain.  
   • Multiple decorators on the same class compose predictably.

4. Keep the change set minimal  
   • Re-open only the method(s) you need.  
   • Call `super` so you inherit future upstream improvements.  
   • If the decorator grows beyond ~40 lines, consider contributing it upstream instead.

5. Guard against version drift  
   • If upstream changes a method signature, your tests will fail—good! fix it ASAP.  
   • For optional params, use `*args, **kwargs` or `respond_to?` checks to avoid hard crashes.

6. Document in CHANGELOG  
   Log each new decorator: file path, component patched, short reason.

7. Write tests  
   • Unit-test the overridden behavior.  
   • Add an integration spec that exercises the affected user flow.

8. Review decorators on every upgrade  
   Grep for `OVERRIDE` or list files matching `*_decorator.rb`. For each:  
   • Is the upstream release now doing the same thing? Delete the decorator and its tests.  
   • If not, bump the header comment to the new baseline version you verified against.

9. Prefer contributing upstream  
   The best decorator is one you can delete later. If it fixes a bug or adds
   broadly useful functionality, open an upstream pull request and reference it
   in the header.

--------------------------------------------------
Quick Checklist for Each New Decorator
--------------------------------------------------

☑ File ends with `_decorator.rb` and mirrors upstream path  
☑ Has an “OVERRIDE” header (component, version, reason, removal note)  
☑ Uses `prepend` (or `include`) explicitly  
☑ Minimal change; calls `super` where possible  
☑ Specs added/updated  
☑ CHANGELOG entry written  

Following these practices keeps your Knapsack overrides discoverable, testable, and easy to prune as Hyku and its gems evolve.