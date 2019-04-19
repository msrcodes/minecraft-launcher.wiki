# Advanced pack.json features
## Author name(s)
Author names can be added to your pack using the `author` attribute. An example of this is shown below.
```json
{
  "pack_name": "My awesome pack",
  "location": "http://example.com/pack.zip",
  "mc_ver": "1.11.2",
  "forge_ver": "13.20.1.2386",
  "author": "Paul and Barry"
}
```
## Pack description
A pack description can be added to your pack using the `desc` attribute. An example of this is shown below.
```json
{
  "pack_name": "My awesome pack",
  "location": "http://example.com/pack.zip",
  "mc_ver": "1.11.2",
  "forge_ver": "13.20.1.2386",
  "desc": "This is a very awesome pack.\n\nThis is a new paragraph. Still awesome though."
}
```
## Pack icon
A pack icon can be added to your pack using the `icon` attribute. An example of this is shown below.
```json
{
  "pack_name": "My awesome pack",
  "location": "http://example.com/pack.zip",
  "mc_ver": "1.11.2",
  "forge_ver": "13.20.1.2386",
  "pack_icon": "http://example.com/pack_icon.png"
}
```
Don't have a pack icon yet? Are you lacking artistic flare? Never fear, we have some pack icons built in to the launcher that you can reference. Just set the `pack_icon` attribute to one of the following values:

* `red`
* `orange`
* `yellow`
* `green`
* `blue`
* `indigo`
* `violet`
