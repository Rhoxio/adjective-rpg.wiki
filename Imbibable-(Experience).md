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

Imbibable comes with some utility methods to make managing experience and levels simple. It will check for overflow and underflow values automatically and provides overrides if you decide that you'd like to have functionality that doesn't strictly follow the provided `experience_table`.

If you want to give something experience, you can use the.... method i forgot to add. grant_experience 