```ruby
class Metehan < Developer
  def role  = "Backend Developer @ Paraşüt"
  def stack = %i[ruby rails postgresql redis docker]
  def setup = %i[neovim tmux zsh]

  def deploy_on_friday? = false
  def money = BigDecimal # never Float
  def greet = "Thanks for stopping by 👋"

  private def secrets = ENV.fetch("NICE_TRY")
end

Metehan.new.greet   # => "Thanks for stopping by 👋"
Metehan.new.secrets # => NoMethodError: private method 'secrets' called
```

🌐 [metehangulac.com](https://metehangulac.com) &nbsp;·&nbsp; 𝕏 [@metehanglc](https://x.com/metehanglc) &nbsp;·&nbsp; ✉️ [email](mailto:metehanglc@protonmail.com)
