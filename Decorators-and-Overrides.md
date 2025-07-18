The Hyku Knapsack pattern allows you to override or extend upstream behavior from Hyku and its gems without forking the code. This is done through two primary mechanisms: Ruby "decorators" for code, and path-based overrides for view templates. Done well, this approach lets you keep your custom logic isolated in your knapsack, making future Hyku upgrades significantly easier.

Below is a living set of best-practice guidelines you can drop into the project wiki. They are informed by Rails conventions for load paths and Hyku Knapsack's custom autoloading for files ending in `_decorator.rb`. For illustrative examples, see both:

*   This repository’s [`app/services/hyrax/simple_schema_loader_decorator.rb`](https://github.com/samvera-labs/hyku_knapsack/blob/main/app/services/hyrax/simple_schema_loader_decorator.rb) (which overrides Hyrax), and
*   Hyku’s own [`app/controllers/concerns/blacklight/controller_decorator.rb`](https://github.com/samvera/hyku/blob/v6.2.0.rc1/app/controllers/concerns/blacklight/controller_decorator.rb) (which overrides Blacklight).

--------------------------------------------------
### Best Practices for Ruby Decorators
--------------------------------------------------

1.  **File naming & location**
    *   Name the file `<something>_decorator.rb`.
    *   Put it in the *same* logical folder you would expect in the upstream app or gem.
        *   **Example**: To patch `Hyrax::SimpleSchemaLoader` (defined in `hyrax/app/services/hyrax/simple_schema_loader.rb`), place the decorator at `app/services/hyrax/simple_schema_loader_decorator.rb`.
    *   Keep one logical patch per file—don’t mix unrelated overrides.

2.  **Required “OVERRIDE” header comment**
    Start every decorator with an explicit header so anyone can see at a glance why it exists and when it can be removed.

    ```ruby
    # frozen_string_literal: true
    #
    # OVERRIDE Hyrax v5.0.0  – extend config_search_paths so Knapsack-level
    #                         metadata YAML files in config/metadata/*.yaml
    #                         are discovered.
    # Remove when: Hyrax supports specifying additional search paths downstream.
    ```

    *   **Tips**: Prefix with “OVERRIDE”, name the component and version, give a concise reason, and note removal criteria.

3.  **Use `module` + `prepend` to keep patches clean**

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
    `prepend` is clearer than `alias_method_chain` and composes predictably with multiple patches.

4.  **Keep the change set minimal**
    *   Re-open only the method(s) you need.
    *   Call `super` so you inherit future upstream improvements.
    *   If the decorator grows beyond ~40 lines, consider contributing it upstream instead.

5.  **Guard against version drift & write tests**
    *   If upstream changes a method signature, your tests should fail—good! Fix it ASAP.
    *   Unit-test the overridden behavior and add an integration spec that exercises the affected user flow.

6.  **Review decorators on every upgrade & prefer contributing upstream**
    *   The best decorator is one you can delete. Grep for `OVERRIDE` during upgrades to see which patches can be removed. If a change is broadly useful, open a pull request against the upstream project and reference it in your header.

--------------------------------------------------
### Best Practices for View Overrides
--------------------------------------------------

Overriding views (templates) works differently. Instead of decorators, you rely on Rails' path precedence: any view file in the Knapsack will be used instead of a file with the same name and path in Hyku.

1.  **File Location is Key**
    To override a view, create a file with the **exact same path and name** inside the Knapsack's `app/views/` directory.

    *   **Example**: To change the Hyku dashboard header, you would:
        1.  Locate the original file at `hyrax-webapp/app/views/hyrax/dashboard/_header.html.erb`.
        2.  Create a new file in your Knapsack at `app/views/hyrax/dashboard/_header.html.erb`.
        3.  Copy the contents of the original file into your new file and then modify it.

2.  **Use Override Comments**
    Just like with Ruby files, view overrides *must* have a comment at the top explaining why they exist. Since these are `.erb` files, use ERB-style comments. It is also a good practice to bracket your specific changes.

    *   **Example from Hyku overriding Blacklight**: Hyku itself uses this pattern. See [`hyrax-webapp/app/views/advanced/_advanced_search_help.html.erb`](https://github.com/samvera/hyku/blob/v6.2.0.rc1/app/views/advanced/_advanced_search_help.html.erb):

    ```erb
    <%# OVERRIDE Blacklight Advanced Search v7.0.0 to add Search by date %>
    <div class='card card-default'>
      <div class="card-body">
        <h4 class="card-title">Search tips</h4>
        <ul class="advanced-help">
          <li>Select "match all" to require all fields.</li>
          <%# OVERRIDE begin %>
          <li>Search by date with format: YYYYMMDD, YYYYMM or YYYY. Do not use "-", "/", or any other special characters.</li>
          <%# OVERRIDE end %>
          <li>Use quotation marks to search as a phrase.</li>
          ...
        </ul>
      </div>
    </div>
    ```

--------------------------------------------------
### Quick Checklists for Overrides
--------------------------------------------------

**For Ruby (`_decorator.rb`) Files:**
* ☑ File ends with `_decorator.rb` and mirrors upstream path.
* ☑ Has an `# OVERRIDE` header (component, version, reason).
* ☑ Uses `prepend` (or `include`) explicitly.
* ☑ Minimal change; calls `super` where possible.
* ☑ Specs added/updated.
* ☑ CHANGELOG entry written.

**For View (`.erb`) Files:**
* ☑ File is placed at the exact same path as the upstream view.
* ☑ Starts with an `<%# OVERRIDE ... %>` header comment.
* ☑ Changes are bracketed with `<%# OVERRIDE begin/end %>` where practical.
* ☑ CHANGELOG entry written.