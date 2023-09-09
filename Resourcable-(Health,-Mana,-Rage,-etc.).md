Resourcable is a module that adds behavior that emulates values that are expected to have an upper and lower range value. The most common example of this would be mana or stamina. 

### Getting Started

The example used will be traditional mana values with a range from 0 to 100 mana.

The baseline Adjective attributes leveraged are:

```
current_value => integer, 0
:max_value => integer, 100
:min_value => integer, 0
```

Create your Resourcable class like this:

```Ruby
class Mana
  include Adjective::Resourcable

  def initialize
    init_resourcable
  end
end
```

Much like the other modules, you can pass in different default values using a block. This can be done like this:
```Ruby
# block
class Mana
  include Adjective::Resourcable

  def initialize
    init_resourcable do |mana|
      mana.current_value = 10
    end
  end
end

```

There are alias methods for ease of use. They map like this:
```Ruby
self.class.send(:alias_method, :value, :current_value)
self.class.send(:alias_method, :maximum, :max_value)
self.class.send(:alias_method, :minimum, :min_value)
```

You can use `value` instead of `current_value`, for example. 

### Basic Usage

Let's say that you want to create a mana system for a Character. The mana class is going to act as the direct representation of the mana value for the Character itself. Your classes may end up looking like this:

```Ruby
class Character
  attr_accessor :mana
  
  include Adjective::Imbibable

  def initialize
    @mana = Mana.new
    init_imbibable
  end
end

class Mana
  include Adjective::Resourcable

  def initialize
    init_resourcable
  end
end
```

With this in, you can already use Mana as a resource! Some basic examples are:
```Ruby
# Add to the Resource
character.mana.value #=> 0
character.mana.add(10) #=> 10

# Subtract from the Resource
character.mana.value #=> 10
character.mana.subtract(5) #=> 5

# Check how much of a resource is missing
character.mana.maximum #=> 200

# Check percentages 
character.mana.value #=> 10
character.mana.maximum #=> 200
character.mana.percent_remaining #=> 5
character.mana.percent_to_full #=> 95

# Add/Subtract by percentages
character.mana.value #=> 10
character.mana.maximum #=> 200
character.add_percent(15) #=> 23

# Use negative or positive values
character.mana.value #=> 10
character.mana.adjust(-10) #=> 0
character.mana.adjust(50) #=> 50
```

### Bounds (Overflow, Underflow, Normalization)

**It is generally advised to use the methods defined in Resourcable instead of adding and subtracting directly on the `total_value` value itself.** 

Using these utility methods automatically uses bounds checking to ensure that values set to `total_value` do not exceed `max_value` and do not go under `min_value`. This ensures that you don't run into issues with underflow and overflow issues and have to normalize the values yourself.

If you do need to directly alter the values, you have methods to help you manage this.


