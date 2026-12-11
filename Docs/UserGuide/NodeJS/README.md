# Node.js user guide

## Setup

Use Node.js 24 or later. Once a version is on npm, install it with `npm install vessel-storage` for the latest stable version or `npm install vessel-storage@next` for a prerelease. npm resolves the platform package through optional dependencies. Keep optional dependencies enabled.

You can also download the two matching tarballs from GitHub Releases or build them from source. For example, run this command on Windows x64 with both tarballs in `artifacts/npm`. [GitHub Releases](https://github.com/noyzone99/Vessel/releases) · [Build the npm packages](../BuildFromSource.md#build-the-nodejs-packages)

```sh
npm install ./artifacts/npm/vessel-storage-0.0.1-alpha.1.tgz ./artifacts/npm/vessel-storage-win32-x64-0.0.1-alpha.1.tgz
```

## Write and read an object

Save this example as `example.mjs` and run `node example.mjs`.

```js
import { Buffer } from 'node:buffer';
import { Readable } from 'node:stream';
import { pipeline } from 'node:stream/promises';
import { Vessel } from 'vessel-storage';

const vessel = await Vessel.open('my-store');
try {
  const key = 'documents/hello.txt';
  await pipeline(Readable.from([Buffer.from('Hello from Vessel!', 'utf8')]),
    vessel.createWriteStream(key, { overwrite: true }));
  const content = vessel.createReadStream(key).setEncoding('utf8');
  let stored = '';
  for await (const chunk of content) {
    stored += chunk;
  }
  console.log(stored);
} finally {
  await vessel.close();
}
```

It prints `Hello from Vessel!`. The overwrite option lets you rerun it with the same store and key. For TypeScript, install `@types/node` for your Node.js major and use `module: "NodeNext"` so TypeScript follows the package exports. JavaScript CommonJS callers can use `const { Vessel } = require('vessel-storage')`.

## Common tasks

### Stream files

```js
import { createReadStream, createWriteStream } from 'node:fs';
import { pipeline } from 'node:stream/promises';
import { Vessel } from 'vessel-storage';

const vessel = await Vessel.open('./store');
try {
  await pipeline(createReadStream('input.bin'),
    vessel.createWriteStream('archive/input', { compression: 'zstd', overwrite: true }));
  await pipeline(vessel.createReadStream('archive/input'), createWriteStream('output.bin'));
} finally {
  await vessel.close();
}
```

Use `getMetadata(key)` to read metadata, `keys(prefix)` to find objects and `delete(key)` to remove one.

## See also

- [Node.js API reference](../../ApiReferences/NodeJS/README.md)
- [Shared storage behavior](../Storage.md)
