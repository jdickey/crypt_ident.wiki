This is one of the three example modules discussed in this Wiki that provide "drop-in" Authentication support for Controller Action Classes, or *CAC*s for short. Whereas the other two, [[ProhibitGuest|Module to Require Authenticated User]] and [[RequireGuest|Authentication: Prohibit Authenticated User]], protect a CAC's `#call` method from attempted access unless a User has or has not been Authenticated, respectively, this permits both.

So why use it at all? Why not simply omit *any* Authentication module from your CAC? Primarily as a statement of intent by you, the developer of your application: you are declaring that the HTTP endpoint implemented by a specific Controller Action Class (or _CAC_) does not require or depend on the Authentication status of a User for access, although other CACs within your application *do.*

As with the other two modules mentioned above, this is a refinement of the [["common authentication" module|The Common Authentication Base Module, Annotated]]:

```ruby
# frozen_string_literal: true

require_relative './common_authn'

module Web
  # This module is a mixin for a Hanami controller action class. It exposes a
  # `:current_user` value (requiring the including class to have a
  # `@current_user` instance variable to be meaningful), and adds a `before`
  # callback (see https://github.com/hanami/controller#callbacks) which will be
  # called before the action class' `#call` method is entered.
  #
  # This specific module, unlike `ProhibitGuest` (which enforces a valid Current
  # User), and `RequireGuest` (which prohibits one), *always* returns `true`
  # from its `#valid_current_user?` method.
  #
  module AllowGuestOrUser
    include CommonAuthn

    # NOTE: A `before` callback and `expose :current_user` are performed
    #   by a method in the base module. Call it.
    def self.included(other)
      CommonAuthn.setup_callbacks(other)
    end

    private

    # NOTE: We don't care what the User attributes are; allow access.
    #   It really is that simple.
    def valid_current_user?(_user_attrs)
      true
    end
  end
end
```