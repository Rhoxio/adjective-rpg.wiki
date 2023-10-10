This is the file where I plan out pieces of the build. It's mainly a place where I can write what I need to while planning things out. 

## NEW MIGRATIONS PLAN

**The idea for this is to provide good default functionality, but trust them to edit the migration tables as they need to. Not having to homebrew the migrations would be enough utility to get value from it.**

I should really be setting this up like Devise. They use a method in the class body that essentially allows them to set the loaded modules for the class.

This means that I do NOT want to use static classes. EVERYTHING should be includable behavior and be in a module. I will have to rely on them to inherit from AR, so that's out of my hair completely if I set this up correctly.

I assume I can set up a load path and inflect which models have which modules included. I can set default load path to `app/models` unless otherwise specified in the config block/file. This also means that I don't have to care about AR versions specifically - I should be able to get the version like Devise does. 

They get the `devise` method hack by doing this:
```
require 'orm_adapter/adapters/active_record'

ActiveSupport.on_load(:active_record) do
  extend Devise::Models
end
```

They have to do this because they also need to include Warden. I don't think I need to do that explicitly and can probably just add a method called `adjective` to `Object` itself. Since I don't want to rely on AR, this seems somewhat reasonable. I don't think there'll be a namespace collision or anything. With this, I should be able to easily see which classes need attributes to be generated for them using inflection.

The extend will hold a reference to the `Adjective.configuration` object and will only expose a method called `#adjective`. This will just auto-load the modules it needs from Adjective much like Devise. I can also probably set up a data store here that inflects backwards and simply stores what Models contain which Modules. 

I would still need to set up a load directory, as references to the models would be independent from rake tasks in runtime. It's really a matter of having the data be read in the rake task or having it stored when modules get included. I assume the metadata in the lib itself would be more useful later, so if I can hook it out on inclusion, good!

In order to have it work without AR, I do need to have the instance variables and the correct getters/setters run if `use_active_record` is set to `false`. I think I can case this out and require them to use `init_modulename` to set this up and build the correct instance variables and load the correct data in. This means that the base modules don't need the `init_modulename` method.

This means a few things:
  1. I really do need to set up a test Rails app. I can test in there with simple Ruby classes as well as AR-inherited classes. 
  2. I need to rip out the config nasty that I was setting up. I can follow a similar scheme for my migration generation, but it'll be more a matter of loading and inflecting that just reading a config file for stuff.
  3. I need to ensure that when a module is loaded with `use_active_record` set to `false`, it sets the instance variables and attr_accessor stuff needed. I can get rid of `class_eval` shit if I do this, I think. If there are associations of any kind, I need to ensure that the array values line up correctly. Consideration for specific use-cases is important here, but most of the time I can just use arrays.

---

It actually seems like load order is going to matter here. ActiveRecord assumes the table will exist before it will let me make an instance of a model that inherits from it. This makes sense... but it does throw a wrench in the being able to call a method in the method body. I have to do static definitions. This means that I might just consider grouping things together in 'packages'. It's less magic this way anyway, so I think it's fine.

I can see why devise just has you use generators now. It looks like I just may have to go the generator route to be honest. The main problem is that I wanted to inflect, but the act of loading a class triggers the AR shit that looks for the DB table and infers from it - throwing the table not defined stuff. I don't want to override/catch this as it would cause issues and break functionality on ARs side, so it looks like creating a Rails generator is by best bet. 

I feel like this is too bad, because it's just a quirk of the AR load not having a hook or block. I understand why they don't want it open because people will abuse it, but damn man. The inflexibility hurts a little.

Generators it is. I need to come up with a generator schema now.

It looks like something like this will work:
```
class CustomListGeneratorGenerator < Rails::Generators::Base
  argument :items, type: :array, default: [], banner: 'item1 item2 ...'

  def generate_items
    items.each do |item|
      puts "Generating #{item}..."
      # Add your generator logic here for each item
    end
  end
end
```

I can just use index 0 for the class name, and the other ones after are the modules you want/have included and need columns for.

#### Ar/Rails Considerations
`use_active_record` is different from having rails installed. `use_active_record` can be used without Rails. This means that further delegation in the config file is a necessity.

This also means that I need to legit set up another testable app that doesn't include rails functionality - or at the very least doesn't collide with Rails in ANY WAY. This might be a problem, as the Gemspec is what defines the Bundle file. I might need to have specific environments get loaded through separate spec_helpers or something. I think the best way to do this is to just have a `rails_helper` that are only included in the relevant test files themselves. I can load the default stuff in the other test suite and it should keep Rails away from that environment. This also means that two test dbs will need to be present. Complications - yay! I just want to support all 3 types... no AR/Rails, AR Only, and Rails. 

I think abstracting away from using specific Rails generators might be a good idea. They are too context-specific, but damn would it be nice to have the array arguments. I don't want to homebrew a CLI, so maybe the solution is to just have them set ENV variables in standard rake tasks? 

I ended up going with Thor tasks. They make it a lot easier to accept multiple flags and arguments, and I think they will work by default. I need to check and see if gem inclusion is enough or if I truly need to load the whole ENV in the Thorfile first. It could be a matter of creating the config and then using that path as the include path in the Thorfile that gets generated? I'm not exactly sure. I need to tinker with it. 

---
JFC why can't Thor just be simple. GPT suggested something like this:
```
I understand your concern. If you'd like to avoid generating a separate Thorfile for your gem's tasks, you can try the following approach:

In your gem's lib/adjective.rb file, after defining the Adjective module and its configuration, load your Thor tasks:
ruby
Copy code
# lib/adjective.rb

# ... (other code)

# Load the Thor tasks when the gem is required
Dir[File.join(File.dirname(__FILE__), 'adjective', 'tasks', '**', '*.thor')].each do |thor_file|
  require thor_file
end
Then, in your main application or where you want to use the Thor tasks, you can require your gem and directly use the tasks:
ruby
Copy code
# application.rb or wherever you want to use the tasks

require 'adjective'

# Now you can directly use the Thor tasks without generating a separate Thorfile
This approach doesn't require generating a separate Thorfile because the tasks are loaded directly from your gem's lib/adjective/tasks directory. The key is to load the tasks when the gem itself is required, as shown in the first code snippet.

By doing this, you'll have a cleaner way to include and use the Thor tasks from your gem without the need for an additional Thorfile specific to the gem tasks.

```

The class namespacing messes up how I need to load the config file, but using a Thorfile has it work just fine. IDK why a require relative isn't doing the same EXACT thing in the thorfile as it's doing in the .thor file. Who knows? 

Might just have it generate the damn Thorfile for them. But I'm not sure if the `require 'adjective'` line will do the same thing as `require_relative`.

---
I ended up going with standard Rake Tasks. This removed a dependency on Thor and allows the end-user to just copy-paste the task settings into a standard Rakefile instead of having to have a task to create the Thorfile with a Rake task and/or having to create the file manually. This just seemed like a much better idea and didn't really cause any more dev overhead since the number of tasks is low. 

I also added in better error handling/messaging. It's not abstracted out into a class and is all hard-coded in the tasks for now, but it does provide me with a starting point. It's just about time to start working on the actual functionality now. I just need to write tests to ensure that later changes don't break things. 

#### I DITCHED THOR AND WENT WITH PLAIN RAKE TASKS
This is just so much more portable and didn't require installation backflips. 
---

## Module Ideation

### Imbibable
This one was relatively simple to put together. I was able to abstract everything I needed somewhat easily using ClassMethods and ModuleMethods respectively. The logic for experience and the required optional exception thinking was mostly taken care of by me from 4 years ago in the old Adjective repo - so go me! Fully tested in Rails and non-rails envs as it stands. The trickiest thing was setting up Rails exceptions for setting aliases, but it wasn't that big of a deal. I used something like this:
```
if defined?(Rails) && Adjective.configuration.use_rails
  self.class.send(:alias_attribute, :experience, :total_experience)
else
  self.class.send(:alias_method, :experience, :total_experience)
  self.class.send(:alias_method, :experience=, :total_experience=)
end
```

I need to alias the attribute so AR/Rails knew what to do with the getter/setters. This solution should work fine unless I need to drastically change the configs.

### Resourcable/Vulnerable
I come to a crossroads with this module both from a technical and semantic standpoint. Do I simply write the Resourcable module and have it implement Vulnerable, or do I abstract Vulnerable into its own module? 

My developer brain goes, "the functionality is essentially the same, so just write Resourcable and extend Vulnerable with it and use the utility methods in there so you don't have duplication". 

My semantics brain goes, "it should be explicitly a defined module due to the hidden complexity of hitpoint values and will probably end up fucking up the migrations or making them much harder to use in this context". 

It's another situation where I hate AR for not letting me hook into shit BEFORE it goes to look at the tables and intuit the attributes from them, because catching the error is just not the right answer. I really wish they didn't make you inherit from it even thought I do get why it makes sense from a code execution and initialization standpoint. Please give me a block or something Rails devs. I can't promise it won't be abused by everyone, but I can promise that I'd use it responsibly. 

Wait... it won't fuck up the migrations! I can still have the base module defined and work with the module methods. 

If this is the case, then I can just use Resourcable as the base set of functionality and make sure it's declared in the correct part of the class. I can just have it pass its block arguments down (I think...) and that should solve the block scoping issue. I can do it this way and literally just extend it.

Ok, thats the plan. Now, how am I going to design the data schema to support a wide range of operations? 

#### Resourcable Considerations

This module is meant to basically handle logic for explicit ranges of values. A good example of this might be Rage, Combo Points, or Mana. They all deal with a top-end (full) and bottom-end (empty) value and would need percentage calculations and things of that nature.

I think this needs to be a module that gets included on a child class and provides easy access to the eigenclass. It comes down to having to configure a bunch of stuff in class initialization or leaving the class itself encapsulated, so I think the child class piece makes a lot more sense. 

Can do something so `character.mana.max?` still works. This makes it so I have to basically set it up so the class... somehow works with and without AR? This can probably be done with the same strategy used in Imbibable. 

I am going to have to trust the user to set their instance variables if they don't use Rails/AR/ORM stuff. This seems flexible enough to work.  In fact, the more I think about it, the more I feel like it's the only sensible way to approach it. Otherwise, you end up with context and load order dependencies which would just break everything.

**Modular without child or eigen dependencies does fit. Going with the child class object instance approach.**

I can follow one of two initial paths here: typed strong defaults or loose flexible inputs and naming. Both will eventually have to exist. I think starting off with generalized terms is probably a good starting point. I can always inflect from the eigenclass and generate name-specific methods if I need to. 

Some examples of data and methods might be:
```
current_value
max_value
min_value 

percentage
max?
min?
remaining
to_full

overflow/underflow checks...
# utility with hooks to prevent over/under
add
subtract
```

This is a good starting point. I'll go with this and iterate from here. 

The basis for the module was simple enough. There's more details about the end-result in the actual docs for it.

### Statusable & Applicable

Reflecting upon this, I came to the conclusion that I will need the base module to extend the class that is the actual Status and another module to extend the behavior of the eigenclass. 

Applicable is the module that holds the data (an array) that the Statusable classes will be contained in. This is important, as there needs to be an instance-level access point to be passed into the Statusable module itself to ensure that the correct statuses are selected and worked with.

This functionality needs to be fundamentally separated from other modules, and the temptation to integrate it using DSL with Temporable is there. It's not wholly justified however, as statuses can be eternal buffs or 'hidden' values depending on implementation. Sure, having the status provide the ability to be affected by 'tick' functionality is important, but the fact remains that Temporable also needs to handle data in a completely modular fashion as well. Providing a selector from Applicable is probably the best route, as Strategy patterns are going to become more prominent and direct dependency injection that is proc-based is very honestly the most modular and flexible way to construct the Statusable and Temporable modules as it is. 

I imagine most of these modular and flexible solutions will require some small pieces of DSL based on context, but keeping that to a minimum will be crucial. I imagine it's going to end up looking something like the old 'modifiers' I had set up in the Adjective build from 4 years ago. THe primary difference I'm seeing from that implementation and this one is that it was using specific hash names. Theoretically, I could just pass in object references... but there's still the issue of cleanly targeting attributes without producing large amounts of overhead.

This could be solved with a typing system, but I don't have that luxury. I also have to take into consideration...

Well... in the other modules, passing an object reference and trusting the object in there is able to competently handle it's method calls and implementation outside of the code in Statusable/Applicable is simply a baseline expectation. So...

What are the advantages of passing object references versus constructing hashes and applying `class.send(:method_name, :args)` to them?

1. It allows for a more flexible proc interface with the passed object. Using raw setter/getter values is inflexible, as some classes will need to pass values to a method directly or execute more code in a stricter context. **Definitely need to use passed object references to procs and blocks**.

2. Using hashes would work, but the issue is that I'd have to define named strategies....

Actually, object references to procs that do things in encapsulated ways makes SO much more sense as I think through it. It just reduces structural complexity and edge-casing by so much.

Applicable can also be used as an armor/weapons system. I can have them define the 'applicable' arrays on initialization and use metaprograming to ensure that the two containers have methods generated for each. This also greatly decouples Applicable from Statusable, which was a baseline assumption I had about the modules and their relationship. It'll require a little more code and some more complexity, but  the functionality tradeoff is insaneley better and fills so many more use cases.

So this kind of turned into how Applicable is going to be implemented instead of Statusable, and I'm, ok with that.

As for data schema, it's going to make setting up automatic migrations a lot trickier. It honestly might make more sense to just omit migrations for this entirely, as there's no good way to initialize the class before the table exists with AR. I keep running into this problem, but I can write good documentation on how to set up these migrations to offset the absence of generators for the more dynamically generated fundctionality. It's the only reasonable thing to do at the moment.

As for data, I don't think I need much more than an array that responds to its `class.thing_array`. 
```
given_array
```

> I need to be careful about creating n+1 queries with AR functionality, but can't directly implement Rails methods in without stupid casing and using larger method signatures with blocking and other techniques - if it becomes an issue, I can always write a submodule for handling arrays using Rails or vanilla Ruby. I don't think this is directly worth consideration in the initial build. It may be more a matter of providing examples of how to properly override the finder methods if the lib becomes more popular. No premature optimization, please! Just need it to work first. 

The more consideration I give this, the more I am seeing the abstraction follow a pattern that would also be present in Storable. It seems like what I actually need is a module called `Containerable` or `Sortable` or `Findable` or something. `Capacitable` maybe? 

Yeah, I like the name Capacitable. It aptly describes the functionality, and it makes sense in both the Applicable and Storable contexts. 

---

### Capacitable

**Need to ideate this, but this was a great design and thinking session. I have a super clear plan moving forward.**

This may end up just being a drop-in replacement for storable outside of utility methods. I keep seeing patterns like this with when I go to ideate. 

The basis is that it uses Strategies to allow for arrays to be searched, sorted, and accessed using expressions versus static rules. I should also provide a small library of procs to support common operations.

It's best to dynamically generate the 'container name' methods using `define_method` or something similar. These don't need to be singleton necessarily, but maybe passing an option for this in case they want to use it for specific singleton classes like global resource managers might end up being worthwhile. I don't know how they will be using it, but the assumed default will be instance-based. 

All I really need is for them to pass a reference to the init_capacitable method as a 'named label' which is how I inflect against the method names on the eigen itself. There might be a way to inflect against the ivar itself, or I could have them set up a method on the parent class that always returns a reference to the module without having to explicitly pass a symbolic/named reference to it. It would need to be an array of labels, as multiple Capacitable arrays would be present and in need of specific access delegation. 

Really, I think it just needs the reference passed in some way and will always amend the given attribute/array/returned object from their getter/setter. The rest should be standard CRUD array-type operations. IT does need to be accessible by Rails convention, but AR does a pretty good job of emulating the exact behavior of standard array methods. It's probably not a large concern unless something specific comes up in testing.

Going to go ahead and start prototyping it out. I'll come back to this doc if I need clarity.

Ok, so I am at a point where I want to implement a strategy pattern. I feel like what I actually need to do is set up a 'register' for the procs themselves and have them create their procs and assign them into a singleton for access. The thing about it is that the procs will always take self as their only argument, and this lends power to the reusability if I don't have to specifically delegate which logic comes in an out of certain procs and how those are strictly formatted. This also allows them the flexibility to have chained procs or other logic present much more easily and with little to no delegation dependencies. 

This means that there might need to be - yet another - module that acts as a singleton. 

I had some other thoughts about how this should work...

**Common use cases of inventories actually has you transferring objects between them. It would also include stacking functionality.** 

This creates an environment where specific behavior is, in fact, necessary. Stacking things is a matter of creating a symbolic reference in internal memory to a count. Having high stacking objects like money means that this needs to be a type of value representation versus having hundreds of Coin objects in the inventory. I could specialize it, or I can set up a face type of abstraction to handle it instead. This makes a lot more sense from a memory standpoint and would provide space for interesting and powerful seralization and deserialization. 

When a large number of objects is transferred in a stack, the count in the destination would go up. The direction of the transfer matters, however, as doing it omnidirectionally would cause issues... in some way I thought of earlier but lost it?? It might have had to do with how the quantity is reduced in one and added to the other and ensuring that 'copies' aren't made and the relevant ID vales are actually pushed to the recipient? Yeah, that was it! It's not like stackable items receive a full serialization, but the objects created would still need to be fully representative of their origin.

This also brings up the problem of multi-use items in game design - like items with charges. Theoretically, they would be grouped with items that contain the same number of charges, but I haven't seen a situation where non-full items are ever stacked together like that. I think the logic is probably something more along the lines of 'these don't have the same internal representation from a UI/usage perspective, and putting them in a stack makes for a totally confusing UI that's dependent on three different display numbers for their info baseline which is just super confusing'. It would make sense that this is a real UI concern, so I need to build it so items can be extracted and non-stacked if they have a method that matches a parameter, (like item.charges as :responds_to?(:charges)) and the value is different from the delegated maximum. They will have to give reference to a method or value that defines what a max_charge would be in this case, or I could have them provide a preexisting method or attribute that fits a naming convention (max_#name_of_attribute) and standardize it that way or a full override by passing an explicit method for me to :send against. 

**So many considerations! Such good design practice, though. I'm getting more excited about the implementation and design challenges as I go through this stuff and think it out! I seriously feel like I'm 10x as good as I was 4 years ago. It helps when I just don't need to glue API data together and get to use hierarchy design techniques.**

---

Need to add the ability to have the storage of the containers be ordered and contain nil values for unused slots. They basically need to be able to organize their inventory if they want to. This is going to require some thought, as ordering stuff in arrays on initialization isn't straightforward - especially when you consider join tables and positioning in that aspect.

Pulling out the nils for calculations isn't the problem - the problem is getting the nils filled back in. I never intended for them to be able to purely manage the bags with just array methods, so this isn't surprising. I think the real solution might be to lave the original collection alone and have them use the utility methods specifically. Collection should return the array with the nils already inserted...

I also don't want to have to keep track of two states (internal and external, storage <-> collection) if I don't have to. The nil values should only appear in utility calls, not in static calls to the attribute itself. This would break AR functionality if I did that. This becomes significantly easier to not mix up specific items if I set an `identity_method` option that defaults to `id`, I think. I can serialize and desrialize in a map of something like:
```
class_name
id
position
```

Theoretically, there should be no conflicts if the class_name and id stuff is in there, as there should be no... wait. Thats not true. If they are going for an instance-based modular approach, this would break the functionality. It comes down to implementation details. Memory references aren't reliable, as moving things around doesn't guarantee the same space is used in the same slots.

I basically need metadata for things like stacks as well, so maybe a serialized hash structure does make the most sense. I could also just use a struct for these, as I don't strictly need hash values. Apparently structs are faster too, so this might actually be more viable. I can keep object notation that way, too. 

The struct pattern seems to be the best bet. This will give optional default support to `position` in reference to the bag itself. If `position` is nil, it just goes in the order it was serialized in. It will need to fill things with a position first and then fill in the non-position elements in the array filled from the front to the back. They get positions assigned automatically on serialization. If the Capacitable class supports position, it also sets this on the class itself. 

If something is added to the serialized array, it needs to map back to the origin array and insert it into the correct position in the array based on the position in the serialized structs array. If they enter an item without a position, it fills the closest nil slot to the front and assigns. 

The struct will be:
```
position
item
stack_size
```

How will the positions get assigned in an AR scenario though? I will have to rely on them not messing up the join tables or abusing inheritance to keep their schema clean. The most standard join looks something like this:
```
class CreateBagItems < ActiveRecord::Migration[6.0]
  def change
    create_table :project_tasks do |t|
      t.integer :bag_id
      t.integer :item_id
      t.integer :position
      # If stacking is enabled
      t.integer :stack_size

      t.timestamps
    end
  end
end
```

Then, I could just take the position and fill the values into a nil-capped array by index. 

The other edge case for functionality is the need to stack items. Stacked items would count toward the count and would be saved on the same table. There would need to be an option to include counts in the size calc as well as omit it. I would omit it by default, because most inventories don't reduce their size if something is stacked and are more concerned about item types than strict item count.

It looks like I can build in automatic position saving using something like:
```
class Bag < ApplicationRecord
  has_many :bag_items
  has_many :items, through: :bag_items, order: :position

  after_save :update_bag_order

  private

  def update_bag_order
    # Loop through the associated tasks and update their order
    items.each_with_index do |item, index|
      bag_item = bag_items.find_by(item: item)
      bag_item.update(position: item.position)
    end
  end
end
```

This will need dynamic methods based on the base class's class, but the thoughts are the same overall. It would only need to defined if active record is enabled.

I am thinking about setting up `:modes` for Capacitable inventories.
```
infinite: infinite slots, boolean
stacked: stacks items, boolean
``` 

So this means that using collection in procs means... things have to change. Not by much, but they do need to change some.

Some notes from the file itself as I was building...
```
    # Get procs working again

    # restack! functionality. should restack all identity items in structs
    # restack_item(obj), restacks a certain item signature
    # review return values - some of them seem a little jank as defaults
    # Add AR support - strict table declarations with correctly passed accessor method

    # Resolve position collisions if they exist with AR models. Take the deepest element
    # and just stick it in the next available nil shot. If no nil slot, throw an error
    # Technically, this needs to work outside of Ar if they load from
    # a text file or something, but I think having it follow AR object definitions is better.
    # Punting until I get AR examples and figure out how I want the data in.

    # Ok, so I need to set it up so the struct gets initialized 1:1 if the join table is
    # present. If there's no join table/reference present, build from defaults (as it is now).
    # I think I just need a different method for it. It doesnt feel clean sticking it all into 
    # conditional statement hell there

    # I have a feeling that the auto-load issue is more of an object
    # instatiation thing. I think it needs to go into an included block?

    # I think defining the AR callbacks in the included block makes sense?
    # I could have them define methods instead of passing opts... I guess?
    # This does make more sense. They have open options to define specific return values
    # and can assign things directly if the need arises. As long as the method exists and returns
    # the right value, it does make sense to do it this way versus having it be a static opts def...
    # This even means that they can set up tables in thair db to help with this if they want to.
    # This does make more sense, but it feels awkward. I guess it's just a matter of seeing if I can get
    # it working correctly.

    # Ok, now theres an issue with init_cap not being called. It doesn't know what defaults to use.
    # This can be easily solved with a singleton method on the superclass that defines the data it needs.
    # It should all be static anyway I think...

    # I think the config method strategy is actaully way better - not gonna lie.
    # The only caveat will be that any code called in it will need to be done AFTER init
    # no matter what for the AR cases.
```

### Callable

This makes a ton of sense overall, because registering the procs up-front allows them to be used in other places as a more advanced version of the 'modifers' stuff I was trying to implement in the old version. Letting them register and namespace it to certain modules might even be a slick form of modularization and encapsulation. 

```
Adjective::Callable.construct do |register|

  namespace(:global) do 
    assign(:default_sort, default_sort_proc)
  end

  namespace(:capacitable) do 
    assign(:sort_by_nested_values, proc_object_to_sort_them)
  end
  
end
```

This makes so much goddamn sense actually. The entrypoint can be pointed to in the config file or included in whatever ways they need it to be. This whole statusable/storable/capacitable rabbit hole just keeps taking me deeper, and the abstractions are just popping out like crazy. This makes so much sense to set up the strategies this way, too, because it's easily accessible with an `Adjective::Callable.capacitable` call to get a hash/object back. It's just SO much cleaner than I had hoped it would be, and it's not like setting up namespacing is hard. It's just keys that point to a collection of procs. 

Ok, so building this alongside Capacitable seems like the idea here. 

---
## OLD SHITTY PLAN & Testing ENV

I just need to make sure that tests automatically set `use_active_record` to false. I already have this present, so yeah.

I think I need to make sure that the DB drops all of the generated tables and re-runs the migrations before the test suite gets run. This makes the most sense, as I will have to make iterative changes to the schema as I build the project. 

I decided to just go with Thor tasks. I'm not exactly sure how this will play with the rest of it, but it seems like the Thorfile might work as the entry point? 

#### AR Deletion Setup with Rspec
```
require 'active_record'
require 'database_cleaner'

# Define your PostgreSQL database connection parameters
ActiveRecord::Base.establish_connection(
  adapter: 'postgresql',
  host: 'localhost',     # Replace with your PostgreSQL host
  database: 'myapp_test',# Replace with your PostgreSQL database name
  username: 'postgres',  # Replace with your PostgreSQL username
  password: '',          # Replace with your PostgreSQL password
  port: 5432             # Replace with your PostgreSQL port (default: 5432)
)

# Database Cleaner configuration
RSpec.configure do |config|
  config.before(:suite) do
    DatabaseCleaner.clean_with(:deletion)
  end

  config.before(:each) do
    DatabaseCleaner.strategy = :transaction
  end

  config.before(:each, type: :feature) do
    # Use deletion for feature tests to recreate the database
    DatabaseCleaner.strategy = :deletion
  end

  config.before(:each) do
    DatabaseCleaner.start
  end

  config.after(:each) do
    DatabaseCleaner.clean
  end
end
```

### Optional ActiveRecord Support

Essentially what needs to happen to make this work is an optional inherit from AR in each class that has the potential to be persisted. 

There are some pieces that need to go in to make it work correctly:  
  1. **I need to set up static migrations based on the data in the models.** Ideally, each migration is isolated from other ones so there is an option to use certain pieces of architecture and omit other ones. This means that I need to set it up so if a section of migrations have been run, (or other models inherit from ActiveRecord?) it loads the appropriate association linkages automatically.
  2. **It needs to be able to use standardized getter/setter methods through attr_accessor unless ActiveRecord is enabled.** The way to do this is to define a constant in each class and set the accessors programmatically through `send` on initialization. I think I'll need to set up instance variables in this fashion as well? It's all one loop - so no big deal.
  3. I need to define common ActiveRecord action methods on each model (probably through composition) that acts as an override and raises a NotImplementedError if they call it without their own override/don't have ActiveRecord enabled. This should help make it so they don't try to use AR without it being present. This will also make it so they can override methods that AR uses like `save` and `update` in case they have another persistence strategy.
  4. I need to figure out how to set up tests to run against the DB as well as ways to test the baseline functionality without DB calls. Theoretically, this should work the same way in both situations as long as I don't create dependencies in save logic or use AR callbacks and hooks. I have to trust that they will handle DB transactions on their end.
  5. I need to have the models inherit from ActiveRecord instead of just using `include`. This means that I need to set it up so that initialization is done in the `Adjective` module with specific classes. I'm not exactly sure how this is going to look, but it's probably the first real step in figuring out how to define and namespace the classes themselves. 


Some key code snippets:
#### Dynamically Assigned Accessor Attrs with Defaults
```
class MyModel
  ATTRIBUTES_TO_DEFINE = [:attribute1, :attribute2, :attribute3]

  ATTRIBUTES_TO_DEFINE.each do |attribute|
    attr_accessor attribute
  end

  def initialize
    setup_attributes
  end

  private

  def setup_attributes
    ATTRIBUTES_TO_DEFINE.each do |attribute|
      self.send("#{attribute}=", "Default Value for #{attribute}")
    end
  end
end
```
#### Custom Migrator Rake Task
```
namespace :custom_migrations do
  desc 'Generate a custom migration'
  task :generate_migration do
    template_migration_content = File.read('path/to/your/template_migration.rb')
    migration_name = ENV['MIGRATION_NAME']

    timestamp = Time.now.strftime('%Y%m%d%H%M%S')
    new_migration_file_name = "#{timestamp}_#{migration_name.underscore}.rb"
    new_migration_path = File.join('db', 'migrate', new_migration_file_name)

    File.open(new_migration_path, 'w') do |file|
      file.write(template_migration_content)
    end

    puts "Created #{new_migration_path}"
  end
end
```

#### Testing Migration Context, not Static to Gem Code
```
require 'active_record'
require 'your_migration_file'  # Load your migration file

# Set up your test database configuration (if not already done)
ActiveRecord::Base.establish_connection(
  adapter: 'sqlite3',
  database: ':memory:'  # Use an in-memory database for testing
)

migration_context = ActiveRecord::MigrationContext.new('db/migrate')
migration_context.up  # Run all pending migrations

# Load your test environment, such as RSpec or MiniTest
# Include any other necessary test setup here
```

#### Inheriting from AR conditionally. 
```
class MyConditionalModel
  if some_condition
    # Conditionally inherit from ActiveRecord::Base
    class MyModel < ActiveRecord::Base
    end
  else
    # Conditionally inherit from a different class
    class MyModel < AnotherBaseClass
    end
  end
end
```
