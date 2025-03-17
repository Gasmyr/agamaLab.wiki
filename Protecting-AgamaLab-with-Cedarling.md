# Introduction

This guide documents the implementation of UI element access protection in AgamaLab using Cedarling (VASM). 
The integration provides granular control over UI component visibility based on user authorization policies.

# Implementation steps

## Install required dependencies

  `npm install @janssenproject/cedarling_wasm`

## Configure Vite for webassembly support

Add the following configuration to your `vite.config.ts`
```
optimizeDeps: {
    exclude: ['@janssenproject/cedarling_wasm'],
  }
```

## Configure environment variable

 Define environment variables to toggle UI protection features:

  - add `REACT_APP_ENFORCE_WITH_CEDARLING` to `.env.development` with value set to `true`
  - add `REACT_APP_ENFORCE_WITH_CEDARLING` to `.env.production` with value set to `false`

##  Setup the policy store 

  We need a policy store (eg. `AgamaLabStore`) to store the UI protection policies
  This is temporary policy store [link](https://raw.githubusercontent.com/Gasmyr/PolicyRepo/refs/heads/agama-lab-policy-designer/4c996315c8165b5f79a960bb62769c39a054ce7b8550.json).

 Below a simple actions diagram for the use case.
 It is simple because the idea is just to handle UI Elements visibility depending on the authenticated user.
 
 ![image](https://github.com/user-attachments/assets/ac35a575-b5d4-4d8e-a5c6-90004376f2ea)


## Configure Cedarling Bootstrap

Create a configuration object with the following parameters:

```
     {
  "CEDARLING_APPLICATION_NAME": "AgamaLab",
  "CEDARLING_POLICY_STORE_URI": "https://raw.githubusercontent.com/Gasmyr/PolicyRepo/refs/heads/agama-lab-policy-designer/4c996315c8165b5f79a960bb62769c39a054ce7b8550.json",
  "CEDARLING_POLICY_STORE_ID": "4c996315c8165b5f79a960bb62769c39a054ce7b8550",
  "CEDARLING_USER_AUTHZ": "enabled",
  "CEDARLING_WORKLOAD_AUTHZ": "disabled",
  "CEDARLING_USER_WORKLOAD_BOOLEAN_OPERATION": "OR",
  "CEDARLING_MAPPING_WORKLOAD": "Workload",
}
```

`CEDARLING_POLICY_STORE_URI` is the URI of the store containing the policies.

## Create a `CedarlingClient` Class

This class implements a singleton pattern for managing Cedar authorization using WebAssembly (WASM), providing a centralized way to initialize the Cedar policy engine and perform authorization checks. It wraps the `@janssenproject/cedarling_wasm` module to handle policy evaluation through a single, reusable instance that can be accessed throughout the application.

```
import initWasm, { init, Cedarling, AuthorizeResult } from '@janssenproject/cedarling_wasm'

class CedarlingClient {
  private static instance: CedarlingClient
  private cedarling: Cedarling | null = null
  private initialized = false
  private wasmModule: any = null

  private constructor() {}

  static getInstance(): CedarlingClient {
    if (!CedarlingClient.instance) {
      CedarlingClient.instance = new CedarlingClient()
    }
    return CedarlingClient.instance
  }

  async initialize(policyStoreConfig: any): Promise<void> {
    if (!this.initialized) {
      this.wasmModule = await initWasm()
      console.log('WASM initialized', this.wasmModule)
      this.cedarling = (await init(policyStoreConfig)) as unknown as Cedarling
      this.initialized = true
    }
  }

  async authorize(request: any): Promise<AuthorizeResult> {
    if (!this.cedarling || !this.initialized) {
      throw new Error('Cedarling not initialized')
    }
    try {
      const result = await this.cedarling.authorize(request)
      return result
    } catch (error) {
      console.error('Error during authorization:', error)
      throw error
    }
  }
}
export const cedarlingClient = CedarlingClient.getInstance()

```

## Initialize cedarling on `App.tsx`

```

function App() {
  useEffect(() => {
    if (
      import.meta.env.REACT_APP_ENFORCE_WITH_CEDARLING &&
      import.meta.env.REACT_APP_ENFORCE_WITH_CEDARLING === 'true'
    ) {
      cedarlingClient.initialize(bootstrap).catch(console.error)
    }
  }, [])

  sessionChecker()
  return (
    <RecoilRoot>
      <HelmetProvider>
        <BrowserRouter basename={import.meta.env.BASE_URL}>
          <ThemeProvider>
            <ScrollToTop />
            <Router />
            <Loader />
          </ThemeProvider>
        </BrowserRouter>
      </HelmetProvider>
    </RecoilRoot>
  )
}
```

## Create a React hook

This Reack hook provides authorization functionality using the `Cedarling client`, with the ability to enforce authorization checks when enabled through environment variables. The hook manages loading and error states while processing authorization requests, and returns a boolean or AuthorizeResult indicating whether the authorization was successful.

```
import { useState, useCallback } from 'react'
import { cedarlingClient } from '../CedarlingClient'
import type { AuthorizeResult } from '@janssenproject/cedarling_wasm'
import { decodeJWT } from '@/frameworks/pages/cedar/policy/PolicyUtils'

export function useCedarling() {
  const [isLoading, setIsLoading] = useState(false)
  const [error, setError] = useState<Error | null>(null)
  const authorize = useCallback(async (request: any): Promise<AuthorizeResult | boolean> => {
    setIsLoading(true)
    setError(null)
    try {
      if (
        import.meta.env.REACT_APP_ENFORCE_WITH_CEDARLING &&
        import.meta.env.REACT_APP_ENFORCE_WITH_CEDARLING === 'true'
      ) {
        console.log('Enforcing Cedarling authorization')
        console.log('Request: ', request)
        console.log('Decoded accessToken: ', decodeJWT(request.tokens.access_token as string))
        console.log('Decoded idToken: ', decodeJWT(request.tokens.id_token as string))
        console.log('Decoded userInfo: ', decodeJWT(request.tokens.userinfo_token as string))
        return await cedarlingClient.authorize(request)
      }
      return true
    } catch (err) {
      const error = err instanceof Error ? err : new Error('Authorization failed')
      setError(error)
      throw error
    } finally {
      setIsLoading(false)
    }
  }, [])
  return { authorize, isLoading, error }
}
```

## Designing high order component that will make protecting UI components easy

### ProtectedSection

This ProtectedSection component is a React wrapper that controls access to UI components based on user authorization. It takes a resource ID and optional action ID, checks if the user has permission to access that resource using Cedar authorization, and either displays the protected content (children) if authorized or shows a fallback component (typically an error message) if access is denied.

 ```
import React from 'react'
import { useCedarling } from './hooks/useCedarling'
import { makeUserAuthentication } from '@/frameworks/factories'
import { DEFAULT_ACTION } from '@/frameworks/pages/cedar/policy/PolicyUtils'
import { Alert, AlertTitle } from '@mui/material'
interface ProtectedSectionProps {
  actionId?: string
  resourceId: string
  children: React.ReactNode
  fallback?: React.ReactNode
  loadingFallback?: React.ReactNode
}

export function ProtectedSection({
  actionId,
  resourceId,
  children,
  fallback = (
    <Alert severity='error'>
      <AlertTitle>Access Denied</AlertTitle>
      {`Please contact your administrator.`}
    </Alert>
  ),
  loadingFallback = <div>Loading...</div>,
}: ProtectedSectionProps) {
  const { authorize, isLoading, error } = useCedarling()
  const userAuthentication = makeUserAuthentication()
  const [isAuthorized, setIsAuthorized] = React.useState(false)

  React.useEffect(() => {
    const checkAuthorization = async () => {
      const accessToken = await userAuthentication.getAccessToken()
      const idToken = await userAuthentication.getIdToken()
      const userInfo = await userAuthentication.getUserInfoToken()
      const request = {
        tokens: {
          access_token: accessToken,
          id_token: idToken,
          userinfo_token: userInfo,
        },
        action: actionId ? `AgamaLab::Action::"${actionId}"` : DEFAULT_ACTION,
        resource: { type: 'UIComponent', id: resourceId, name: resourceId },
        context: {},
      }
      try {
        const result = await authorize(request)
        setIsAuthorized(typeof result === 'boolean' ? result : result.decision)
      } catch (err) {
        setIsAuthorized(false)
      }
    }
    checkAuthorization()
  }, [authorize, actionId, resourceId])
  if (isLoading) return <>{loadingFallback}</>
  if (error) return <div>Error: {error?.message}</div>
  if (!isAuthorized) return <>{fallback}</>
  return <>{children}</>
}

 ```
### ProtectedButton

This ProtectedButton component is a React wrapper that controls the visibility of its child elements based on user authorization permissions. It checks if the user has the required permissions for a specific action and resource using Cedar authorization, only rendering its children if the user is authorized, otherwise showing nothing or a loading state.

```
import React from 'react'
import { useCedarling } from './hooks/useCedarling'
import { makeUserAuthentication } from '@/frameworks/factories'
import { DEFAULT_ACTION } from '@/frameworks/pages/cedar/policy/PolicyUtils'

function ProtectedButton({
    actionId,
    resourceId,
    children,
    loadingFallback = <div>Loading...</div>,
  }:any) {
    const { authorize, isLoading, error } = useCedarling()
    const userAuthentication = makeUserAuthentication()
    const [isAuthorized, setIsAuthorized] = React.useState(false)
  
    React.useEffect(() => {
      const checkAuthorization = async () => {
        const accessToken = await userAuthentication.getAccessToken()
        const idToken = await userAuthentication.getIdToken()
        const userInfo = await userAuthentication.getUserInfoToken()
        const request = {
          tokens: {
            access_token: accessToken,
            id_token: idToken,
            userinfo_token: userInfo,
          },
          action: actionId ? `AgamaLab::Action::"${actionId}"` : DEFAULT_ACTION,
          resource: { type: 'UIComponent', id: resourceId, name: resourceId },
          context: {},
        }
        try {
          const result = await authorize(request)
          setIsAuthorized(typeof result === 'boolean' ? result : result.decision)
        } catch (err) {
          setIsAuthorized(false)
        }
      }
      checkAuthorization()
    }, [authorize, actionId, resourceId])
    if (isLoading) return <>{loadingFallback}</>
    if (error) return <></>
    if (!isAuthorized) return <></>
    return <>{children}</>
}

export default ProtectedButton
```
 

# Using high order components to protect any desired UI elements

At this stage the remaining work is just to identified the elements that need UI access protection and wrap 
them with either `ProtectedSection` or `ProtectedButton`.

```
<ProtectedButton
   actionId='AGAMALAB::Action::"View"'
   resourceId='PolicyDesigner'
    >
     <Button type='submit' variant={'contained'} title='Save policy code on GitHub'>
        <Iconify icon={'material-symbols:save'} /> Save
     </Button>
</ProtectedButton>
```

