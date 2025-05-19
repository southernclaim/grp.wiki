# Welcome to the grp wiki!
## Your first install script with grp
1. Create the install.grp file
```bash
grp -n
```

2. Edit the install.grp file
```bash
nano ./install.grp
```

You will see something like this:
```ruby
class Grp
  name = "Project Name"
  version = "v1.0.0"
  author = "Your name!"
  def self::install
    puts "Welcome to #{name} #{version} installation!"
    system("")
  end
end

Grp::install
```

3. Edit your install.grp file and add to your repo!
(use system("") to execute shell commands)

4. Now others can install your program just using
```bash
grp -i
yourusername/myamazingrepo
```

_Created by Iago Dórea (SouthernClaim) using Ruby!_