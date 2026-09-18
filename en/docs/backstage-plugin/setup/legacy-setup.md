# Legacy System Setup

Make sure you have completed the [Installation and Configuration](./installation-and-configuration.md) steps before proceeding here.

If your Backstage application is still using the legacy backend or frontend systems, follow these instructions to configure the WSO2 API Platform plugins.

## Legacy Backend

**1. Update packages/backend/src/index.ts**

```typescript
import wso2ApiPlatform from './plugins/wso2-api-platform';

const wso2ApiPlatformEnv = useHotMemoize(module, () => createEnv('wso2-api-platform'));

apiRouter.use('/wso2-api-platform', await wso2ApiPlatform(wso2ApiPlatformEnv));

export default async function createPlugin(
  env: PluginEnvironment,
): Promise<Router> {
  const builder = await CatalogBuilder.create({
    ...env,
    scheduler: {
      ...env.scheduler,
      cancelTask: async () => {},
    },
  });
  // ... other code
```

**2. Update packages/backend/src/plugins/catalog.ts**

```typescript
import { Wso2ApiEntityProvider } from '@wso2/backstage-plugin-catalog-backend-module-wso2-api-platform';
import { readTaskScheduleDefinitionFromConfig } from '@backstage/backend-tasks';

// ... other code

const provider = Wso2ApiEntityProvider.fromConfig(env.config, {
  id: 'wso2-publisher-apis',
  logger: env.logger,
});
builder.addEntityProvider(provider);

env.scheduler.createScheduledTaskRunner(
  readTaskScheduleDefinitionFromConfig(
    env.config.getConfig('catalog.providers.wso2ApiPlatform.schedule'),
  ),
).run({
  id: provider.getProviderName(),
  fn: async () => provider.run(),
});
```

**3. Create packages/backend/src/plugins/wso2-api-platform.ts**

```typescript
import { CatalogClient } from '@backstage/catalog-client';
import { IdentityApiGetIdentityRequest } from '@backstage/plugin-auth-node';
import { Router } from 'express';
import { PluginEnvironment } from '../types';

// The installed WSO2 backend package exposes a new-backend feature publicly.
// This app still uses the legacy backend, so we bridge to its compiled router.
const { createRouter } =
  require('@wso2/backstage-plugin-wso2-api-platform-backend/dist/service/router.cjs.js') as {
    createRouter(options: {
      auth: unknown;
      catalog: unknown;
      httpAuth: unknown;
      logger: PluginEnvironment['logger'];
      config: PluginEnvironment['config'];
    }): Promise<Router>;
  };

export default async function createPlugin(
  env: PluginEnvironment,
): Promise<Router> {
  const catalog = new CatalogClient({ discoveryApi: env.discovery });

  return await createRouter({
    auth: {
      getOwnServiceCredentials: async () => ({}),
      getPluginRequestToken: async () => ({ token: '' }),
    },
    catalog,
    httpAuth: {
      credentials: async (
        req: IdentityApiGetIdentityRequest['request'],
      ) => {
        if (env.identity) {
          await env.identity.getIdentity({ request: req });
        }
        return {};
      },
    },
    logger: env.logger,
    config: env.config,
  });
}
```

## Legacy Frontend

**1. Register the API Client**

In packages/app/src/api.ts:

```tsx
import {
  AnyApiFactory,
  configApiRef,
  createApiFactory,
  discoveryApiRef,
  fetchApiRef,
} from '@backstage/core-plugin-api';
import {
  Wso2ApiPlatformClient,
  wso2ApiPlatformApiRef,
} from '@wso2/backstage-plugin-wso2-api-platform';

export const apis: AnyApiFactory[] = [
  // ... other APIs
  createApiFactory({
    api: wso2ApiPlatformApiRef,
    deps: { discoveryApi: discoveryApiRef, fetchApi: fetchApiRef },
    factory: ({ discoveryApi, fetchApi }) =>
      new Wso2ApiPlatformClient({ discoveryApi, fetchApi }),
  }),
];
```

**2. Add the WSO2 API Platform Route**

In packages/app/src/App.tsx:

```tsx
import {
  Wso2ApiPlatformPage,
} from '@wso2/backstage-plugin-wso2-api-platform';

// ...
const routes = (
  <FlatRoutes>
    {/* ... other routes */}
    <Route path="/wso2-api-platform" element={<Wso2ApiPlatformPage />} />
  </FlatRoutes>
);
```

**3. Add the Sidebar Item**

In packages/app/src/components/Root/Root.tsx (or packages/app/src/root.ts depending on your Backstage version):

```tsx
import CloudIcon from '@material-ui/icons/Cloud';

// ...
export const Root = ({ children }: PropsWithChildren<{}>) => (
  <SidebarPage>
    <Sidebar>
      {/* ... other items */}
      <SidebarItem
        icon={CloudIcon}
        to="wso2-api-platform"
        text="WSO2 API Platform"
      />
    </Sidebar>
    {children}
  </SidebarPage>
);
```

**4. Update the Entity Pages**

In packages/app/src/components/catalog/EntityPage.tsx:

Import the necessary WSO2 components:

```tsx
import {
  EntityWso2ApiDefinitionCard,
  EntityWso2DocumentsCard,
  EntityWso2McpToolsTab,
  EntityWso2OverviewTab,
  isApiProductEntity,
  isMcpEntity,
  isWso2Api,
} from '@wso2/backstage-plugin-wso2-api-platform';
```

Define the helper function:

```tsx
const isNotWso2Api = (entity: Entity) => !isWso2Api(entity);
```

Modify the existing apiPage layouts to use if={isNotWso2Api} for existing routes and add the WSO2-specific layouts:

```tsx
const apiPage = (
  <EntityLayout>
    <EntityLayout.Route path="/" title="Overview" if={isNotWso2Api}>
      {/* Existing overview content */}
    </EntityLayout.Route>

    <EntityLayout.Route path="/definition" title="Definition" if={isNotWso2Api}>
      {/* Existing definition content */}
    </EntityLayout.Route>

    {/* Add the WSO2 specific layouts */}
    <EntityLayout.Route path="/" title="Overview" if={isWso2Api}>
      <Grid container spacing={3}>
        <Grid item xs={12}>
          <EntityWso2OverviewTab />
        </Grid>
        <EntitySwitch>
          <EntitySwitch.Case if={isMcpEntity}>
            <Grid item xs={12}>
              <EntityWso2McpToolsTab />
            </Grid>
          </EntitySwitch.Case>
        </EntitySwitch>
      </Grid>
    </EntityLayout.Route>

    <EntityLayout.Route path="/definition" title="Definition" if={isWso2Api}>
      <Grid container spacing={3}>
        <Grid item xs={12}>
          <EntityWso2ApiDefinitionCard />
        </Grid>
      </Grid>
    </EntityLayout.Route>

    <EntityLayout.Route path="/docs" title="Docs" if={isWso2Api}>
      <Grid container spacing={3}>
        <Grid item xs={12}>
          <EntityWso2DocumentsCard />
        </Grid>
      </Grid>
    </EntityLayout.Route>
  </EntityLayout>
);
```

`EntityWso2ApiDefinitionCard` is a back-compat alias for `EntityWso2ApiDefinitionTab` — both names work.

!!! note "API Product resource views are not available on the legacy frontend in this release"
    The dedicated API Product resources component has been removed from the package's public exports. `isApiProductEntity` is still exported if you want to branch on API Products yourself, but there is currently no drop-in card for their resources outside the New Frontend System.

## Gateway API features on the legacy frontend

[Documents](../gateway-apis/documents.md), [API definitions](../gateway-apis/api-definitions.md), and [publishing to the API Portal](../gateway-apis/publish-to-api-portal.md) for gateway-discovered APIs all render inside the same `EntityWso2DocumentsCard` and `EntityWso2ApiDefinitionCard`/`EntityWso2OverviewTab` components used above — they are not part of the New Frontend System's extension mechanism. If you're wiring entity pages manually as shown here, these features work exactly as documented, with no extra setup.
