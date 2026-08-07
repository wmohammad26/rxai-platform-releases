# RXAI Platform — installers

Published builds of the RXAI Platform desktop application.

This repository holds **installers only**. The application source is private.

It is public for one reason: the app checks this repository for updates, and a
private repository would require shipping a GitHub access token inside the
application installed on every pharmacy's computer.

## Installing

Download the latest `.exe` from [Releases](../../releases) and run it.

Once installed, the application checks for updates on its own. New versions
download in the background and install the next time the application is closed —
it will not restart itself while someone is working.
