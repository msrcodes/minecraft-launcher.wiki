# How to create a pack
## Step 1: Create a pack JSON file
### Basic
The bare minimum your pack.json should contain is:
```json
{
  "pack_name": "My awesome pack",
  "location": "http://example.com/pack.zip",
  "mc_ver": "1.11.2",
  "forge_ver": "13.20.1.2386"
}
```
The `pack_name` attribute is used to set the name that should be displayed by the launcher when your pack is selected. The `location` attribute points to the URL of your modpack `zip` file. The `mc_ver` attribute is the version of Minecraft that the pack runs on, whilst the `forge_ver` attribute is the version of Minecraft forge to be installed.

**If any of these attributes are missing the pack JSON is invalid and will not run.**

Using this method will cause the user to download your pack on **every** launch, regardless of whether or not your pack has actually updated. This is **bad practice**.
### Versioning
To prevent your users from having to redownload your pack, it is good practice to use some form of version control.
#### Simple Versioning
```json
{
  "pack_name": "My awesome pack",
  "location": "http://example.com/pack.zip",
  "latest_ver": "1.0.0",
  "mc_ver": "1.11.2",
  "forge_ver": "13.20.1.2386"
}
```
In the above example, when a user launches your pack the launcher will compare the installed version of your pack to the version in your pack.json. If they are different, the launcher will download the new version of your pack. This means that it is only possible for your users to obtain the latest version of your pack, regardless of the version that their world or server is using.
#### Multiple Versioning
```json
{
  "pack_name": "My awesome pack",
  "latest_ver": "1.0.0",
  "mc_ver": "1.11.2",
  "forge_ver": "13.20.1.2386",
  "versions": {
    "0.0.0": {
      "location": "http://example.com/pack000.zip"
    },
    "0.1.0": {
      "location": "http://example.com/pack010.zip"
    },
    "1.0.0": {
      "location": "http://example.com/pack100.zip"
    }
  }
}
```
In the above example, the when a user launches your pack they will be prompted to update if their installed version of your pack is different to that in your pack.json. However, they will also be prompted with a drop-down list of all available pack versions for them to choose from.
#### Branches
```json
{
  "pack_name": "My awesome pack",
  "latest_ver": {
    "release": "1.1.0",
    "beta": "1.2.0",
    "alpha": "0.0.0"
  },
  "mc_ver": "1.11.2",
  "forge_ver": "13.20.1.2386",
  "versions": {
    "0.0.0": {
      "location": "http://example.com/pack000.zip",
      "release_type": "alpha"
    },
    "0.1.0": {
      "location": "http://example.com/pack010.zip",
      "release_type": "beta"
    },
    "1.0.0": {
      "location": "http://example.com/pack100.zip",
      "release_type": "release"
    },
    "1.1.0": {
      "location": "http://example.com/pack110.zip",
      "release_type": "release"
    },
    "1.2.0": {
      "location": "http://example.com/pack120.zip",
      "release_type": "beta"
    }
  }
}
```
In the above example, a `release_type` attribute has been added to each version, indicating to your users whether a build is either of alpha, beta or release quality. Note that the `latest_ver` attribute has been changed accordingly.
In this scenario, the user will be provided with 4 options for installation:
* **Latest Release Version**: the launcher will always install the latest build of release quality, regardless of any other version.
* **Latest Beta Version**: the launcher will install the latest beta build of a pack, unless there is a release build with a higher version number.
* **Latest Alpha Version**: the launcher will install the latest alpha build of a pack, unless there is a beta or release build with a higher version number. In this scenario, the most recent version - regardless of build quality - will always be installed.
* **Custom Install**: the user will be able to choose which version is installed.

Note that the **only** valid `release_type` values are `release`, `beta` and `alpha`.

## Step 2: Upload the pack.json to a file hosting platform
After creating your pack.json, you need to upload it to a file hosting platform of your choice. The URL you give to users must be a direct link to the file, **not** a link to download the file. The URL will end in `.json` if you have done this correctly.
## Step 3: Add the pack to your launcher
Go to the "add a pack" page and insert the URL to your pack.json. It really is that simple!
