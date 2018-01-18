All you need is Android Studio 3.+ and the corresponding SDKs installed.

Before being able to execute the Build Script you will need to create two files:

1. ~/mobile/debug.secrets
2. ~/mobile/release.secrets

The contents can be equal or depending on your needs vary but the following key/layout is mandatory:
`GMAPS_API_KEY=YOUR_GMAPS_API_KEY`
You can specify depending on your keys if you want to use the same Google Maps Api Key for both build types or one for each.