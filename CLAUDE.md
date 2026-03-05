# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Icon API** is a Drupal 8 module that provides icon integration across Drupal sites (blocks, menu items, filters, and fields). The module uses a **plugin system** to support multiple icon bundles from different providers.

- **Repository**: https://git.drupalcode.org/project/icon_api.git
- **Main branch**: `8.x-2.x` (follows Drupal naming convention: `core-version.x-module-major.x`)
- **Status**: Actively maintained (submodules in alpha)

## Architecture

### Plugin-Based Design

The module implements Drupal's plugin architecture for icon bundles:

1. **IconBundleManager** (`src/IconBundleManager.php`) - Plugin manager that discovers and manages icon bundle plugins
2. **IconBundleInterface** (`src/IconBundleInterface.php`) - Required interface all icon bundles must implement
3. **IconBundleBase** (`src/IconBundleBase.php`) - Base class for icon bundle implementations
4. **IconBundle Annotation** (`src/Annotation/IconBundle.php`) - Annotation class that defines plugin metadata (id, label, description, routes)

### Directory Structure

```
icon_api/                          # Main module
├── src/                           # Core plugin system classes
│   ├── IconBundleManager.php      # Plugin manager
│   ├── IconBundleBase.php         # Base plugin class
│   ├── IconBundleInterface.php    # Plugin interface
│   ├── IconStyle.php              # Icon style utility
│   ├── Annotation/                # Plugin annotations
│   │   └── IconBundle.php
│   └── Controller/                # Admin controllers
│       └── IconBundleController.php
├── modules/                       # Submodules (integrations)
│   ├── icon_block/                # Block icon integration
│   ├── icon_menu/                 # Menu item icon integration
│   ├── icon_filter/               # Filter icon integration
│   └── icon_field/                # Field icon integration (under development)
├── bundles/                       # Icon bundle implementations
│   ├── fontawesome_bundle/        # Font Awesome icons (production)
│   └── test_bundle/               # Test bundle (development)
├── templates/                     # Theme templates
└── icon_api.module                # Hook implementations
```

### How It Works

1. Icon bundles are plugins that provide icon data and UI
2. Each bundle must implement `IconBundleInterface` (via `IconBundleBase`)
3. `IconBundleManager` discovers bundles through annotations (in plugin classes)
4. Submodules (icon_block, icon_menu, etc.) use the plugin system to add icon support to their respective features
5. `IconStyle` utility determines icon style prefixes for rendering

## Development

### Code Organization

- **Core classes** in `src/` define the plugin system
- **Submodules** in `modules/` each have their own `src/` directory for their implementations
- **Bundles** in `bundles/` are icon bundle plugins that provide actual icon data
- **Themes** are in `templates/` (currently using single `icon_api` theme)

### Key Files to Understand

- `icon_api.info.yml` - Module metadata (requires Drupal 8.x)
- `icon_api.module` - Hook implementations (currently just `hook_theme()`)
- `icon_api.services.yml` - Service definitions (IconBundleManager)
- `icon_api.routing.yml` - Admin routes for icon bundle configuration
- `icon_api.permissions.yml` - Permission definitions

### Common Development Tasks

#### Adding a new icon bundle

1. Create a new directory under `bundles/my_bundle/`
2. Create `src/Plugin/IconBundle/MyBundle.php` implementing `IconBundleBase`
3. Add `@IconBundle` annotation with metadata (label, description, routes)
4. Create corresponding configuration forms if needed
5. Add `my_bundle.info.yml` with metadata

#### Working with submodules

Each submodule (icon_block, icon_menu, etc.) extends core Drupal features:
- They declare their own services, permissions, and routes in their `.yml` files
- They have their own plugin discovery (e.g., icon_field submodule)
- Check their respective `icon_*.module` files for hook implementations

#### Understanding the lifecycle

1. Site admin enables icon_api + icon bundle(s) (e.g., fontawesome_bundle)
2. Admin enables desired submodules (icon_block, icon_menu, etc.)
3. Users configure blocks/menu items/filters/fields with icon selection
4. Icon selection uses the bundle's autocomplete route for user-friendly selection
5. Rendering uses the `icon_api` theme template with bundle's icon data

### Testing the Module

This module is designed to run within a full Drupal installation:
- Install Drupal 8 locally
- Clone this repository to `drupal_root/modules/contrib/icon_api`
- Enable icon_api and desired bundles via admin UI or `drush en`
- Visit `/admin/config/icons/overview` to see installed bundles
- Enable submodules and configure their features

Currently no automated tests are configured. For Drupal module testing, use:
- **PHPUnit** for unit tests (Drupal includes PHPUnit)
- **Drupal's SimpleTest** or **PHPUnit kernel tests** for integration tests

### Code Standards

For Drupal module development, follow [Drupal coding standards](https://www.drupal.org/docs/develop/coding-standards):
- Use Drupal Code Sniffer (PHPCS): `phpcs --standard=Drupal`
- Files should follow Drupal documentation standards
- Use proper namespacing (`Drupal\icon_api`, etc.)

### Version Branches

- `8.x-2.x` (main) - Current development for Drupal 8, major version 2
- `8.x-2.x-dev` - Development branch for experimental features
- `8.x-1.x` - Legacy Drupal 8, major version 1

## Dependencies & Integrations

### Core Dependencies

- **Drupal 8.x** (as declared in `icon_api.info.yml`)
- Drupal's plugin system and Core API

### Known Submodules

- **fontawesome_bundle**: Font Awesome icon bundle (production)
- **icon_block**: Adds icon support to Drupal blocks
- **icon_menu**: Adds icon support to menu items
- **icon_filter**: Adds icon support to text filters
- **icon_field**: Adds icon support to fields (alpha status)

## Key Patterns to Know

### Service Definition

The IconBundleManager is registered as a service in `icon_api.services.yml`:
```yaml
services:
  plugin.manager.icon_bundle:
    class: Drupal\icon_api\IconBundleManager
```
Access it via: `\Drupal::service('plugin.manager.icon_bundle')`

### Plugin Discovery

Bundles are discovered via `@IconBundle` annotations in plugin classes. The manager looks for them in:
- `src/Plugin/IconBundle/` directories across all modules/bundles

### Routing & Admin

Configuration routes for bundles are defined in `icon_api.routing.yml` and implemented in `IconBundleController`. The admin overview page is at `/admin/config/icons/overview`.

## Important Notes

- This module is hosted on drupalcode.org and follows Drupal community standards
- The icon_field submodule is marked as under development, use with caution
- The plugin system is extensible - new bundles can be added without modifying core code
- Each bundle is responsible for providing its own UI for icon selection/configuration
