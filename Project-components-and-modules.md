# Project components

**Most project components are organised in their own module**
- Recordmanagement
- Filemanagement
- Collab

**Other modules**:
- app
- core
- shared
- CustomMaterial

**Not a module**: 
- usermanagement
- statistics

both of these are integrated into core.

# Modules

## App module
The basic entry module. This only works as base module and has no own components. 
Authorisation and authentication is handled here. 

## Core module
This is the core module which is like the name implies core to the application. This if loaded first, other modules are lazy-loaded (only loaded after core download is finished) but also preloaded (after core is completely downloaded).

## Recordmanagement module
Bundles everything regarding records together.

## Filemanagement module
Everything regarding filemanagement itself. Down- and uploading are handled in separate service (because needed in recordmanagement too).

## Collab module
Components for collab feature, some need to be integrated into recordmanagement later (maybe just put them in shared).

## Shared
Used for sharing components which are used in the other modules.

## CustomMaterial module
Bundles all needed material components.


