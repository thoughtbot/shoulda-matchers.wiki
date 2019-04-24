Use the [minitest-matchers_vaccine gem](https://github.com/rmm5t/minitest-matchers_vaccine) to make MiniTest understand matchers:

_Gemfile_:
```ruby
group :test do
  gem 'shoulda-matchers'
  gem 'minitest-matchers_vaccine'
end
```

_test_helper.rb_:
```ruby
Shoulda::Matchers.configure do |config|
  config.integrate do |with|
    with.test_framework :minitest
    with.library :rails
  end
end
```

_user_test.rb_:
```ruby
class UserTest <  Minitest::Test
  def test_validation
    user = User.new
    assert_must validate_presence_of(:email), user
  end
end
```

or using `@subject` and `must`:
```ruby
class UserTest < Minitest::Test
  def setup
    @subject = User.new
  end

  def test_validation
    must validate_presence_of :email
  end
end
```