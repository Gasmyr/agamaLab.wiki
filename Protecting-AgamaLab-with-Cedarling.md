# Introduction

This guide provides a comprehensive walkthrough for integrating the Cedarling(VASM) into AgamaLab for UI elements access protection.

# Steps

## Install cedarling wasm module
   `npm install @janssenproject/cedarling_wasm`
## Define new boolean environment variable
  We need to hide the AgamaLAb UI protection behind an environment variable to make it easy to  activate/desactivate it.
  - add `REACT_APP_ENFORCE_WITH_CEDARLING` to `.env.development` with value set to `true`
  - add `REACT_APP_ENFORCE_WITH_CEDARLING` to `.env.production` with value set to `false`
## 
