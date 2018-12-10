In order for this application to work, you must generate and register your own API key. This key will serve as authentication against GitHub server.

To do so, navigate to your GitHub settings and choose `Developer settings`. There, in `Personal access tokens` section, create new token with full rights set (you can actually omit rights you know you don't want to use). Copy this token and store it somewhere safe. **Please note, that this key can not be reviewed and must be re-generated in case you lost it**.

To register this key within this application upon installation you can either put it into file `api_key` in project root directory (in case you install by cloning this repository), setting it as environmental variable `GITHUB_API_KEY` or by invoking application as `github register` which will ask for the key interactively. 

**Beware, make sure no one shady gains access to it, as this key enables anyone to do anything with your GitHub account.**