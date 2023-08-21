This is the file where I plan out pieces of the build. It's mainly a place where I can write what I need to while planning things out. 

### Testing ENV

I just need to make sure that tests automatically set `use_active_record` to false. I already have this present, so yeah.

I think I need to make sure that the DB drops all of the generated tables and re-runs the migrations before the test suite gets run. This makes the most sense, as I will have to make iterative changes to the schema as I build the project. 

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