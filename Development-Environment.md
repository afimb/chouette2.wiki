# Find the Port Address and Pause the Test

Sometimes you just want to see what's going on in the browser. Although save_and_open_page gives you some idea of what's going on, you can't really click around, because the page it gives you is static and lacking assets.

Just above the broken line in your test, add these two lines of code. Note that you have to have pry installed in your current gemset or specified in the Gemfile for this to work.

```ruby
puts current_url
require 'pry'; binding.pry
```

Run the specs, and when they pause, copy the url and port number from the test output. Open your browser and paste the address into the window. Voila! You're now browsing your site in test mode!

# Use the gem [byebug](http://guides.rubyonrails.org/debugging_rails_applications.html#debugging-with-the-byebug-gem)

Inside any Rails application you can then invoke the debugger by calling the byebug method. Here's an example:

```ruby
class PeopleController < ApplicationController
  def new
    byebug
    @person = Person.new
  end
end
```

# Use [Rails Panel](https://github.com/dejan/rails_panel) with Google Chrome

You can install RailsPanel extension from the [Chrome Webstore](https://chrome.google.com/webstore/detail/railspanel/gjpfobpafnhjhbajcjgccbbdofdckggg). RailsPanel is a Chrome extension for Rails development that will end your tailing of development.log. Have all information about your Rails app requests in the browser - in the Developer Tools panel. Provides insight to db/rendering/total times, parameter list, rendered views and more.

![Rails Panel Screenshot](https://cloud.githubusercontent.com/assets/4494/3090049/917e5378-e586-11e3-9bd4-1db232968126.png)