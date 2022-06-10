## Manual deployment steps

### 1. Tag release

```
GH_TOKEN=YOURE_PERSONAL_GITHUB_TOKEN_HERE npx semantic-release --no-ci
```

### 2. Publish Storybook to gh-pages

https://kyndryl-digital.github.io/kyndryl-design-system/

```
npm run publish
``` 

Alternative option...
```
npm run build:storybook 
npx gh-pages -d storybook-static
```

### 3. Production build

```
PUBLIC_URL=https://kds.kyndryl.com/v2/ npm run build
```

#### For Adobe DAM (this will be going away once NetStorage hosting is active)

```
PUBLIC_URL=https://www.kyndryl.com/content/dam/kyndryl-apps/navigation/v2/ npm run build
```

1. Login to Adobe Cloud
2. Navigation to **KyndrylProgram**
3. Open **kyndryl-program-prod** environment
4. Navigation to **Assets > Files > kyndryl-apps > navigation > v2** (Make sure the version number matches the semantic release major version from step 1)
5. Drag all of the files from your `./build` folder over to Adobe DAM 
6. When prompted select "Create Version"
7. Wait a few minutes
8. Select all and click "Quick Publish" (May take some time to fully publish and for caches to clear)

