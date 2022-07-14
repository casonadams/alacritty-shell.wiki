This can be copied as is and pasted at the end of the `alacritty.yml` file.
Reload zsh and all the themes defined here should be made available.

```yml
schemes:
  apprentice: &apprentice
    primary:
      background: "0x262626"
      foreground: "0xBCBCBC"
    normal:
      black: "0x333333"
      red: "0xAF5F5F"
      green: "0x5F875F"
      yellow: "0x87875F"
      blue: "0x5F87AF"
      magenta: "0x5F5F87"
      cyan: "0x5F8787"
      white: "0xBCBCBC"
    bright:
      black: "0x515151"
      red: "0xAF5F5F"
      green: "0x5F875F"
      yellow: "0x87875F"
      blue: "0x5F87AF"
      magenta: "0x5F5F87"
      cyan: "0x5F8787"
      white: "0xFFFFFF"
    indexed_colors:
      - {index: 208, color: "0x9b735f"}
  axual: &axual
    primary:
      background: "0x113851"
      foreground: "0xd8d7cd"
    normal:
      black: "0x13415e"
      red: "0xD7595F"
      green: "0xb5bd68"
      yellow: "0xF2BF40"
      blue: "0x81a2be"
      magenta: "0xb294bb"
      cyan: "0x47B0AB"
      white: "0xd8d7cd"
    bright:
      black: "0xA99688"
      red: "0xD7595F"
      green: "0xb5bd68"
      yellow: "0xF2BF40"
      blue: "0x81a2be"
      magenta: "0xb294bb"
      cyan: "0x47B0AB"
      white: "0xecebe6"
    indexed_colors:
      - {index: 208, color: "0xe58c4f"}
  darcula_dark: &darcula_dark
    primary:
      background: "0x282828"
      foreground: "0xA9B7C6"
    normal:
      black: "0x3C3F41"
      red: "0xBC3F3C"
      green: "0xA5C261"
      yellow: "0xFFC66D"
      blue: "0x6897BB"
      magenta: "0x9876AA"
      cyan: "0x89C0BE"
      white: "0xBABABA"
    bright:
      black: "0x808080"
      red: "0xBC3F3C"
      green: "0xA5C261"
      yellow: "0xFFC66D"
      blue: "0x6897BB"
      magenta: "0x9876AA"
      cyan: "0x89C0BE"
      white: "0xF4F4FA"
    indexed_colors:
      - {index: 208, color: "0xCC7832"}
  darcula: &darcula
    primary:
      foreground: "0x282828"
      background: "0xFFFFFF"
    normal:
      black: "0xF5F5F5"
      red: "0xBC3F3C"
      green: "0xA5C261"
      yellow: "0xFFC66D"
      blue: "0x6897BB"
      magenta: "0x9876AA"
      cyan: "0x89C0BE"
      white: "0x808080"
    bright:
      black: "0xBABABA"
      red: "0xBC3F3C"
      green: "0xA5C261"
      yellow: "0xFFC66D"
      blue: "0x6897BB"
      magenta: "0x9876AA"
      cyan: "0x89C0BE"
      white: "0x14151B"
    indexed_colors:
      - {index: 208, color: "0xCC7832"}
  github_dark: &github_dark
    primary:
      background: "0x101216"
      foreground: "0x8b949e"
    normal:
      black: "0x1a1d23"
      red: "0xf78166"
      green: "0x56d364"
      yellow: "0xe3b341"
      blue: "0x6ca4f8"
      magenta: "0xdb61a2"
      cyan: "0x2b7489"
      white: "0x8b949e"
    bright:
      black: "0x4d4d4d"
      red: "0xf78166"
      green: "0x56d364"
      yellow: "0xe3b341"
      blue: "0x6ca4f8"
      magenta: "0xdb61a2"
      cyan: "0x2b7489"
      white: "0xc5c9cf"
    indexed_colors:
      - {index: 208, color: "0xed9a54"}
  grey_scale: &grey_scale
    primary:
      background: "0x101010"
      foreground: "0xb9b9b9"
    normal:
      black: "0x1c1c1c"
      red: "0x7c7c7c"
      green: "0x8e8e8e"
      yellow: "0xa0a0a0"
      blue: "0x686868"
      magenta: "0x747474"
      cyan: "0x868686"
      white: "0xb9b9b9"
    bright:
      black: "0x525252"
      red: "0x7c7c7c"
      green: "0x8e8e8e"
      yellow: "0xa0a0a0"
      blue: "0x686868"
      magenta: "0x747474"
      cyan: "0x868686"
      white: "0xf7f7f7"
    indexed_colors:
      - {index: 208, color: "0x8e8e8e"}
  green_scale: &green_scale
    primary:
      background: "0x081d08"
      foreground: "0x4aa23c"
    normal:
      black: "0x0f2a0e"
      red: "0x2f6c1c"
      green: "0x50ad32"
      yellow: "0x58bd38"
      blue: "0x46992c"
      magenta: "0x317029"
      cyan: "0x50ad32"
      white: "0x45972b"
    bright:
      black: "0x3a8124"
      red: "0x2f6c1c"
      green: "0x50ad32"
      yellow: "0x58bd38"
      blue: "0x46992c"
      magenta: "0x317029"
      cyan: "0x50ad32"
      white: "0x6feb48"
    indexed_colors:
      - {index: 208, color: "0x31701e"}
  iterm: &iterm
    primary:
      background: "0x101421"
      foreground: "0xfffbf6"
    normal:
      black: "0x161b2d"
      red: "0xeb4129"
      green: "0xabe047"
      yellow: "0xf6c744"
      blue: "0x47a0f3"
      magenta: "0x7b5cb0"
      cyan: "0x64dbed"
      white: "0xfffbf6"
    bright:
      black: "0x88888c"
      red: "0xeb4129"
      green: "0xabe047"
      yellow: "0xf6c744"
      blue: "0x47a0f3"
      magenta: "0x7b5cb0"
      cyan: "0x64dbed"
      white: "0xffffff"
    indexed_colors:
      - {index: 208, color: "0xf18437"}
  tomorrow-dark: &tomorrow-dark
    primary:
      background: "0x1d1f21"
      foreground: "0xc5c8c6"
    normal:
      black: "0x282b2d"
      red: "0xcc6666"
      green: "0xb5bd68"
      yellow: "0xf0c674"
      blue: "0x81a2be"
      magenta: "0xb294bb"
      cyan: "0x8abeb7"
      white: "0xc5c8c6"
    bright:
      black: "0x717474"
      red: "0xcc6666"
      green: "0xb5bd68"
      yellow: "0xf0c674"
      blue: "0x81a2be"
      magenta: "0xb294bb"
      cyan: "0x8abeb7"
      white: "0xffffff"
    indexed_colors:
      - {index: 208, color: "0xde935f"}
  tomorrow: &tomorrow
    primary:
      background: "0xffffff"
      foreground: "0x4d4d4c"
    normal:
      black: "0xf2f2f2"
      red: "0xc82829"
      green: "0x718c00"
      yellow: "0xeab700"
      blue: "0x4271ae"
      magenta: "0x8959a8"
      cyan: "0x3e999f"
      white: "0x4d4d4c"
    bright:
      black: "0xa6a6a6"
      red: "0xc82829"
      green: "0x718c00"
      yellow: "0xeab700"
      blue: "0x4271ae"
      magenta: "0x8959a8"
      cyan: "0x3e999f"
      white: "0x1d1f21"
    indexed_colors:
      - {index: 208, color: "0xd96f15"}
  gruvbox-light: &gruvbox-light
    primary:
      background: "0xfbf1c7"
      foreground: "0x504945"
    normal:
      black: "0xede3bb"
      red: "0x9d0006"
      green: "0x79740e"
      yellow: "0xb57614"
      blue: "0x076678"
      magenta: "0x8f3f71"
      cyan: "0x427b58"
      white: "0x504945"
    bright:
      black: "0xa69d86"
      red: "0x9d0006"
      green: "0x79740e"
      yellow: "0xb57614"
      blue: "0x076678"
      magenta: "0x8f3f71"
      cyan: "0x427b58"
      white: "0x282828"
    indexed_colors:
      - {index: 208, color: "0xaf3a03"}
  gruvbox-dark: &gruvbox-dark
    primary:
      background: "0x282828"
      foreground: "0xd5c4a1"
    normal:
      black: "0x3c3836"
      red: "0xcc241d"
      green: "0x98971a"
      yellow: "0xd79921"
      blue: "0x458588"
      magenta: "0xb16286"
      cyan: "0x689d6a"
      white: "0xa89984"
    bright:
      black: "0x928374"
      red: "0xfb4934"
      green: "0xb8bb26"
      yellow: "0xfabd2f"
      blue: "0x83a598"
      magenta: "0xd3869b"
      cyan: "0x8ec07c"
      white: "0xebdbb2"
    indexed_colors:
      - {index: 208, color: "0xfe8019"}
  nord: &nord
    primary:
      background: "0x2e3440"
      foreground: "0xe5e9f0"
    normal:
      black: "0x3b4252"
      red: "0xbf616a"
      green: "0xa3be8c"
      yellow: "0xebcb8b"
      blue: "0x81a1c1"
      magenta: "0xb48ead"
      cyan: "0x88c0d0"
      white: "0xd3d5bd"
    bright:
      black: "0x757a85"
      red: "0xbf616a"
      green: "0xa3be8c"
      yellow: "0xebcb8b"
      blue: "0x81a1c1"
      magenta: "0xb48ead"
      cyan: "0x88c0d0"
      white: "0xeceff4"
    indexed_colors:
      - {index: 208, color: "0xd08770"}
  one-dark: &one-dark
    primary:
      background: "0x282c34"
      foreground: "0xabb2bf"
    normal:
      black: "0x31353f"
      red: "0xe06c75"
      green: "0x98c379"
      yellow: "0xe5c07b"
      blue: "0x61afef"
      magenta: "0xc678dd"
      cyan: "0x56b6c2"
      white: "0xabb2bf"
    bright:
      black: "0x6a6f79"
      red: "0xe06c75"
      green: "0x98c379"
      yellow: "0xe5c07b"
      blue: "0x61afef"
      magenta: "0xc678dd"
      cyan: "0x56b6c2"
      white: "0xc8ccd4"
    indexed_colors:
      - {index: 208, color: "0xe39678"}
  one-light: &one-light
    primary:
      background: "0xfafafa"
      foreground: "0x383a42"
    normal:
      black: "0xededed"
      red: "0xca1243"
      green: "0x50a14f"
      yellow: "0xc18401"
      blue: "0x4078f2"
      magenta: "0xa626a4"
      cyan: "0x0184bc"
      white: "0x383a42"
    bright:
      black: "0x999a9e"
      red: "0xca1243"
      green: "0x50a14f"
      yellow: "0xc18401"
      blue: "0x4078f2"
      magenta: "0xa626a4"
      cyan: "0x0184bc"
      white: "0x090a0b"
    indexed_colors:
      - {index: 208, color: "0xc64b22"}
  solarized-dark: &solarized-dark
    primary:
      background: "0x002b36"
      foreground: "0x93a1a1"
    normal:
      black: "0x003542"
      red: "0xdc322f"
      green: "0x859900"
      yellow: "0xb58900"
      blue: "0x268bd2"
      magenta: "0x6c71c4"
      cyan: "0x2aa198"
      white: "0x93a1a1"
    bright:
      black: "0x4a666c"
      red: "0xdc322f"
      green: "0x859900"
      yellow: "0xb58900"
      blue: "0x268bd2"
      magenta: "0x6c71c4"
      cyan: "0x2aa198"
      white: "0xfdf6e3"
    indexed_colors:
      - {index: 208, color: "0xc95e18"}
  tango: &tango
    primary:
      background: "0x2e3436"
      foreground: "0xd3d7cf"
    normal:
      black: "0x383f42"
      red: "0xcc0000"
      green: "0x4e9a06"
      yellow: "0xc4a000"
      blue: "0x3465a4"
      magenta: "0x75507b"
      cyan: "0x06989a"
      white: "0xd3d7cf"
    bright:
      black: "0x818682"
      red: "0xcc0000"
      green: "0x4e9a06"
      yellow: "0xc4a000"
      blue: "0x3465a4"
      magenta: "0x75507b"
      cyan: "0x06989a"
      white: "0xeeeeec"
    indexed_colors:
      - {index: 208, color: "0xc85000"}
colors: *tomorrow-dark
```