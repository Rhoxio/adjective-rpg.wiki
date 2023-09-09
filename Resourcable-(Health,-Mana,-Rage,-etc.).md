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
self.class.send(:alias_method, :value=, :current_value=)

self.class.send(:alias_method, :maximum, :max_value)
self.class.send(:alias_method, :maximum=, :max_value=)

self.class.send(:alias_method, :minimum, :min_value)
self.class.send(:alias_method, :minimum=, :min_value=)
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
character.mana.value #=> 10
character.mana.missing #=> 190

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

Another feature of the Resourcable module is bounds management. You don't want to have something drink a mana potion and have 120/100 mana all of a sudden, right? If you use the methods defined above for your arithmetic, you gain the advantage of not having to worry about overflow and underflow values by default. 

**It is generally advised to use the methods defined in Resourcable instead of adding and subtracting directly on the `total_value` value itself.** 

If you do need to directly alter the values, you have methods to help you manage this.

```Ruby
# Normalizing against Both max and min bounds

character.mana.maximum = 100
character.mana.value = 110
character.mana.normalize!
character.mana.value #=> 100

# Normalizing against min bound (min_value)
character.mana.minimum = 0
character.mana.value = -10
character.mana.normalize_min!
character.mana.value #=> 0

# ... and against max_value
character.mana.maximum = 200
character.mana.value = 300
character.mana.normalize_max!
character.mana.value #=> 200
```

You can also override the default normalization by passing an `:underflow` or `:overflow` option with a boolean as a value. You can do this with any of the arithmetic methods. It would look like this:

```Ruby
# Allow Overflow
character.mana.minimum = 0
character.mana.maximum = 100
character.mana.value #=> 100
character.mana.adjust(120, {overflow: true})
character.mana.value #=> 120

# Allow Underflow
character.mana.minimum = 0
character.mana.maximum = 100
character.mana.value #=> 100
character.mana.adjust(-120, {underflow: true})
character.mana.value #=> -20
```


