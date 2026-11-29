# SvelteKit Adapter AWS

This project contains a SvelteKit adapter to deploy SvelteKit to AWS using AWS-CDK.

## How to use?

1. Create a SvelteKit project "my-app" - `npm create svelte@latest my-app`
2. `cd my-app`
3. `npm install`
4. `npm install -D sveltekit-adapter-aws`
5. edit **svelte.config.js**

## Basic setup example

**svelte.config.js**

```javascript
import { adapter } from 'sveltekit-adapter-aws';
import preprocess from 'svelte-preprocess';

export default {
  preprocess: preprocess(),
  kit: {
    adapter: adapter({
      autoDeploy: true,
    }),
  },
};
```

## Architecture

![Architecture](architecture.png)

## Configuration

```typescript
export interface AWSAdapterProps {
  cdkProjectPath?: string; // AWS-CDK App file path for AWS-CDK custom deployment applications (e.g. ${process.cwd()}/deploy.js)
  artifactPath?: string; // Build output directory (default: build)
  autoDeploy?: boolean; // Should automatically deploy in SvelteKit build step (default: false)
  stackName?: string; // AWS-CDK CloudFormation Stackname (default: AWSAdapterStack-Default)
  esbuildOptions?: any; // Override or extend default esbuild options. Supports `external` (default `['node:*']`), `format` (default `cjs`), `target` (default `node16`), `banner` (default `{}`).
  FQDN?: string; // Full qualified domain name of CloudFront deployment (e.g. demo.example.com)
  MEMORY_SIZE?: number; // Memory size of SSR lambda in MB (default 128 MB)
  LOG_RETENTION_DAYS?: number; // Log retention in days of SSR lambda (default 7 days)
  zoneName?: string; // The name of the hosted zone in Route 53 (defaults to the TLD from the FQDN)
  defaultStaticBehaviour?: boolean; // Use S3 as default CloudFront behavior instead of SSR Lambda (default: false)
  redirectNonWwwToWww?: boolean; // Redirect apex domain to www.<domain> via CloudFront Function 301 when FQDN starts with "www." (default: false)
  requestFunctionCode?: string; // Custom CloudFront Functions JS 2.0 VIEWER_REQUEST code for S3 behaviors
  responseFunctionCode?: string; // Custom CloudFront Functions JS 2.0 VIEWER_RESPONSE code for S3 behaviors
}
```

### Non-www to www Redirect (`redirectNonWwwToWww`)

When `redirectNonWwwToWww: true` is set and `FQDN` starts with `www.` (e.g. `www.example.com`), CloudFront redirects requests for the apex domain (`example.com`) to `https://www.example.com` with a `301 Moved Permanently` (preserving path and query string).

Because CloudFront allows only one `VIEWER_REQUEST` function per cache behavior:
- If you do **not** provide `requestFunctionCode`, the adapter automatically attaches the redirect logic to both SSR and S3 behaviors (injecting it into the built-in static request function when `defaultStaticBehaviour: true`).
- If you **do** provide custom `requestFunctionCode` while `redirectNonWwwToWww: true` (with a `www.` `FQDN`), you **must** include the `//--{{redirectSnippet}}--` placeholder inside your `handler` before the `return` statement (ideally before any URI rewriting). Synthesis will throw an error if the placeholder is missing.

Example custom `requestFunctionCode`:

```javascript
function handler(event) {
  const request = event.request;
  //--{{redirectSnippet}}--
  // Your custom request logic here...
  return request;
}
```

## Example usages

- [Basic](https://github.com/MikeBild/sveltekit-adapter-aws-basic-example)
- [Advanced](https://github.com/MikeBild/sveltekit-adapter-aws-advanced-example)
- [Full Workshop Example](https://github.com/MikeBild/serverless-workshop-sveltekit)
