<h2>

```ruby
class Metehan < Developer
  def role    = "Senior Software Engineer"
  def company = "Paraşüt"
  def stack   = %i[ruby rails postgres redis]
  def setup   = %i[neovim tmux zsh]

  def deploy_on_friday? = false
  def money = BigDecimal # never Float
  def greet = "Thanks for stopping by 👋"

  private def secrets = ENV.fetch("NICE_TRY")
end

Metehan.new.greet # => "Thanks for stopping by 👋"
Metehan.new.secrets # => NoMethodError
```

</h2>

