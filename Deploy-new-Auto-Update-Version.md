## auto_updater.json

A file named auto_updater.json needs to be placed in the root of your repo.

This file should contain at least a url key, pointing to the .zip file URL in your latest release. 

```json
{
    "url": "http://mycompany.com/myapp/releases/myrelease",
    "name": "Version 1.0.0",
    "notes": "Theses are some release notes innit",
    "pub_date": "2013-09-18T12:29:53+01:00"
}
```

## Publishing a new release on Github

When you create a new release on GitHub this is what you should think of:

The tag needs to be a valid semver version.

### Mac apps:

Your .app must be signed and zip compressed.
Update your auto_updater.json file to point to the newly uploaded zipped .app.