restful_error provides ```render_exception``` which you can call after other handlings.
```ruby
class ApplicationController < ActionController::Base

  include RestfulError::ActionController
  rescue_from StandardError do |ex|
    ::Airbrake.notify_or_ignore(ex, airbrake_request_data)
    render_exception ex
  end
