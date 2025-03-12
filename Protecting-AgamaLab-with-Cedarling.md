# Introduction

This guide provides a comprehensive walkthrough for integrating the Cedarling(VASM) into AgamaLab for UI elements access protection.

# Steps

## Install cedarling wasm module

  `npm install @janssenproject/cedarling_wasm`

## Define new boolean environment variable

  We need to hide the AgamaLAb UI protection behind an environment variable to make it easy to  activate/desactivate it.
  - add `REACT_APP_ENFORCE_WITH_CEDARLING` to `.env.development` with value set to `true`
  - add `REACT_APP_ENFORCE_WITH_CEDARLING` to `.env.production` with value set to `false`

## Create a policy store 

  We need a policy store (eg. `AgamaLabStore`) to store the UI protection policies
  1. Create an empty repository with an initial commit on github
  1. Load that repository in that AgamaLab
  1. Create new policy store(eg. AgamaLabStore)
  1. Define schema, policies and setup TrustIssuer

## Cedarling configuration

   The basic should be similar to the below
    ```
     {
  "CEDARLING_APPLICATION_NAME": "AgamaLab",
  "CEDARLING_POLICY_STORE_URI": "https://raw.githubusercontent.com/Gasmyr/PolicyRepo/refs/heads/agama-lab-policy-designer/4c996315c8165b5f79a960bb62769c39a054ce7b8550.json",
  "CEDARLING_POLICY_STORE_ID": "4c996315c8165b5f79a960bb62769c39a054ce7b8550",
  "CEDARLING_USER_AUTHZ": "enabled",
  "CEDARLING_WORKLOAD_AUTHZ": "disabled",
  "CEDARLING_USER_WORKLOAD_BOOLEAN_OPERATION": "OR",
  "CEDARLING_MAPPING_WORKLOAD": "Workload",
  "CEDARLING_TOKEN_CONFIGS": {
    "access_token": {
      "entity_type_name": "Access_token"
    },
    "id_token": {
      "entity_type_name": "Id_token"
    },
    "userinfo_token": {
      "entity_type_name": "Userinfo_token"
    }
  }
}
    ```
## Create a `CedarlingClient` to facilitate usage

```
import initWasm, { init, Cedarling, AuthorizeResult } from '@janssenproject/cedarling_wasm'

interface MemoryMetrics {
  timestamp: number
  jsHeap: {
    used: number | null
    total: number | null
    limit: number | null
  }
  wasmMemory: {
    current: number
    peak: number | null
  }
  systemInfo: {
    deviceMemory?: number
    hardwareConcurrency: number
  }
  totalOperations: number
}

class CedarlingClient {
  private static instance: CedarlingClient
  private cedarling: Cedarling | null = null
  private initialized = false
  private wasmModule: any = null
  private memoryUsageLog: MemoryMetrics[] = []

  private constructor() {
    // Start memory logging when the client is initialized
    this.startMemoryLogging()
  }

  private startMemoryLogging() {
    // Expose WASM memory for monitoring
    if (typeof window !== 'undefined') {
      ;(window as any).cedarlingWasmMemory = this.wasmModule?.memory
    }
  }

  // Get current memory usage
  public async getMemoryMetrics(): Promise<MemoryMetrics> {
    // Initialize metrics object
    const metrics: MemoryMetrics = {
      timestamp: Date.now(),
      jsHeap: {
        used: null,
        total: null,
        limit: null,
      },
      wasmMemory: {
        current: this.wasmModule?.memory?.buffer?.byteLength || 0,
        peak: null,
      },
      systemInfo: {
        hardwareConcurrency: navigator.hardwareConcurrency,
        deviceMemory: (navigator as any).deviceMemory,
      },
      totalOperations: this.memoryUsageLog.length,
    }

    try {
      // Chrome/Edge memory info
      if ('memory' in performance) {
        const memory = (performance as any).memory
        metrics.jsHeap = {
          used: memory.usedJSHeapSize,
          total: memory.totalJSHeapSize,
          limit: memory.jsHeapSizeLimit,
        }
      }

      // Firefox/Safari device memory
      if ('deviceMemory' in navigator) {
        metrics.systemInfo.deviceMemory = (navigator as any).deviceMemory
      }

      // Modern browsers detailed memory measurement
      if ('measureUserAgentSpecificMemory' in performance) {
        try {
          const memoryMeasurement = await (performance as any).measureUserAgentSpecificMemory()
          metrics.wasmMemory.peak = memoryMeasurement.bytes
        } catch (e) {
          // Memory measurement might fail in some contexts
          console.debug('Detailed memory measurement not available')
        }
      }

      return metrics
    } catch (error) {
      // Fallback metrics if APIs fail
      console.warn('Error measuring memory:', error)
      return metrics
    }
  }

  // Helper method to format memory sizes
  private formatBytes(bytes: number): string {
    if (bytes === 0) return '0 B'
    const k = 1024
    const sizes = ['B', 'KB', 'MB', 'GB']
    const i = Math.floor(Math.log(bytes) / Math.log(k))
    return `${parseFloat((bytes / Math.pow(k, i)).toFixed(2))} ${sizes[i]}`
  }

  // Usage example
  public async logMemoryStatus(): Promise<void> {
    const metrics = await this.getMemoryMetrics()
    console.log(`Memory Status at ${new Date(metrics.timestamp).toISOString()}:
      JS Heap Used: ${metrics.jsHeap.used ? this.formatBytes(metrics.jsHeap.used) : 'N/A'}
      WASM Memory: ${this.formatBytes(metrics.wasmMemory.current)}
      Device Memory: ${metrics.systemInfo.deviceMemory ? `${metrics.systemInfo.deviceMemory}GB` : 'N/A'}
      CPU Cores: ${metrics.systemInfo.hardwareConcurrency}
      Operations: ${metrics.totalOperations}
    `)
  }

  // Log memory usage after each operation
  private async logMemoryUsage() {
    const metrics = await this.getMemoryMetrics()
    this.memoryUsageLog.push(metrics)
    // Keep only last 1000 entries to prevent memory bloat
    if (this.memoryUsageLog.length > 1000) {
      this.memoryUsageLog = this.memoryUsageLog.slice(-1000)
    }
    // Log warning if memory usage is high
    const wasmMemoryMB = metrics.wasmMemory.current / (1024 * 1024)
    if (wasmMemoryMB > 50) {
      // Warning threshold: 50MB
      console.warn(`High WASM memory usage detected: ${wasmMemoryMB.toFixed(2)}MB`)
    }
  }
  // Get memory usage history
  public getMemoryUsageHistory(): MemoryMetrics[] {
    return [...this.memoryUsageLog]
  }
  // Clear memory usage history
  public clearMemoryUsageHistory(): void {
    this.memoryUsageLog = []
  }

  // Add a method to handle memory cleanup
  public async cleanup(): Promise<void> {
    if (this.cedarling) {
      // Force garbage collection if available
      if (typeof window.gc === 'function') {
        window.gc()
      }
      // Clear our memory usage log
      this.clearMemoryUsageHistory()
      // Reset WASM memory exposure
      if (typeof window !== 'undefined') {
        ;(window as any).cedarlingWasmMemory = undefined
      }
    }
  }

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
      // Log memory usage after each authorization request
      this.logMemoryUsage()
      return result
    } catch (error) {
      console.error('Error during authorization:', error)
      // Log memory usage even on errors
      this.logMemoryUsage()
      throw error
    }
  }
}
export const cedarlingClient = CedarlingClient.getInstance()

```
## Designing high order component that will make protecting UI components easy

 ```
import React from 'react'
import { useCedarling } from './hooks/useCedarling'
import { makeUserAuthentication } from '@/frameworks/factories'
import { decodeJWT, DEFAULT_ACTION } from '@/frameworks/pages/cedar/policy/PolicyUtils'
import { Alert, AlertTitle } from '@mui/material'
import { AuthorizeResult } from '@janssenproject/cedarling_wasm'
interface ProtectedViewProps {
  actionId?: string
  resourceId: string
  children: React.ReactNode
  fallback?: React.ReactNode
  loadingFallback?: React.ReactNode
}

export function ProtectedView({
  actionId,
  resourceId,
  children,
  fallback = (
    <Alert severity='error'>
      <AlertTitle>Access Denied</AlertTitle>
      {`Something went wrong while authorizing your request. Please contact your administrator.`}
    </Alert>
  ),
  loadingFallback = <div>Loading...</div>,
}: ProtectedViewProps) {
  const { authorize, isLoading, error } = useCedarling()
  const userAuthentication = makeUserAuthentication()
  const [isAuthorized, setIsAuthorized] = React.useState(false)

  React.useEffect(() => {
    const checkAuthorization = async () => {
      const accessToken = await userAuthentication.getAccessToken()
      const idToken = await userAuthentication.getIdToken()
      console.log('Decoded accessToken: ', decodeJWT(accessToken as string))
      console.log('Decoded idToken: ', decodeJWT(idToken as string))
      console.log('user: ', await userAuthentication.getUser())
      const request = {
        tokens: {
          access_token: accessToken,
          id_token: idToken,
          userinfo_token: idToken,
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
 
##  Defining a cedarling hooks

```
import { useState, useCallback } from 'react'
import { cedarlingClient } from '../CedarlingClient'
import type { AuthorizeResult } from '@janssenproject/cedarling_wasm'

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

## 
