The `Adjective::Imbibable` module consists of functionality that allows for experience gain and leveling up.

### Getting Started

To include Imbibable functionality into your class, you'll need to `include Adjective::Imbibable` as well as call `init_imbibable` before you can use the module methods. This is generally best called in `initialize`, but can be called anywhere else in the class in case you need to set up/query for data outside of `initialize`.

```Ruby
class Surrogate
  include Adjective::Imbibable

  def initialize
    init_imbibable
  end

end
```

If you are using Rails, load it in an `after_initialize` hook. If you want to pass arguments, use block format:
```Ruby
# Without a block
class RailsModel << ApplicationRecord
  include Adjective::Imbibable

  after_initialize :init_imbibable
end

# With a block
class YourModel < ApplicationRecord
  include Adjective::Imbibable

  after_initialize do |model|
    model.init_imbibable(args)
  end

end
```

### Experience Tables

This module has a dependency on `experience_table` being present to allow for level utilities to be used without you setting them manually. `experience_table` is an array of integer values that map to the level-up thresholds for the class you are extending.

For example, if you have an array of: `[0, 200, 400, 800]`, the first index (0 in this case) corresponds to the required amount of experience needed to be level 1. If a character has 200 experience, they are considered level 2. This starts with the assumption that you don't want to have things be 'level 0', and 'level 1' is considered the hard-default. 

You have the option to set the `experience_table` in `Adjective.experience_table` in your config file, or you can pass the table in directly with a block or option.

Setting config default:
```Ruby
# config/adjective.rb
# Setting the default experience_table in the config

Adjective.configure do |config|
 # All Other Configs
end

Adjective.experience_table = [0, 100, 200, 400, 800, 1600, 3200, 6400, 12800]
```


Using a Block:
```Ruby
# character.rb

class Character
  include Adjective::Imbibable

  def initialize
    init_imbibable do |character|
     character.experience_table = [0, 200, 800, 3200, 12600]
    end
  end
  
end
```

Passing as an Argument:
```Ruby
# character.rb

class Character
  include Adjective::Imbibable

  def initialize
    args = {experience_table: [0, 200, 800, 3200, 12600]}
    init_imbibable(args)
  end
  
end
```

## Usage

**These examples will use the above Character class as a baseline.**

Imbibable comes with some utility methods to make managing experience and levels simple. It will check for overflow and underflow values automatically and provides overrides if you decide that you'd like to have functionality that doesn't strictly follow the provided `experience_table`.

#### Grant Experience
If you want to give something experience, you can use the `grant_experience` method. Let's use the `Character` class from above as an example:

```Ruby
Adjective.experience_table = [0, 100, 200, 400, 800, 1600, 3200, 6400, 12800]

character = Character.new
puts character.total_experience # => 0
puts character.level # => 1

character.grant_experience(100)

puts character.total_experience # => 100
puts character.level # => 2
```

This will automatically trigger level up functionality if the experience gained puts them over a level up threshold. In the case above, level 2 took 100 total_experience.

If for some reason you want to stop them from leveling up automatically, you can pass `suppress_level_up` as an option. `character.grant_experience(100, {suppress_level_up: true})`, for example. This can help give you functionality to award levels after combat instead of in it, or have the character rest (Oblivion style sleeping, for example) before leveling up.

#### Level Up Utilities
There are some utilities present to help you track experience and level up progress.

You can use `character.level_up?` to check if a character is ready to level up.
```Ruby
character.level #=> 1
character.experience #=> 0 
character.experience = 100
character.level_up? #=> true
```

You can use `character.level_up!` to level a character up based on their `total_experience` and the `experience_table` supplied.
```Ruby
character.level #=> 1
character.experience = 100
character.level_up!
character.level #=> 2
```

You can use `character.experience_to_next_level` to check how much experience is needed to level up.
```Ruby
character.level #=> 1
character.grant_experience(95)
character.experience_to_next_level #=> 5
```

You can use `character.max_level?` to check if something is at max level according to the `experience_table` given.

```Ruby
character.grant_experience(12800)
character.level # => 9
character.max_level? # => true
```

You can use `character.set_level` to set the level of something without having to grant it experience points. For example:
```Ruby
character.level #=> 1
character.set_level(5)
character.level #=> 5
character.experience #=> 800

# Can also pass :constrain to stop experience from being awarded up to the baseline for the given level.
character.level #=> 5
character.set_level(8, {constrain: true})
character.level #=> 8
character.experience #=> 800, not 6400
```

You can use `character.grant_levels` in a similar fashion to `set_level`. It just adds instead of setting them directly.
```Ruby
character.level #=> 1
character.grant_levels(4)
character.level # => 5
character.experience # => 800

# Can also pass :constrain to stop experience from being awarded
character.level # => 5
character.grant_levels(3, {constrain: true})
character.level # => 8
character.experience # => 800, not 6400
```