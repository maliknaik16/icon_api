# Icon API Module - Drupal 11 Migration Plan

**Document Version:** 1.0
**Date:** March 2026
**Target Drupal Version:** 11.x (Latest)
**Current Version:** 8.x-2.x
**Migration Scope:** Full codebase port with modernization
**Status:** Planning Phase

---

## Executive Summary

The Icon API module is a well-architected, plugin-based icon integration system for Drupal. This migration plan outlines the strategy to port it from Drupal 8.x (end-of-life in 2021) to Drupal 11.x with full modernization.

**Key Facts:**
- **Current Status:** Fully functional in Drupal 8, uses no deprecated APIs
- **Architecture Quality:** Excellent (plugin system, service injection, proper separation of concerns)
- **Upgrade Complexity:** Moderate-to-High due to multiple submodules and bundles
- **Estimated Effort:** 80-100 developer-hours for complete port + testing
- **Estimated Timeline:** 6-8 weeks with full testing
- **Risk Level:** Low (architecture is sound, mostly version updates)

---

## Part 1: Drupal Version Evolution & Breaking Changes

### Drupal Version Progression

```
Drupal 8.x (2015-2021)  → Drupal 9.x (2020-2023) → Drupal 10.x (2022-2026)  → Drupal 11.x (2024-ongoing)
├─ Plugin system v1      ├─ Plugin v1 (compat)   ├─ Plugin v1 (compat)    ├─ Plugin v1 (refined)
├─ Services              ├─ Services (enhanced)  ├─ Services (refined)    ├─ Services (modern)
├─ Forms (stable)        ├─ Forms (stable)       ├─ Forms (stable)        ├─ Forms (stable)
└─ Fields (stable)       ├─ Fields (stable)      ├─ Fields (stable)       └─ Fields (stable)

EOL: Nov 2021            EOL: Nov 2023           EOL: Dec 2026            Extended support
```

### Critical Breaking Changes (Drupal 8 → 11)

#### 1. **PHP Version Requirements**
| Aspect | Drupal 8 | Drupal 11 |
|--------|----------|----------|
| Minimum PHP | 5.5.9 | 8.3+ |
| Namespace | Encouraged | **Required** |
| Type Hints | Optional | **Strongly Required** |
| Return Types | Optional | **Required** |
| Properties | Public OK | **Private/Protected** |

**Impact on Icon API:** Currently clean with proper namespacing; minimal changes needed but strict type hints required.

#### 2. **Plugin System Changes**
- **Plugin Discovery:** Still annotation-based but with enhanced validation
- **Plugin Manager:** Extended, more configuration options
- **Plugin Cache:** Enhanced with better invalidation
- **Discovery Attributes:** Annotations replaced with `#[` attributes in Drupal 11+ (optional transition)

**Impact:** Plugin system remains largely compatible; minor updates to manager configuration.

#### 3. **Service Container & Dependency Injection**
| Feature | Drupal 8 | Drupal 11 |
|---------|----------|----------|
| Constructor injection | Standard | Standard |
| Service autowiring | Manual | **Auto** (optional) |
| Service definition | YAML | YAML or **PHP** |
| Container access | `\Drupal::service()` | **Discouraged (use DI)** |
| Static calls | Acceptable | **Discouraged** |

**Impact:** Heavy reliance on `\Drupal::service()` and `\Drupal::currentUser()` should be replaced with proper DI. This is a significant refactoring.

#### 4. **Configuration API Changes**
- Config storage remains compatible
- ConfigFormBase still valid
- New config validation API
- Stricter config schemas

**Impact:** Minimal changes needed; configuration structure remains valid.

#### 5. **Form API Changes**
| Feature | Drupal 8 | Drupal 11 |
|---------|----------|----------|
| Form API | Stable | **Mostly stable** |
| Form states | Works | **Refined** |
| AJAX handling | Works | **Same** |
| Form validation | Works | **Same** |
| Autocomplete | JSON routes | **Same API** |

**Impact:** Forms are forward-compatible; minimal changes.

#### 6. **Field API Changes**
| Feature | Drupal 8 | Drupal 11 |
|---------|----------|----------|
| FieldItemBase | Stable | **Stable** |
| FieldType plugins | Works | **Works** |
| Widget plugins | Works | **Works** |
| Formatter plugins | Works | **Works** |
| Field storage | Same | **Same** |

**Impact:** Field API is backward-compatible; no breaking changes.

#### 7. **Filter API Changes**
- FilterBase remains compatible
- FilterInterface stable
- FilterProcessResult stable
- Plugin discovery same method

**Impact:** No breaking changes; filter plugin will work with minimal updates.

#### 8. **Theme & Render API**
| Feature | Drupal 8 | Drupal 11 |
|---------|----------|----------|
| hook_theme() | Works | **Works** |
| Theme variables | Works | **Works** |
| Render arrays | Works | **Works** |
| Renderer service | Stable | **Stable** |

**Impact:** No breaking changes; theme integration remains compatible.

#### 9. **Cache API Changes**
- Cache bins remain accessible via `Drupal::cache('bin_name')`
- CacheBackendInterface unchanged
- Cache tags work same way
- CacheTagsInvalidator stable

**Impact:** Cache handling will remain largely unchanged.

#### 10. **Libraries API**
- `#attached['library']` still used
- Library discovery improved
- `libraries.yml` format unchanged

**Impact:** No breaking changes; library declarations remain compatible.

#### 11. **Routing & URLs**
- Route format unchanged
- URL generation same
- Route requirements same
- Controllers same pattern

**Impact:** All routes will remain compatible.

#### 12. **Security & Permissions**
- Permission checking same
- AccessInterface still used
- Current user access same

**Impact:** No breaking changes.

### Summary of Breaking Changes for Icon API

| Component | Breaking | Changes Required | Effort |
|-----------|----------|------------------|--------|
| Plugin System | No | Minor (config) | Low |
| Services | No | Major (DI refactor) | High |
| Forms | No | Minor (validation) | Low |
| Fields | No | None | None |
| Filters | No | None | None |
| Cache | No | Minor | Low |
| Themes | No | None | None |
| Routes | No | None | None |
| Permissions | No | None | None |

---

## Part 2: Comprehensive Migration Strategy

### Phase 1: Preparation & Analysis (1 Week)

#### 1.1 Setup Development Environment
```bash
# Create new Drupal 11 site
drupal-installer --drupal=11.x --database=mysql
cd drupal_11_test
composer require drupal/icon_api:dev-11.x-dev
```

**Tasks:**
- [ ] Setup Drupal 11 local installation
- [ ] Clone Icon API repository
- [ ] Create new `11.x` branch from `8.x-2.x`
- [ ] Install Drupal Code Sniffer with Drupal 11 standards
- [ ] Setup PHPUnit testing environment

#### 1.2 Code Audit & Dependency Analysis
```bash
# Scan for deprecated Drupal APIs
phpcs --standard=DrupalPractice src/
drupal-check . --drupal-version=11.0
```

**Tasks:**
- [ ] Run automated deprecation checker
- [ ] Identify all `\Drupal::service()` calls (static access)
- [ ] Identify all `\Drupal::currentUser()` calls
- [ ] Identify all `drupal_*()` function calls
- [ ] Identify custom service definitions that need updating
- [ ] Create dependency map
- [ ] Document all external library dependencies

#### 1.3 Plan Documentation
**Tasks:**
- [ ] Document PHP version requirements
- [ ] Document type hinting strategy
- [ ] Document DI refactoring approach
- [ ] Create detailed change log template

---

### Phase 2: Core Infrastructure Updates (1.5 Weeks)

#### 2.1 Update Module Information Files

**icon_api.info.yml:**
```yaml
# Before (Drupal 8)
name: Icon API
description: Provides icon integration for Drupal
type: module
core: 8.x
version: 8.x-2.x

# After (Drupal 11)
name: Icon API
description: Provides icon integration for Drupal
type: module
core_version_requirement: ^11
version: 11.x-1.0
project: icon_api
```

**All submodule .info.yml files:**
- Update `core: 8.x` → `core_version_requirement: ^11`
- Update `version: 8.x-*` → `version: 11.x-*`
- Add `project: icon_api` (for update notifications)
- Keep dependencies on core unchanged

**Files to update:**
- `icon_api.info.yml`
- `modules/icon_block/icon_block.info.yml`
- `modules/icon_menu/icon_menu.info.yml`
- `modules/icon_filter/icon_filter.info.yml`
- `modules/icon_field/icon_field.info.yml`
- `bundles/fontawesome_bundle/fontawesome_bundle.info.yml`
- `bundles/test_bundle/test_bundle.info.yml`

**Tasks:**
- [ ] Update all 7 .info.yml files
- [ ] Add project identifiers
- [ ] Add maintainers field
- [ ] Verify no deprecated dependencies listed

#### 2.2 Update composer.json

**Before:**
```json
{
  "name": "drupal/icon_api",
  "description": "Provides icon integration",
  "type": "drupal-module",
  "require": {
    "drupal/core": "^8.0"
  }
}
```

**After:**
```json
{
  "name": "drupal/icon_api",
  "description": "Provides icon integration",
  "type": "drupal-module",
  "require": {
    "php": ">=8.3",
    "drupal/core": "^11.0"
  },
  "require-dev": {
    "drupal/coder": "^8.3",
    "phpstan/phpstan": "^1.10",
    "drupal/core-dev": "^11.0"
  }
}
```

**Tasks:**
- [ ] Create/update composer.json in root
- [ ] Set PHP requirement to 8.3+
- [ ] Update Drupal core requirement to ^11
- [ ] Add development dependencies

#### 2.3 Update PHP & Service Configurations

**Update icon_api.services.yml:**
```yaml
services:
  plugin.manager.icon_bundle:
    class: Drupal\icon_api\IconBundleManager
    arguments:
      - '@container.namespaces'
      - '@cache.default'
      - '@module_handler'
    # Add Drupal 11 optimizations
    tags:
      - { name: 'plugin_manager', derivative_discovery: TRUE }
```

**Add new services.yml entries for services currently injected:**
```yaml
services:
  icon_api.icon_bundle_manager:
    alias: plugin.manager.icon_bundle

  # Services to be injected instead of \Drupal::service() calls
  icon_api.current_user:
    factory: 'Drupal\Core\Session\AccountProxyInterface'
```

**Tasks:**
- [ ] Update icon_api.services.yml with new service definitions
- [ ] Add service aliases for convenience
- [ ] Add Drupal 11 plugin manager tags
- [ ] Create new services for all `\Drupal::service()` dependencies

---

### Phase 3: PHP & Type System Modernization (1.5 Weeks)

#### 3.1 Add PHP Type Hints to All Classes

**Priority Files (Core Plugin System):**

1. **src/IconBundleInterface.php**
```php
// Before
public function renderIcon($bundle, $icon, $style);
public function getIconList();

// After
public function renderIcon(string $bundle, string $icon, string $style): array;
public function getIconList(): array;
```

2. **src/IconBundleBase.php**
```php
// Before
public function __construct($configuration, $plugin_id, $plugin_definition) {

// After
public function __construct(
  array $configuration,
  string $plugin_id,
  array $plugin_definition
) {
```

3. **src/IconBundleManager.php**
```php
// Before
public function __construct($namespaces, CacheBackendInterface $cache_backend, ModuleHandlerInterface $module_handler) {

// After
public function __construct(
  \Traversable $namespaces,
  CacheBackendInterface $cache_backend,
  ModuleHandlerInterface $module_handler
): void {
```

4. **src/Controller/IconBundleController.php**
```php
// Before
public function overview() {

// After
public function overview(): \Symfony\Component\HttpFoundation\Response {
```

5. **src/IconStyle.php**
```php
// Before
public static function determinePrefix($bundle, $icon) {

// After
public static function determinePrefix(string $bundle, string $icon): string {
```

**Type Hints Strategy:**
- All function parameters must have explicit types
- All return types must be explicit
- Use `?Type` for nullable values
- Use `Type|OtherType` for union types (PHP 8.0+)
- Use `array<string, mixed>` for typed arrays (optional but recommended)

**Files requiring type hints (by priority):**
1. Core classes (5 files):
   - `src/IconBundleInterface.php` ✓
   - `src/IconBundleBase.php` ✓
   - `src/IconBundleManager.php` ✓
   - `src/Controller/IconBundleController.php` ✓
   - `src/IconStyle.php` ✓

2. Plugin implementations (4 files):
   - `bundles/fontawesome_bundle/src/Plugin/IconBundle/FontAwesomeBundle.php`
   - `bundles/fontawesome_bundle/src/Controller/AutocompleteController.php`
   - `bundles/fontawesome_bundle/src/Form/FontAwesomeSettingsForm.php`
   - `bundles/test_bundle/src/Plugin/IconBundle/TestBundle.php`

3. Submodule plugins (6 files):
   - `modules/icon_field/src/Plugin/Field/FieldType/IconFieldItem.php`
   - `modules/icon_field/src/Plugin/Field/FieldWidget/IconFieldWidget.php`
   - `modules/icon_field/src/Plugin/Field/FieldFormatter/IconFieldFormatter.php`
   - `modules/icon_filter/src/Plugin/Filter/FilterIcon.php`
   - `modules/icon_menu/icon_menu.module` (functions)
   - `modules/icon_block/icon_block.module` (functions)

4. Utility classes (2 files):
   - `bundles/fontawesome_bundle/src/FontAwesomeIconData.php`
   - `bundles/fontawesome_bundle/src/IconStyle.php`

**Tasks:**
- [ ] Add type hints to 17 PHP files
- [ ] Update function signatures with return types
- [ ] Add strict_types=1 at top of files
- [ ] Validate type hints with PHPStan

#### 3.2 Add Strict Types Declaration

Add to top of every PHP file:
```php
<?php

declare(strict_types=1);

namespace ...
```

**Tasks:**
- [ ] Add `declare(strict_types=1);` to all 17+ PHP files
- [ ] Run PHPStan to validate type safety

#### 3.3 Update Class Property Declarations

**Before (Drupal 8):**
```php
class IconBundleManager {
  protected $namespaces;
  protected $cacheBackend;
  public $configuration;
}
```

**After (Drupal 11):**
```php
class IconBundleManager {
  protected readonly \Traversable $namespaces;
  protected readonly CacheBackendInterface $cacheBackend;
  private array $configuration;
}
```

**Tasks:**
- [ ] Add type declarations to all class properties
- [ ] Change public properties to private/protected where appropriate
- [ ] Use `readonly` for immutable properties (PHP 8.1+)
- [ ] Use strict visibility (private > protected > public)

---

### Phase 4: Dependency Injection Refactoring (2 Weeks)

#### 4.1 Replace Static Service Access

**Current Pattern (Anti-pattern in Drupal 11):**
```php
// In class methods
$user = \Drupal::currentUser();
$manager = \Drupal::service('plugin.manager.icon_bundle');
$cache = \Drupal::cache('data');
$renderer = \Drupal::service('renderer');
```

**Target Pattern (DI):**
```php
class MyService {
  public function __construct(
    private readonly AccountInterface $currentUser,
    private readonly IconBundleManager $iconBundleManager,
    private readonly CacheBackendInterface $cacheBackend,
    private readonly RendererInterface $renderer,
  ) {}

  public function doSomething(): void {
    $user = $this->currentUser;
    $manager = $this->iconBundleManager;
  }
}
```

#### 4.2 Refactor Controllers

**icon_api.Controller.IconBundleController.php:**

```php
// Before
class IconBundleController extends ControllerBase {
  public function overview() {
    $definitions = \Drupal::service('plugin.manager.icon_bundle')->getDefinitions();
    $user = \Drupal::currentUser();
    $manager = $this->pluginManager('icon_bundle');

    // ... render definitions
  }
}

// After
class IconBundleController extends ControllerBase {
  public function __construct(
    private readonly IconBundleManager $iconBundleManager,
    private readonly AccountInterface $currentUser,
  ) {}

  public static function create(ContainerInterface $container): static {
    return new static(
      $container->get('plugin.manager.icon_bundle'),
      $container->get('current_user'),
    );
  }

  public function overview(): array {
    $definitions = $this->iconBundleManager->getDefinitions();
    $user = $this->currentUser;

    // ... render definitions
  }
}
```

**Files to refactor (Controllers):**
- [ ] `src/Controller/IconBundleController.php`
- [ ] `bundles/fontawesome_bundle/src/Controller/AutocompleteController.php`
- [ ] `bundles/test_bundle/src/Controller/AutocompleteController.php`

#### 4.3 Refactor Forms

**fontawesome_bundle.Form.FontAwesomeSettingsForm.php:**

```php
// Before
class FontAwesomeSettingsForm extends ConfigFormBase {
  protected $libraryDiscovery;

  public function __construct(LibraryDiscovery $libraryDiscovery) {
    $this->libraryDiscovery = $libraryDiscovery;
  }

  public function buildForm(array $form, FormStateInterface $form_state) {
    $config = $this->config('fontawesome_bundle.settings');
    // Uses $this->config(), not \Drupal::config()
  }
}

// After
class FontAwesomeSettingsForm extends ConfigFormBase {
  public function __construct(
    ConfigFactoryInterface $configFactory,
    private readonly LibraryDiscovery $libraryDiscovery,
  ) {
    parent::__construct($configFactory);
  }

  public static function create(ContainerInterface $container): static {
    return new static(
      $container->get('config.factory'),
      $container->get('library.discovery'),
    );
  }

  public function buildForm(array $form, FormStateInterface $form_state): array {
    // Same as before - ConfigFormBase handles DI
  }
}
```

**Files to refactor (Forms):**
- [ ] `bundles/fontawesome_bundle/src/Form/FontAwesomeSettingsForm.php`
- [ ] `bundles/test_bundle/src/Form/TestSettingsForm.php`

#### 4.4 Refactor Field Widgets & Formatters

**icon_field.FieldWidget.IconFieldWidget.php:**

```php
// Before
class IconFieldWidget extends WidgetBase {
  public function formElement(FieldItemListInterface $items, $delta, array $element, array &$form, FormStateInterface $form_state) {
    $icon_manager = \Drupal::service('plugin.manager.icon_bundle');
    $access = \Drupal::currentUser()->hasPermission('administer icons');
  }
}

// After
class IconFieldWidget extends WidgetBase {
  public function __construct(
    string $pluginId,
    mixed $pluginDefinition,
    FieldDefinitionInterface $fieldDefinition,
    array $settings,
    array $thirdPartySettings,
    private readonly IconBundleManager $iconBundleManager,
    private readonly AccountInterface $currentUser,
  ) {
    parent::__construct($pluginId, $pluginDefinition, $fieldDefinition, $settings, $thirdPartySettings);
  }

  public static function defaultSettings(): array {
    return parent::defaultSettings();
  }

  public function formElement(FieldItemListInterface $items, int $delta, array $element, array &$form, FormStateInterface $form_state): array {
    $icon_manager = $this->iconBundleManager;
    $access = $this->currentUser->hasPermission('administer icons');
  }
}
```

**Files to refactor (Field classes):**
- [ ] `modules/icon_field/src/Plugin/Field/FieldType/IconFieldItem.php`
- [ ] `modules/icon_field/src/Plugin/Field/FieldWidget/IconFieldWidget.php`
- [ ] `modules/icon_field/src/Plugin/Field/FieldFormatter/IconFieldFormatter.php`

#### 4.5 Create a Utility Service for Drupal Static Access

For code that absolutely needs fallback access (edge cases):

```php
// Create new service: src/Service/DrupalStaticAccessService.php
namespace Drupal\icon_api\Service;

class DrupalStaticAccessService {
  public function getCurrentUser(): AccountInterface {
    return \Drupal::currentUser();
  }

  public function getService(string $name): mixed {
    return \Drupal::service($name);
  }
}
```

Register in `icon_api.services.yml`:
```yaml
icon_api.drupal_static_access:
  class: Drupal\icon_api\Service\DrupalStaticAccessService
```

**Use only as fallback in edge cases.**

**Tasks:**
- [ ] Refactor 3 controller classes
- [ ] Refactor 2 form classes
- [ ] Refactor 3 field plugin classes
- [ ] Create DrupalStaticAccessService (optional)
- [ ] Run PHPStan to validate DI changes
- [ ] Test service autowiring

---

### Phase 5: Module-Specific Updates (1 Week)

#### 5.1 icon_block Module

**Current Issues:**
- Uses hook-based implementation (no plugin classes)
- Directly calls `\Drupal::currentUser()` and `\Drupal::service()`
- Manual form alteration

**Updates Required:**

1. **icon_block.module**
   - Replace `\Drupal::currentUser()` with static access service or refactor to event subscriber
   - Replace `\Drupal::service()` calls with proper DI
   - Type hint all hook implementations

2. **Option A: Keep as hooks (minimal change)**
   ```php
   function icon_block_form_block_form_alter(&$form, FormStateInterface $form_state): void {
     if (!\Drupal::currentUser()->hasPermission('administer block icons')) {
       return;
     }
     // ...
   }
   ```

3. **Option B: Refactor to event subscriber (recommended)**
   ```php
   // Create new: src/EventSubscriber/BlockFormSubscriber.php
   class BlockFormSubscriber implements EventSubscriberInterface {
     public function __construct(
       private readonly IconBundleManager $bundleManager,
       private readonly AccountInterface $currentUser,
     ) {}

     public static function getSubscribedEvents(): array {
       return [HookEvent::class => 'alterBlockForm'];
     }

     public function alterBlockForm(HookEvent $event): void {
       // ... replace hook logic
     }
   }
   ```

**Tasks:**
- [ ] Decide on hooks vs event subscribers
- [ ] Update icon_block.module with type hints
- [ ] Create new event subscribers if needed
- [ ] Update icon_block.permissions.yml
- [ ] Test block icon functionality

#### 5.2 icon_menu Module

**Similar to icon_block:**

**Updates Required:**
1. Update `icon_menu.module` with type hints
2. Replace `\Drupal::service()` calls
3. Consider event subscriber pattern
4. Test menu icon rendering

**Files:**
- [ ] `modules/icon_menu/icon_menu.module`
- [ ] `modules/icon_menu/icon_menu.info.yml`
- [ ] `modules/icon_menu/icon_menu.permissions.yml`

**Tasks:**
- [ ] Update menu module with type hints
- [ ] Refactor hook implementations
- [ ] Test menu item icons

#### 5.3 icon_filter Module

**Updates Required:**

```php
// FilterIcon.php
namespace Drupal\icon_filter\Plugin\Filter;

use Drupal\filter\Plugin\FilterBase;
use Drupal\filter\FilterProcessResult;
use Drupal\icon_api\IconBundleManager;
use Drupal\Core\Plugin\ContainerFactoryPluginInterface;
use Symfony\Component\DependencyInjection\ContainerInterface;

class FilterIcon extends FilterBase implements ContainerFactoryPluginInterface {
  public function __construct(
    array $configuration,
    string $plugin_id,
    array $plugin_definition,
    private readonly IconBundleManager $bundleManager,
  ) {
    parent::__construct($configuration, $plugin_id, $plugin_definition);
  }

  public static function create(
    ContainerInterface $container,
    array $configuration,
    string $plugin_id,
    mixed $plugin_definition
  ): static {
    return new static(
      $configuration,
      $plugin_id,
      $plugin_definition,
      $container->get('plugin.manager.icon_bundle'),
    );
  }

  public function process(string $text, string $langcode): FilterProcessResult {
    // ... implementation using $this->bundleManager
  }
}
```

**Files:**
- [ ] `modules/icon_filter/src/Plugin/Filter/FilterIcon.php`
- [ ] `modules/icon_filter/icon_filter.info.yml`

**Tasks:**
- [ ] Implement ContainerFactoryPluginInterface
- [ ] Add proper DI to filter plugin
- [ ] Test filter functionality

#### 5.4 icon_field Module (Complex)

**Updates Required:**

1. **IconFieldItem.php** - FieldType plugin
   ```php
   class IconFieldItem extends FieldItemBase {
     public static function propertyDefinitions(FieldStorageDefinitionInterface $field_definition): array {
       // Updated schema with type hints
     }

     public function isEmpty(): bool {
       return empty($this->get('icon')->getValue());
     }

     public static function schema(FieldStorageDefinitionInterface $field_definition): array {
       // Database schema definition
     }
   }
   ```

2. **IconFieldWidget.php** - Widget plugin (refactor as shown above)

3. **IconFieldFormatter.php** - Formatter plugin
   ```php
   class IconFieldFormatter extends FormatterBase {
     protected function formatItems(ItemListInterface $items): array {
       // Updated with type hints and proper rendering
     }
   }
   ```

**Known Issues to Fix:**
- Incomplete autocomplete functionality (lines 61-75)
- TODO comments throughout
- Manual icon selection UX needs improvement

**Enhancement Plan:**
1. Complete autocomplete implementation
2. Add icon preview UI
3. Improve widget UX with better bundleselection
4. Add formatter display options

**Files:**
- [ ] `modules/icon_field/src/Plugin/Field/FieldType/IconFieldItem.php`
- [ ] `modules/icon_field/src/Plugin/Field/FieldWidget/IconFieldWidget.php`
- [ ] `modules/icon_field/src/Plugin/Field/FieldFormatter/IconFieldFormatter.php`
- [ ] `modules/icon_field/icon_field.module`
- [ ] `modules/icon_field/icon_field.info.yml`

**Tasks:**
- [ ] Update all 3 field plugins with DI and type hints
- [ ] Complete autocomplete functionality
- [ ] Improve field widget UX
- [ ] Add formatter configuration options
- [ ] Update templates

---

### Phase 6: Bundle Updates (1 Week)

#### 6.1 fontawesome_bundle

**Files to update:**

1. **Plugin/IconBundle/FontAwesomeBundle.php**
   ```php
   #[IconBundle(
     id: "fontawesome",
     label: "Font Awesome",
     description: "Font Awesome icon bundle",
     routes: [...]
   )]
   // Or use annotation (pre-Drupal 11.1)
   ```

2. **Controller/AutocompleteController.php**
   - Implement DI for services
   - Add return type hints
   - Update response handling

3. **Form/FontAwesomeSettingsForm.php**
   - Already partially refactored in Phase 4
   - Complete DI implementation
   - Add form validation improvements

4. **FontAwesomeIconData.php**
   - Replace `drupal_get_path()` with proper service
   - Add type hints
   - Improve error handling
   - Better cache key generation

5. **IconStyle.php**
   - Add type hints
   - Replace `drupal_get_path()`
   - Improve YAML parsing error handling

**Enhancement Tasks:**
- [ ] Update plugin annotation to Drupal 11 format
- [ ] Refactor AutocompleteController with DI
- [ ] Add comprehensive error handling
- [ ] Improve icon metadata caching
- [ ] Add version compatibility checking
- [ ] Update Font Awesome library to latest (v6.x if possible)

#### 6.2 test_bundle

**Files to update:**

1. **Plugin/IconBundle/TestBundle.php**
   - Update annotation format
   - Add proper implementation

2. **Controller/AutocompleteController.php**
   - Implement DI
   - Add return types

3. **Form/TestSettingsForm.php**
   - Complete DI implementation

4. **IconStyle.php**
   - Add type hints

**Tasks:**
- [ ] Update test bundle with all improvements
- [ ] Ensure test infrastructure works
- [ ] Test custom bundle creation

---

### Phase 7: Theme & Template Updates (3-4 Days)

#### 7.1 Template Updates

**Review and update:**
1. `templates/icon_api.html.twig` - Main icon rendering template
2. `modules/icon_field/templates/field--icon-field.html.twig` - Field template

**Drupal 11 Best Practices:**
- Use newer Twig syntax
- Remove `|render` filters where possible
- Use proper variable escaping
- Add accessibility attributes

**Example:**
```twig
{# Before (Drupal 8) #}
<{{ element.wrapper }} class="{{ wrapper_classes }}" {{ attributes|without('id', 'class') }}>
  {{ icon_markup|render }}
</{{ element.wrapper }}>

{# After (Drupal 11) #}
<{{ element.wrapper }}
  class="{{ wrapper_classes }}"
  {{- attributes|without('id', 'class') }}>
  {{ icon_markup }}
</{{ element.wrapper }}>
```

**Tasks:**
- [ ] Review all template files
- [ ] Update Twig syntax to Drupal 11 standards
- [ ] Add proper escaping
- [ ] Test template rendering
- [ ] Add accessibility improvements

---

### Phase 8: Configuration & Schema Updates (3-4 Days)

#### 8.1 Update config.schema.yml

Create `icon_api.schema.yml` for configuration validation:

```yaml
icon_api.settings:
  type: config_object
  label: 'Icon API settings'
  mapping:
    default_bundle:
      type: string
      label: 'Default icon bundle'
    cache_duration:
      type: integer
      label: 'Cache duration (seconds)'

fontawesome_bundle.settings:
  type: config_object
  label: 'Font Awesome settings'
  mapping:
    method:
      type: string
      enum: ['svg', 'webfonts']
    use_cdn:
      type: boolean
    external_location:
      type: uri
    use_solid:
      type: boolean
    use_light:
      type: boolean
    use_regular:
      type: boolean
    use_brand:
      type: boolean
```

**Tasks:**
- [ ] Create icon_api.schema.yml
- [ ] Define all config schemas
- [ ] Test configuration validation
- [ ] Update config export/import

#### 8.2 Update icon_api.libraries.yml

Review and update library definitions:

```yaml
fontawesome:
  remote: 'https://fontawesome.com'
  version: '6.x'
  license:
    - name: 'CC BY 4.0'
      url: 'https://creativecommons.org/licenses/by/4.0/'
    - name: 'SIL OFL 1.1'
      url: 'https://opensource.org/licenses/OFL-1.1'
  js:
    - '@fortawesome/fontawesome-free/js/all.js'
  css:
    - '@fortawesome/fontawesome-free/css/all.css'
```

**Tasks:**
- [ ] Update library definitions
- [ ] Use modern CDN URLs
- [ ] Update Font Awesome version
- [ ] Test library loading

---

### Phase 9: Testing Strategy (2 Weeks)

#### 9.1 Automated Testing Setup

**Create PHPUnit test structure:**

```
icon_api/
├── tests/
│   ├── Unit/
│   │   ├── IconBundleManagerTest.php
│   │   ├── IconStyleTest.php
│   │   └── FontAwesomeIconDataTest.php
│   ├── Functional/
│   │   ├── IconBundleControllerTest.php
│   │   ├── FontAwesomeSettingsFormTest.php
│   │   └── FilterIconTest.php
│   └── Kernel/
│       ├── IconFieldTest.php
│       ├── BlockIconIntegrationTest.php
│       └── MenuIconIntegrationTest.php
```

**Test Coverage Targets:**
- Plugin discovery and loading: 100%
- Icon bundle manager: 100%
- Controllers: 95%+
- Forms: 90%+
- Filters: 100%
- Fields: 90%+
- Theme rendering: 85%+

**Tasks:**
- [ ] Create PHPUnit test suite
- [ ] Write unit tests for core classes
- [ ] Write functional tests for controllers
- [ ] Write kernel tests for integrations
- [ ] Achieve 85%+ code coverage
- [ ] Set up continuous integration

#### 9.2 Manual Testing Checklist

**Admin Interface Testing:**
- [ ] `/admin/config/icons/overview` - Lists bundles correctly
- [ ] Bundle configuration pages load
- [ ] Settings save correctly
- [ ] Cache invalidation works

**Block Icon Integration:**
- [ ] Block form shows icon selector
- [ ] Icons save to blocks
- [ ] Icons render correctly on page
- [ ] Permission checking works

**Menu Icon Integration:**
- [ ] Menu form shows icon selector
- [ ] Icons save to menu items
- [ ] Icons render in menu
- [ ] Breadcrumb icons work

**Filter Integration:**
- [ ] Filter processes `[icon_api:bundle:icon]` tags
- [ ] Icons render correctly
- [ ] Multiple icons in text work
- [ ] Invalid icons handled gracefully

**Field Integration:**
- [ ] Field can be added to content types
- [ ] Widget renders correctly
- [ ] Icons save to database
- [ ] Formatter renders icons
- [ ] Autocomplete works (if completed)

**Module Enable/Disable:**
- [ ] All modules enable without errors
- [ ] All modules disable cleanly
- [ ] No orphaned configuration
- [ ] Cache cleared correctly

#### 9.3 Compatibility Testing

**Test against:**
- [ ] Drupal 11.0 (minimum)
- [ ] Drupal 11.x (current)
- [ ] PHP 8.3 (minimum)
- [ ] PHP 8.4+ (latest)
- [ ] MySQL 8.0+
- [ ] PostgreSQL 12+
- [ ] SQLite (if supported)

**Drupal Module Integration:**
- [ ] Common contrib modules
- [ ] Layout Builder
- [ ] Webform
- [ ] Views

---

### Phase 10: Documentation & Release (1 Week)

#### 10.1 Update Documentation

**README.md:**
- Update Drupal version requirements
- Update PHP version requirements
- Update installation instructions
- Add Drupal 11 migration notes

**INSTALL.md:**
- Step-by-step installation guide for Drupal 11
- Composer installation instructions
- Database migration from Drupal 8 (if needed)
- Dependency resolution

**API Documentation:**
- Update code comments
- Create developer guide
- Document plugin creation process
- Update architecture documentation

**CHANGELOG.md:**
```
# Version 11.x-1.0

## Breaking Changes
- Minimum Drupal version: 11.0
- Minimum PHP version: 8.3
- Removed Drupal 8 support

## New Features
- Full PHP 8 type hints
- Improved dependency injection
- Enhanced icon field widget UX
- Better autocomplete functionality

## Bug Fixes
- Fixed deprecated API usage
- Improved error handling
- Better cache invalidation

## Migration Guide
See MIGRATE.md for upgrade from 8.x-2.x
```

**MIGRATE.md:**
- Step-by-step upgrade instructions
- Breaking changes list
- Configuration changes
- Database migrations (if any)

**Tasks:**
- [ ] Update README
- [ ] Create INSTALL.md for Drupal 11
- [ ] Create MIGRATE.md
- [ ] Update inline code documentation
- [ ] Create architecture diagrams
- [ ] Document breaking changes

#### 10.2 Prepare Release

**Pre-release Checklist:**
- [ ] All tests passing
- [ ] Code review completed
- [ ] Documentation updated
- [ ] CHANGELOG updated
- [ ] Composer.json valid
- [ ] Drupal standards compliant (PHPCS)
- [ ] No security issues (phpstan)
- [ ] Version bumped to 11.x-1.0

**Release Steps:**
1. Create release branch `11.x-1.0`
2. Tag with release version
3. Push to drupalcode.org
4. Create release notes
5. Update project page
6. Notify maintainers/stakeholders

**Tasks:**
- [ ] Complete pre-release checklist
- [ ] Create release branch
- [ ] Create release notes
- [ ] Push to repository
- [ ] Update project pages
- [ ] Create release announcement

---

## Part 3: Detailed Implementation Timeline

### Week 1: Preparation & Analysis
```
Monday:     Setup Drupal 11 environment, clone repo, create branch
Tuesday:    Code audit, dependency analysis, document findings
Wednesday:  Plan documentation, create migration checklist
Thursday:   Setup testing infrastructure, CI/CD configuration
Friday:     Review & plan adjustments, team sync
```

### Week 2: Core Infrastructure
```
Monday:     Update .info.yml files (7 files)
Tuesday:    Update composer.json, services.yml
Wednesday:  Add declare(strict_types=1) to all files
Thursday:   Add type hints to core classes (5 files)
Friday:     Validation with PHPStan, bug fixes
```

### Week 3: Type System & DI - Part 1
```
Monday:     Add type hints to plugin classes (4 files)
Tuesday:    Add type hints to utility classes (2 files)
Wednesday:  Refactor controllers with DI (3 files)
Thursday:   Refactor forms with DI (2 files)
Friday:     Testing, validation, bug fixes
```

### Week 4: Type System & DI - Part 2
```
Monday:     Refactor field classes with DI (3 files)
Tuesday:    Refactor filter plugin
Wednesday:  Module-specific updates (icon_block, icon_menu)
Thursday:   Module-specific updates (icon_field)
Friday:     Testing, validation, ensure all DI working
```

### Week 5: Bundles & Templates
```
Monday:     Update fontawesome_bundle (all files)
Tuesday:    Update test_bundle (all files)
Wednesday:  Update templates and theme system
Thursday:   Update configuration schemas
Friday:     Testing font-awesome loading, library config
```

### Week 6: Testing Phase 1
```
Monday:     Setup PHPUnit test structure
Tuesday:    Write unit tests (15-20 tests)
Wednesday:  Write functional tests (10-15 tests)
Thursday:   Write kernel tests (8-12 tests)
Friday:     Run full test suite, fix failures
```

### Week 7: Testing Phase 2 & QA
```
Monday:     Manual admin testing
Tuesday:    Block & menu icon integration testing
Wednesday:  Filter & field integration testing
Thursday:   Compatibility testing across PHP/DB versions
Friday:     Performance testing, optimization
```

### Week 8: Documentation & Release
```
Monday:     Update documentation
Tuesday:    Create migration guide
Wednesday:  Create release notes
Thursday:   Final pre-release checklist
Friday:     Tag release, deploy to drupalcode.org
```

---

## Part 4: Risk Assessment & Mitigation

### High-Risk Areas

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| DI refactoring breaks functionality | Medium | High | Comprehensive testing, gradual refactoring |
| Plugin system incompatibility | Low | Critical | Early testing, contact Drupal maintainers |
| Field storage migration issues | Low | High | Backup database, test migration process |
| Third-party module conflicts | Medium | Medium | Test with common modules, document compatibility |
| Performance regression | Medium | Medium | Benchmark before/after, optimize caching |

### Mitigation Strategies

1. **Continuous Testing**
   - Run tests after each phase
   - Setup CI/CD pipeline early
   - Test on multiple Drupal 11 versions

2. **Documentation**
   - Document breaking changes clearly
   - Provide upgrade guide
   - Create troubleshooting section

3. **Gradual Rollout**
   - Start with internal testing
   - Beta release for early adopters
   - Gather feedback
   - Production release

4. **Backup & Rollback**
   - Keep 8.x-2.x branch maintained
   - Document rollback procedure
   - Maintain database compatibility

---

## Part 5: Resource Requirements

### Team Composition

```
Project Lead/Architect:         1 (20 hours) - Oversight, decisions
Senior Developer:               1-2 (120-150 hours) - Core implementation
QA/Tester:                      1 (60 hours) - Testing, bug reporting
DevOps/CI-CD:                   0.5 (20 hours) - Infrastructure
Documentation:                  0.5 (15 hours) - Writing guides
```

**Total Effort:** 235-265 developer hours
**Calendar Time:** 6-8 weeks with one developer or 3-4 weeks with team

### Tools & Infrastructure

**Required:**
- Drupal 11 local installation
- PhpStorm or VSCode with Drupal extensions
- Git repository access
- PHPUnit 10.x
- PHPStan 1.10+
- Drupal Coder 8.3+
- Composer 2.0+

**Recommended:**
- Docker for consistent environment
- GitHub Actions or GitLab CI for CI/CD
- Slack for team communication
- JIRA/Asana for task tracking
- Code review tool (GitHub/GitLab)

---

## Part 6: Success Criteria

### Functional Requirements
- ✅ All modules load and enable without errors
- ✅ Admin overview page displays bundles correctly
- ✅ Block icon integration works
- ✅ Menu icon integration works
- ✅ Filter processes tags correctly
- ✅ Field stores and displays icons
- ✅ Font Awesome bundle renders icons
- ✅ Custom bundles can be created

### Code Quality Requirements
- ✅ 100% PHP 8 type hints on core classes
- ✅ 85%+ unit test coverage
- ✅ Zero PHPCS violations (Drupal standard)
- ✅ Zero critical PHPStan issues
- ✅ Proper dependency injection (no static service calls in classes)
- ✅ Proper permission checking

### Performance Requirements
- ✅ Admin pages load < 1 second
- ✅ Icons render without visible lag
- ✅ Cache hit rate > 90% for icon metadata
- ✅ Database queries optimized

### Documentation Requirements
- ✅ README updated for Drupal 11
- ✅ INSTALL guide provided
- ✅ MIGRATE guide from 8.x provided
- ✅ API documentation complete
- ✅ Breaking changes documented
- ✅ Installation instructions clear

---

## Part 7: Detailed File-by-File Checklist

### Core Classes (src/)
```
[  ] src/IconBundleInterface.php
[  ] src/IconBundleBase.php
[  ] src/IconBundleManager.php
[  ] src/IconStyle.php
[  ] src/Controller/IconBundleController.php
[  ] src/Annotation/IconBundle.php
```

### icon_block Submodule
```
[  ] modules/icon_block/icon_block.info.yml
[  ] modules/icon_block/icon_block.permissions.yml
[  ] modules/icon_block/icon_block.module
[  ] modules/icon_block/icon_block.libraries.yml
```

### icon_menu Submodule
```
[  ] modules/icon_menu/icon_menu.info.yml
[  ] modules/icon_menu/icon_menu.permissions.yml
[  ] modules/icon_menu/icon_menu.module
```

### icon_filter Submodule
```
[  ] modules/icon_filter/icon_filter.info.yml
[  ] modules/icon_filter/src/Plugin/Filter/FilterIcon.php
```

### icon_field Submodule
```
[  ] modules/icon_field/icon_field.info.yml
[  ] modules/icon_field/icon_field.module
[  ] modules/icon_field/src/Plugin/Field/FieldType/IconFieldItem.php
[  ] modules/icon_field/src/Plugin/Field/FieldWidget/IconFieldWidget.php
[  ] modules/icon_field/src/Plugin/Field/FieldFormatter/IconFieldFormatter.php
[  ] modules/icon_field/templates/field--icon-field.html.twig
```

### fontawesome_bundle
```
[  ] bundles/fontawesome_bundle/fontawesome_bundle.info.yml
[  ] bundles/fontawesome_bundle/fontawesome_bundle.routing.yml
[  ] bundles/fontawesome_bundle/fontawesome_bundle.libraries.yml
[  ] bundles/fontawesome_bundle/src/Plugin/IconBundle/FontAwesomeBundle.php
[  ] bundles/fontawesome_bundle/src/Controller/AutocompleteController.php
[  ] bundles/fontawesome_bundle/src/Form/FontAwesomeSettingsForm.php
[  ] bundles/fontawesome_bundle/src/FontAwesomeIconData.php
[  ] bundles/fontawesome_bundle/src/IconStyle.php
```

### test_bundle
```
[  ] bundles/test_bundle/test_bundle.info.yml
[  ] bundles/test_bundle/test_bundle.routing.yml
[  ] bundles/test_bundle/src/Plugin/IconBundle/TestBundle.php
[  ] bundles/test_bundle/src/Controller/AutocompleteController.php
[  ] bundles/test_bundle/src/Form/TestSettingsForm.php
[  ] bundles/test_bundle/src/IconStyle.php
```

### Root Configuration
```
[  ] icon_api.info.yml
[  ] icon_api.routing.yml
[  ] icon_api.permissions.yml
[  ] icon_api.services.yml
[  ] icon_api.schema.yml (create)
[  ] icon_api.libraries.yml
[  ] composer.json
[  ] README.md
[  ] CHANGELOG.md
[  ] MIGRATE.md (create)
```

### Templates
```
[  ] templates/icon_api.html.twig
```

### Tests (Create)
```
[  ] tests/Unit/IconBundleManagerTest.php
[  ] tests/Unit/IconStyleTest.php
[  ] tests/Unit/FontAwesomeIconDataTest.php
[  ] tests/Functional/IconBundleControllerTest.php
[  ] tests/Functional/FontAwesomeSettingsFormTest.php
[  ] tests/Functional/FilterIconTest.php
[  ] tests/Kernel/IconFieldTest.php
[  ] tests/Kernel/BlockIconIntegrationTest.php
[  ] tests/Kernel/MenuIconIntegrationTest.php
```

---

## Conclusion

This comprehensive migration plan provides a clear path to modernize the Icon API module from Drupal 8 to Drupal 11. The phased approach ensures:

1. **Risk Mitigation** - Gradual changes with testing at each phase
2. **Quality Assurance** - Comprehensive testing strategy
3. **Documentation** - Clear guidance for users and developers
4. **Maintainability** - Modern code standards and practices
5. **Extensibility** - Solid architecture for future enhancements

### Key Success Factors

- **Start with infrastructure** (versions, DI setup)
- **Systematic refactoring** (one component at a time)
- **Continuous testing** (test after each phase)
- **Team communication** (regular syncs, clear responsibilities)
- **Documentation** (keep it updated throughout)

### Next Steps

1. Review this plan with stakeholders
2. Adjust timeline based on available resources
3. Setup development environment
4. Begin Phase 1 (Preparation & Analysis)
5. Track progress weekly
6. Adjust plan as needed

---

**Document Status:** Ready for Implementation
**Last Updated:** March 2026
**Next Review:** After Phase 1 completion
