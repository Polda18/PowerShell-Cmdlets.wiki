# `Publish-SteamWorkshopItem`
This cmdlet lets you to publish your Steam Workshop items easily. It requires the Steam CLI utility to be installed.
Additionally, the `steamcmd` program has to be on your `$env:PATH` so Powershell can find it.

## Arguments
- `-Username`: This argument takes your username as a parameter. I'm not sure if you can use your e-mail
  or it specifically needs to be your unique username. You can try your email and let me know if it works
  or not. I'll update the docs accordingly. This argument is mandatory. Steam CLI needs to know which user
  tries to log in.
- `-Password`: This argument takes your password as a secure parameter. This argument is optional.
  If Steam CLI doesn't have your stored password cached, it will ask you for it if this argument is ommited.
  I'm not sure what happens if you change your password after Steam CLI caches the old one, if it will ask
  you for a new one or exits with an error for unauthorized access. Let me know if you try that. If your
  password contains characters recognized by Powershell having a special meaning, I strongly recommend you
  to change your password to avoide those before using the cmdlet with the password specification.
- `-GuardCode`: This argument takes your Steam Guard code as a parameter. This argument is optional,
  and is ignored if the password is ommited. If you omit this parameter or it gets ignored for password
  being missing, and you have Steam Guard active on your account, Steam CLI may ask you to enter your
  Steam Guard code to proceed.
- `-ItemDescriptor`: This argument takes your Workshop item descriptor file (`.vdf` file) as a parameter
  to publish a new Workshop item, or update an existing one. This argument is mandatory. Steam CLI needs
  to know which item to publish or update. For more informations on how to create and publish Workshop
  items, follow tutorials available for your game of choice.

## Usage example
```
PS > Publish-SteamWorkshopItem -Username theczghost -ItemDescriptor path\to\my\descriptor.vdf
```
