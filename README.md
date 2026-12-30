This is the [Biome](https://biomejs.dev/) configuration used by
[John
Karahalis](https://www.johnkarahalis.com)
in his personal projects.

## Usage

### Using this config as your only Biome config

1. Run `npm install --save-dev @openjck/biome-config`.
   - A supported version of `@biomejs/biome` will automatically be installed if
     you are using npm v7+ because it is listed as a `peerDependency` of this
     package.
2. Run `npx biome init --jsonc`.
3. Edit _biome.jsonc_.
   1. Remove all properties and their values except for `$schema`.
   2. Add the following line directly below the `$schema` line:
      `"extends": ["@openjck/biome-config"],`

### Extending this config in your existing Biome config

1. Install this config by running
   `npm install --save-dev @openjck/biome-config`.
2. Add the following line to your Biome config:
   `"extends": ["@openjck/biome-config"],`
