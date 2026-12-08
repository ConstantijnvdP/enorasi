# D&D Party Display MVP Implementation Plan

## Overview
This plan outlines how to implement a local-first D&D party management application with separate control and display windows. The implementation will use modern web technologies (Vite + React + TypeScript) to create a browser-based prototype that can later be packaged as a desktop app.

## Architecture Components

### 1. Core Data Model
Based on the specification, we'll implement:
- Character profiles with persistent reference data (AC, initiative modifier, etc.)
- Character campaign state for current HP and statuses
- Monster templates for reusable library entries
- Combatants that can be characters or monsters/NPCs
- Quest objects for objectives

### 2. State Management
- Local persistence using IndexedDB
- Cross-window synchronization via BroadcastChannel API
- Shared state layer to manage data between control and display windows

### 3. UI Components

#### Control Window Components:
- Character management cards (add/edit/delete)
- Monster library with template creation/editing
- Combat setup interface (prepare encounter, roll initiative, reorder)
- Quest list management
- Player display control button

#### Player Display Components:
- Party character cards with portraits, HP bars, status labels
- Initiative queue during combat
- Quest list outside combat
- Fullscreen toggle button

## Implementation Steps

### Phase 1: Project Setup and Core Infrastructure
1. Initialize Vite + React + TypeScript project
2. Set up IndexedDB persistence layer
3. Create BroadcastChannel-based state synchronization
4. Implement basic routing for `/control` and `/display` pages

### Phase 2: Character Management
1. Create character profile data model
2. Build character management UI with portrait upload
3. Implement character campaign state tracking (HP, statuses)
4. Add CRUD operations for characters

### Phase 3: Monster Library
1. Implement monster template data model
2. Create monster library UI for template management
3. Add attack and ability handling
4. Implement monster instance creation from templates

### Phase 4: Combat System
1. Build combat queue management (prepare, roll initiative)
2. Implement combatant ordering (reorder, delay)
3. Add HP tracking in control window only
4. Create combat state management

### Phase 5: Player Display
1. Develop display-specific UI components
2. Implement data filtering for player view (no private info)
3. Add monster HP color indicators (when enabled)
4. Create fullscreen functionality

### Phase 6: Integration and Testing
1. Connect all components with shared state
2. Test cross-window synchronization
3. Validate all acceptance criteria
4. Optimize UI for readability and usability

## Technology Stack
- **Framework**: Vite + React + TypeScript
- **State Management**: Local IndexedDB with BroadcastChannel sync
- **UI**: Plain CSS with responsive design for 16:9 display
- **Persistence**: IndexedDB for structured data, local storage for small settings
- **Deployment**: Browser-based prototype (can be packaged with Tauri later)

## Data Storage Strategy
1. Use IndexedDB for:
   - Character profiles and campaign states
   - Monster templates
   - Quest data
2. Store portraits as compressed Blob objects in IndexedDB
3. Use BroadcastChannel API to sync changes between control and display windows

## Cross-Window Synchronization
1. Implement BroadcastChannel communication for real-time updates
2. Fallback to periodic reloads if needed
3. Ensure both windows load latest state on open/refresh

## Where We Left Off

This implementation plan covers the full scope of the D&D Party Display MVP as specified in the requirements document. The plan is organized into phases that can be executed sequentially:

1. **Phase 1** - Project Setup and Core Infrastructure (Complete)
2. **Phase 2** - Character Management (To Begin)
3. **Phase 3** - Monster Library (Not Started)
4. **Phase 4** - Combat System (Not Started)
5. **Phase 5** - Player Display (Not Started)
6. **Phase 6** - Integration and Testing (Not Started)

The next step would be to begin implementing Phase 2: Character Management, starting with the creation of character profile data models and building the basic UI components for managing characters.