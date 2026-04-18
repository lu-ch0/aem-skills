# Testing Patterns for AEM Unit Tests

Reusable patterns for AEM unit tests with wcm.io AEM Mocks, JUnit 5, and Mockito.

These guidelines are extracted from real test suites and generalized so they can be reused across projects.

## Core Principles

### 1) Never mock `adaptTo()`
`Resource.adaptTo()` and request adaptation must be exercised with real mock resources from `AemContext`.

```java
// Wrong
when(resource.adaptTo(MyModel.class)).thenReturn(mockModel);

// Correct
context.addModelsForClasses(MyModel.class);
context.create().resource("/content/test/component", "title", "Hello");
context.currentResource("/content/test/component");
MyModel model = context.request().adaptTo(MyModel.class);
```

### 2) Register every model used directly or indirectly
If a model adapts nested models, register all of them.

```java
context.addModelsForClasses(ParentModel.class, ChildModel.class, ImageModel.class);
```

### 3) Use real repository structures
Prefer fixture JSON + `context.create().resource(...)` for edge cases.
Avoid deep stubbing of Sling APIs.

## Setup Patterns

### Pattern A: Standard context

```java
@ExtendWith(AemContextExtension.class)
class ExampleModelTest {

    private final AemContext context = new AemContext();

    @BeforeEach
    void setUp() {
        context.addModelsForClasses(ExampleModel.class);
    }
}
```

### Pattern B: Project context helper (recommended when available)

Many projects expose a helper such as `AppAemContext.newAemContext()` with plugins/services preconfigured.

```java
private final AemContext context = AppAemContext.newAemContext();
```

Use this helper if it exists; otherwise `new AemContext()` is fully valid.

### Pattern C: AEM + Mockito together

```java
@ExtendWith({AemContextExtension.class, MockitoExtension.class})
class ExampleServletTest {
    // AemContext + @Mock dependencies
}
```

## Resource Fixture Strategy

### 1) Base content from JSON
Use `context.load().json(...)` for realistic trees and stable regression tests.

```java
context.load().json("/com/acme/core/models/example-context.json", "/content");
```

#### Example fixture file (generic)

```json
{
  "site": {
    "jcr:primaryType": "cq:Page",
    "jcr:content": {
      "jcr:primaryType": "cq:PageContent",
      "root": {
        "jcr:primaryType": "nt:unstructured",
        "my-component": {
          "sling:resourceType": "acme/components/content/my-component",
          "title": "Fixture Title",
          "description": "Fixture Description",
          "items": {
            "item0": {
              "title": "Item 1"
            },
            "item1": {
              "title": "Item 2"
            }
          }
        }
      }
    }
  }
}
```

Example usage:

```java
context.load().json("/com/acme/core/models/example-context.json", "/content");
context.currentResource("/content/site/jcr:content/root/my-component");
```

### 2) Programmatic resources for edge branches
Use `context.create().resource(...)` when a branch requires precise properties/binary nodes.

```java
context.create().resource("/content/dam/acme/doc.pdf/jcr:content/renditions/original/jcr:content",
    "jcr:mimeType", "application/pdf",
    "jcr:data", new ByteArrayInputStream("pdf".getBytes()));
```

### 3) Keep paths aligned with dialog structure
If dialog writes `items/item0`, tests must create `items/item0` too.

## Patterns by Test Type

### Sling Model (resource-based)

```java
@BeforeEach
void setUp() {
    context.addModelsForClasses(MyModel.class);
    context.load().json("/com/acme/core/models/my-model-context.json", "/content");
}

@Test
void getTitle_whenConfigured_returnsValue() {
    context.currentResource("/content/site/en/jcr:content/root/my-component");
    MyModel model = context.currentResource().adaptTo(MyModel.class);

    assertNotNull(model);
    assertEquals("Expected", model.getTitle());
}
```

### Sling Model (request-based)

Use request adaptation when model reads request attributes, query params, selectors, or current page.

```java
@BeforeEach
void setUp() {
    context.addModelsForClasses(SearchModel.class);
    context.load().json("/com/acme/core/models/search-context.json", "/content");
}

@Test
void getQuery_whenProvidedInQueryString_readsValue() {
    context.currentPage("/content/site/en");
    context.currentResource("/content/site/en/jcr:content/root/search");
    context.request().setQueryString("query=hello&type=NEWS");

    SearchModel model = context.request().adaptTo(SearchModel.class);

    assertNotNull(model);
    assertEquals("hello", model.getQuery());
}
```

### Sling Model with child resources from request

If model uses ACS Commons `@ChildResourceFromRequest`, register its injector services in test setup.

```java
context.registerInjectActivateService(new ChildResourceFromRequestInjector());
context.registerInjectActivateService(new ChildResourceFromRequestAnnotationProcessorFactory());
```

### Servlet

```java
@BeforeEach
void setUp() {
    context.load().json("/com/acme/core/servlets/form-context.json", "/content/test");
    context.registerService(MyDependency.class, myDependencyMock);
    servlet = context.registerInjectActivateService(new MyServlet());
}

@Test
void doPost_whenValidRequest_returns200() throws Exception {
    when(myDependencyMock.execute(any())).thenReturn("ok");
    context.currentResource("/content/test/form");
    context.request().setParameterMap(Map.of("name", "Jane"));

    servlet.doPost(context.request(), context.response());

    assertEquals(200, context.response().getStatus());
}
```

Minimum servlet coverage:
- Happy path
- Validation/business failure path
- Dependency exception path
- Null/invalid input path (if guarded in code)

### OSGi Service

Use one of two strategies depending on service dependencies:

1. Pure unit test with Mockito only (fastest for adapter/mapper logic).
2. `AemContext`-based test when service needs repository/config/runtime wiring.

```java
@ExtendWith(MockitoExtension.class)
class MyServiceImplTest {

    @InjectMocks
    private MyServiceImpl service;

    @Mock
    private ResourceResolverFactory resolverFactory;
}
```

## Scenario Matrix (Generic)

Apply this matrix to every new model/service/servlet:

| Scenario type | Minimum checks |
|---|---|
| Complete data | All key getters/outputs populated |
| Missing optional data | Defaults, nulls, empty collections |
| Missing required data | Exception or error response |
| Boundary values | Empty string, one item, multiple items |
| Invalid input | Validation/rejection branch |
| Integration seams | Service call made, fallback branch works |

## Naming Convention

Pick one style and keep it consistent in the module:

```java
method_whenCondition_expectedResult
// or
testMethodWithScenario
```

Examples:

```java
getItems_whenNoChildren_returnsEmptyList
doPost_whenRecaptchaInvalid_returns403
testGetTitleWithFallback
```

## Common Mistakes to Avoid

1. Not registering models before adaptation.
2. Mocking `Resource` trees instead of creating resources in context.
3. Using fixture paths that do not match real dialog persistence.
4. Asserting only status code and skipping response payload checks in servlet tests.
5. Forgetting to set `currentResource` (or `currentPage`) before request-based adaptation.
6. Forgetting custom injector/service registration used by the target class.

## Quick Checklist

Before merging tests:

- [ ] `@ExtendWith` includes the needed extensions (`AemContextExtension`, `MockitoExtension`).
- [ ] Models are registered in setup.
- [ ] Content fixtures combine JSON baseline + programmatic edge-case resources when needed.
- [ ] All main branches are tested: success, empty/missing, invalid/error.
- [ ] Request-based models set required request state (resource/page/query/attributes).
- [ ] Servlets/services verify both output and behavior under exceptions/fallbacks.
